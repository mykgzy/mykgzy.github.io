---
title: Python 异常处理：从异常继承树到程序退出
date: 2026-12-18 00:00:00 +0800
categories: [Python]
tags: []
description: 只捕获能处理的异常，保留错误原因，由程序入口决定退出码。
---

**能恢复就处理，不能恢复就往上抛。库函数负责说明哪里出错，命令行入口决定退出码。**

## 为什么脚本报错了，调度器却显示成功？

`sys.exit(2)` 会抛出 `SystemExit(2)`。裸 `except:` 把它吞掉后，脚本如果正常走到末尾，调度器收到的退出码就是 `0`。

```text
BaseException                  # 所有异常的根类
├── SystemExit                 # 请求退出，如 sys.exit(2)
├── KeyboardInterrupt          # 用户中断，通常按 Ctrl+C
└── Exception                  # 普通异常的基类
    └── OSError                # 文件、网络等系统操作失败
        └── FileNotFoundError  # 文件或目录不存在
```

- `except Exception` 接不住 `SystemExit` 和 `KeyboardInterrupt`，裸 `except:` 两者都会捕获。
- 同一组 `except` 从上往下匹配，命中第一个就停止。**先写子类，再写父类。**
- 当前函数处理不了，异常就沿调用栈往外传。沿途的 `finally` 仍会执行，清理资源无需专门捕获 `SystemExit`。

## 按问题查异常

同样是“端口配置有问题”，先看哪一步失败：**读文件看 I/O，解析看数据，取值范围看业务规则。**

| 问题 | 例子 | 常见异常 |
| --- | --- | --- |
| 数据类型不对 | `int(None)` | `TypeError` |
| 类型对，内容无效 | `int("abc")`、解析无效 JSON | `ValueError`、`json.JSONDecodeError`（前者的子类） |
| 字段缺失、下标越界 | `{}["port"]`、`[][0]` | `KeyError`、`IndexError` |
| 编码不匹配 | 用 UTF-8 解码不合法的字节 | `UnicodeDecodeError`，属于 `ValueError` |
| 文件 I/O | 找不到文件、权限不足、磁盘已满 | `FileNotFoundError`、`PermissionError`、`OSError` |
| 网络 I/O | 连接被拒、超时 | `ConnectionRefusedError`、`TimeoutError`，第三方库可能另有封装 |
| 代码逻辑 | 除数为零、递归过深 | `ZeroDivisionError`、`RecursionError` |
| 对象使用错误 | 变量未定义、访问不存在的属性 | `NameError`、`AttributeError` |
| 业务规则 | `int("70000")` 能转换，但超出端口范围 | 主动抛 `ValueError` 或自定义异常 |

**逻辑错误不一定抛异常。** 把 `<= 65535` 写成 `< 65535`，程序照样运行，却会拒绝合法端口。用 `0、1、65535、65536` 做边界测试，比加 `try/except` 有用。

## 四种 raise 怎么选

**原样往上抛用 `raise`，换成业务异常用 `raise ... from e`。** `from` 前面要写新异常，不能单独写 `raise from e`。

用同一个错误对比。每次只替换最后一行，观察默认回溯。

```python
class ConfigError(Exception):
    """配置错误。"""

try:
    int("abc")
except ValueError as e:
    raise ConfigError("端口必须是整数") from e
```

| 最后一行 | 回溯里能看到什么 | 什么时候用 |
| --- | --- | --- |
| `raise` | 原来的 `ValueError`，指向 `int("abc")` | 记录现场或回滚后，让上层继续处理 |
| `raise e` | 同一个 `ValueError`，多出 `raise e` 这一帧，原始位置仍在 | 显式抛出手里的异常对象。当前异常直接用 `raise` 即可 |
| `raise ConfigError("端口必须是整数") from e` | 先显示 `ValueError`，再明确说明它导致了 `ConfigError` | 把底层错误转成调用方能识别的业务错误，同时保留排查线索 |
| `raise ConfigError("端口必须是整数") from None` | 默认只显示 `ConfigError` | 底层细节对调用方无用，且新提示已足够明确 |

**不写 `from` 会怎样？** 在 `except` 里直接 `raise ConfigError(...)`，默认也会显示两段异常。区别在于：

- 不写 `from`：`__context__` 记录“处理旧异常时又发生了新异常”，两者未必有因果关系。
- `from e`：`__cause__` 明确指向原因 `e`。
- `from None`：隐藏默认回溯中的上游异常，仍可从 `__context__` 取到它。不能靠它给日志脱敏。

没有正在处理的异常时，裸 `raise` 会触发 `RuntimeError`。如果 `except` 里只剩一行 `raise`，通常可以连同这层 `try/except` 一起删掉。

## 自定义异常怎么写

**调用方需要单独处理某类错误时，再定义异常。** 例如，端口不是整数和文件无权读取，入口都要提示用户检查配置，可以统一抛出 `ConfigError`。

1. **定义**：继承 `Exception`，类名以 `Error` 结尾。只需传递消息时，写一句文档字符串就够了，沿用父类的 `__init__`。
2. **抛出**：直接校验失败用 `raise ConfigError("端口超出范围")`。转换已有异常时加 `from exc`，保留底层原因。
3. **捕获**：入口用 `except ConfigError as exc` 统一处理。若要单独处理某一类配置错误，再派生子类。

### 示例：配置缺失和配置写错要分开处理

`port.txt` 不存在时用默认端口 `8080`。文件存在但内容写错，应该报错退出，否则服务可能悄悄监听到错误的端口。

```python
import sys
from pathlib import Path

class ConfigError(Exception):
    """配置存在，但无法正常读取或使用。"""

def load_port(path: Path) -> int:
    try:
        raw = path.read_text(encoding="utf-8").strip()
    except FileNotFoundError:
        return 8080
    except (OSError, UnicodeDecodeError) as exc:
        raise ConfigError(f"无法读取 {path}，请检查权限和 UTF-8 编码") from exc

    try:
        port = int(raw)
    except ValueError as exc:
        raise ConfigError(f"{path} 中的端口必须是整数") from exc

    if not 1 <= port <= 65535:
        raise ConfigError(f"{path} 中的端口必须介于 1 和 65535 之间")
    return port

def main() -> int:
    try:
        port = load_port(Path("port.txt"))
    except ConfigError as exc:
        print(f"配置错误：{exc}", file=sys.stderr)
        return 2
    print(f"使用端口 {port}")
    return 0

if __name__ == "__main__":
    raise SystemExit(main())
```

`port.txt` 写入 `abc` 时，`int()` 抛出 `ValueError`，`load_port()` 补充文件名并抛出 `ConfigError`，最后由 `main()` 返回 `2`。在 PowerShell 中用 `$LASTEXITCODE` 查看实际退出码。

### 需要读取错误详情时

如果调用方要用出错的端口号做判断，把它存成属性，避免从报错文字里提取。下面的子类沿用上例的 `ConfigError`。

```python
class PortRangeError(ConfigError):
    def __init__(self, port: int):
        self.port = port
        super().__init__(f"端口 {port} 超出范围，应为 1～65535")

try:
    raise PortRangeError(70000)
except PortRangeError as exc:
    print(exc.port)  # 70000，供程序使用
    print(exc)       # 端口 70000 超出范围，应为 1～65535
```

`super().__init__(...)` 把消息交给父类，`str(exc)` 就能显示它。若入口只捕获 `ConfigError`，也能接住 `PortRangeError`。

## 异常在哪一层处理

- **底层函数**只处理能恢复的错误。可选文件缺失可以用默认值，权限不足应交给上层。
- **业务层**补充操作对象和失败原因。跨服务时可给 `PortRangeError` 定义稳定的 `code = "PORT_OUT_OF_RANGE"`，程序按错误码分支，用户看提示文字。
- **任务入口**负责记录失败并决定退出码。需要兜底时在这里捕获 `Exception`，别让失败任务返回成功。

在 `except` 内用 `logger.exception("读取配置失败，文件=%s", path)`，日志会带上异常类型、消息和回溯。记录一次即可，避免每层重复打印，也别把密码或整份配置写进去。

## 常用写法

| 场景 | 写法 |
| --- | --- |
| 只想捕获某一步的错误 | 缩小 `try` 范围，成功后才做的事放到 `else` |
| 释放文件、锁或连接 | 优先用 `with`。手动清理用 `finally`，离开 `try` 时先算出返回值，再执行 `finally`，最后返回。此处再写 `return` 会覆盖返回值或吞掉异常 |
| 批量任务部分失败 | 记录失败项，最后统一返回非零退出码 |
| 网络超时 | 先确认操作可安全重试，再限制次数并逐步延长间隔 |

## 线程退出的顺序

原文把 `thread.join()` 写在 `sys.exit(0)` 后面，执行不到。主线程应先通知工作线程停止，再等待它结束，最后退出。

```python
stop.set()          # 通知工作线程停止
thread.join()       # 等待工作线程结束
raise SystemExit(0)  # 确认任务成功后退出
```

`join()` 只负责等。工作线程要主动检查 `stop`，阻塞操作也要设置超时。在线程里调用 `sys.exit()` 通常只会结束当前线程。

`atexit` 适合解释器正常退出时的补充清理。`os._exit()` 会直接结束进程，跳过 `finally` 和 `atexit`。

## 附录：Python 3.12 内置异常树

`ExceptionGroup` 同时继承 `BaseExceptionGroup` 和 `Exception`，所以在树中出现两次。

```text
BaseException                           # 所有异常的根类
├── BaseExceptionGroup                  # 可包含任意异常的异常组
│   └── ExceptionGroup                  # 只包含 Exception 子类实例的异常组
├── GeneratorExit                       # 生成器或协程被关闭
├── KeyboardInterrupt                   # 用户中断，通常按 Ctrl+C
├── SystemExit                          # 请求退出，如 sys.exit(2)
└── Exception                           # 普通异常的基类
    ├── ArithmeticError                 # 算术错误的基类
    │   ├── FloatingPointError          # 浮点运算错误，较少见
    │   ├── OverflowError               # 数值超出运算可表示的范围
    │   └── ZeroDivisionError           # 除数为零，如 1 / 0
    ├── AssertionError                  # assert 条件不成立
    ├── AttributeError                  # 属性不存在或无法赋值
    ├── BufferError                     # 缓冲区操作失败
    ├── EOFError                        # input() 未读到数据就到达末尾
    ├── ExceptionGroup                  # 只包含 Exception 子类实例的异常组
    ├── ImportError                     # 导入失败，如无法导入指定名称
    │   └── ModuleNotFoundError         # 找不到模块
    ├── LookupError                     # 索引或键查找失败的基类
    │   ├── IndexError                  # 序列下标越界
    │   └── KeyError                    # 字典等映射中缺少指定键
    ├── MemoryError                     # 无法分配所需内存
    ├── NameError                       # 找不到变量名
    │   └── UnboundLocalError           # 局部变量在赋值前被读取
    ├── OSError                         # 文件、网络等系统操作失败
    │   ├── BlockingIOError             # 非阻塞操作暂时无法完成
    │   ├── ChildProcessError           # 子进程操作失败
    │   ├── ConnectionError             # 连接错误的基类
    │   │   ├── BrokenPipeError         # 向已关闭读端的管道写入
    │   │   ├── ConnectionAbortedError  # 连接被中止
    │   │   ├── ConnectionRefusedError  # 对端拒绝建立连接
    │   │   └── ConnectionResetError    # 对端重置连接
    │   ├── FileExistsError             # 创建时目标已存在
    │   ├── FileNotFoundError           # 文件或目录不存在
    │   ├── InterruptedError            # 系统调用被信号中断
    │   ├── IsADirectoryError           # 把目录当作普通文件操作
    │   ├── NotADirectoryError          # 路径中应为目录的部分不是目录
    │   ├── PermissionError             # 权限不足
    │   ├── ProcessLookupError          # 找不到指定进程
    │   └── TimeoutError                # 系统操作超时
    ├── ReferenceError                  # 弱引用代理指向的对象已被回收
    ├── RuntimeError                    # 无法归入更具体类型的运行时错误
    │   ├── NotImplementedError         # 方法尚未实现，通常由子类补充
    │   └── RecursionError              # 超过最大递归深度
    ├── StopAsyncIteration              # 异步迭代结束
    ├── StopIteration                   # 同步迭代结束
    ├── SyntaxError                     # 语法错误
    │   └── IndentationError            # 缩进不符合语法要求
    │       └── TabError                # 混用制表符和空格导致缩进歧义
    ├── SystemError                     # 解释器检测到内部错误
    ├── TypeError                       # 类型不合适，如 len(1)
    ├── ValueError                      # 类型合适但值无效，如 int("abc")
    │   └── UnicodeError                # Unicode 处理错误的基类
    │       ├── UnicodeDecodeError      # 字节无法按指定编码转为文本
    │       ├── UnicodeEncodeError      # 文本无法按指定编码转为字节
    │       └── UnicodeTranslateError   # Unicode 字符转换失败
    └── Warning                         # 警告基类，可配置为异常
        ├── BytesWarning                # 字节串与文本混用等问题
        ├── DeprecationWarning          # 面向开发者的弃用提示
        ├── EncodingWarning             # 使用默认文本编码的提示
        ├── FutureWarning               # 面向用户的未来行为变更提示
        ├── ImportWarning               # 导入过程中可能存在问题
        ├── PendingDeprecationWarning   # 功能计划弃用
        ├── ResourceWarning             # 资源使用不当，如文件未关闭
        ├── RuntimeWarning              # 运行时出现可疑行为
        ├── SyntaxWarning               # 语法合法但写法可疑
        ├── UnicodeWarning              # Unicode 相关警告
        └── UserWarning                 # warnings.warn() 默认类别
```

相关笔记：Python语言规范 · [Python项目框架](/posts/python-project-structure/)

## Reference

- [暴富2021：深入理解Python异常体系：从继承树到工程实践，百度智能云](https://cloud.baidu.com/article/9561538)
- [Python 语言参考：raise 语句](https://docs.python.org/zh-cn/3.12/reference/simple_stmts.html#the-raise-statement)
- [默语：SystemExit 系统退出异常的完美解决方法，腾讯云开发者社区](https://cloud.tencent.com/developer/article/2469334)（原文，2024-11-22）
- [Python 3.12 内置异常与继承层次](https://docs.python.org/zh-cn/3.12/library/exceptions.html#exception-hierarchy)
- [Python 教程：错误、异常链与清理操作](https://docs.python.org/zh-cn/3.12/tutorial/errors.html)
- [Python 教程：用户自定义异常](https://docs.python.org/zh-cn/3.12/tutorial/errors.html#user-defined-exceptions)
- [sys.exit() 与退出状态](https://docs.python.org/zh-cn/3.12/library/sys.html#sys.exit)
- [threading 的线程等待与事件对象](https://docs.python.org/zh-cn/3.12/library/threading.html)
- [atexit 的执行时机与限制](https://docs.python.org/zh-cn/3.12/library/atexit.html)
<!-- publish.py -->
