---
title: Python 项目框架
date: 2026-12-14 00:00:00 +0800
categories: [Python]
tags: []
description: python实践中目录设置与目录作用的规范学习
---

适合命令行工具、日常脚本和中小型 Python 应用。示例统计 UTF-8 文件的行数、非空行数和字符数，CLI 和脚本共享同一套逻辑。

整套骨架只依赖标准库，Python 3.10+ 即可运行，可直接复制到新项目改名使用。

配套笔记：Python编码规范与PEP8（第 3 章风格规范）、Python语言规范（第 2 章语言规则）。

## 目录结构

```
├── pyproject.toml          # 包名、Python 版本、依赖、CLI 命令入口
├── README.md               # 项目介绍与快速开始
├── .gitignore              # 忽略缓存、虚拟环境、构建产物、本地环境变量
├── .env.example            # 环境变量示例, 不存真实密钥
├── src/                    # src layout：可复用的应用代码（打包发布的主体）
│   └── python_app/         # 可安装的 Python 包（包名 = python_app）
│       ├── __init__.py     # 包标记
│       ├── __main__.py     # python -m python_app 入口
│       ├── cli.py          # 参数解析、文件读取、输出格式化
│       ├── config.py       # 环境变量 / 配置文件加载（按需添加）
│       └── services.py     # 纯业务逻辑，可独立调用与测试
├── scripts/                # 批处理 / 维护脚本
│   ├── __init__.py
│   └── summarize.py        # 直接复用 CLI 的单用途脚本
└── tests/
    └── test_app.py         # 业务逻辑 + 命令行行为测试
```

**这是 src layout**：包在 `src/` 下，不是项目根。带来两个直接后果，都必须配好：

1. `pyproject.toml` 的包发现必须写 `where = ["src"]`，否则打出来是空包（见下文实测）。
2. 未安装时 `python -m python_app` **跑不起来** —— 不能靠隐式 `PYTHONPATH=.`。想免安装直接跑，只能改用 flat layout（包放项目根）。

## 快速运行

进入项目目录，在 Python 3.10 或更新版本下执行。Windows 上也可以用已配置的 `py` 替换 `python`
**src layout 必须先装一次**（可编辑安装，仍是纯标准库、无第三方依赖）：

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -e .
```

之后才能跑：

```powershell
python -m python_app --help
python -m python_app summarize README.md --json
python -m scripts.summarize README.md
python -m unittest discover -s tests -v
```

> src layout 下未安装会报 `No module named python_app`；`tests/test_app.py` 里的 `from python_app.cli import main` 同理失效。src layout 换来的是「根目录杂项文件不会被误打包」，代价就是必须 `pip install -e .`。

文本读取接受 UTF-8 BOM，换行统一后再统计字符数。命令成功返回 `0`，文件读取失败返回 `1`，命令参数用错时返回 `2`。

## 配置文件

### pyproject.toml

声明构建后端、项目元信息、安装后的命令入口，以及 setuptools 的包发现规则。

```toml
[build-system]
requires = ["setuptools>=68"]
build-backend = "setuptools.build_meta"

[project]
name = "python-project-skeleton"
version = "0.1.0"
description = "A standard-library starting point for Python tools and applications."
readme = "README.md"
requires-python = ">=3.10"
dependencies = []

[project.scripts]
python-app = "python_app.cli:main"

[tool.setuptools.packages.find]
where = ["src"]              # ← src layout 必须写，缺了就打成空包
include = ["python_app*"]
```

关键点：

- `where = ["src"]` 告诉 setuptools 从 `src/` 开始扫包。**漏掉这一行是最常见的 src layout 事故**：实测 `find_packages(".")` 在根目录返回 `[]`，`find_packages("src")` 才返回 `['python_app']`，最终 wheel 里什么都没有。
- `[project.scripts]` 把 `python-app` 命令映射到 `python_app.cli:main`，`pip install -e .` 后即可全局调用。
- `include = ["python_app*"]` 保证只有应用包被打包，`scripts/` 和 `tests/` 不进发行包。
- `dependencies = []` 表示纯标准库；新增依赖直接追加到该列表。
- `pyproject.toml` 的 `[tool.setuptools.packages.find]` 默认开启隐式命名空间扫描（`namespaces = true`）。想严格按 `__init__.py` 判定包，显式写 `namespaces = false`。

打包后自查有没有漏文件、多文件：

```bash
tar tf dist/*.tar.gz
unzip -l dist/*.whl
```

### .gitignore

```gitignore
__pycache__/
*.py[cod]
.venv/
build/
dist/
*.egg-info/
.env
.env.*
!.env.example
```

`!.env.example` 是例外规则：本地 `.env` 全部忽略，但提交一份 `.env.example` 作为配置模板。

## cli.py 还是 config.py

两者不是替代关系，职责不同。

| 文件 | 职责 | 骨架现状 |
| --- | --- | --- |
| `cli.py` | 参数解析、I/O、输出格式化、退出码 | ✅ 已有 |
| `config.py` | 配置加载：环境变量 / `.env` / 配置文件 → 类型化对象 | ❌ 未加（示例纯标准库不需要） |

### 情况一：不需要 config.py

判断条件：

| 场景 | 需要 config.py |
| --- | --- |
| 只有命令行参数，无环境相关配置 | ❌ |
| 配置项 ≤ 3 个且只在 CLI 用 | ❌ |
| 要读 API key / 数据库连接串 / 端口 | ✅ |
| 要支持 `.env` 或 TOML/YAML 配置文件 | ✅ |
| 多入口（CLI + Web）共享同一份配置 | ✅ |

**当前骨架属于这种情况**：示例只统计本地文本文件，唯一"配置"就是文件路径，已是 CLI 位置参数。硬加一个空 `config.py` 只会增加无意义的间接层。

配置项很少时，argparse 的 `default=os.environ.get(...)` 就够用：

```python
summarize.add_argument(
    "--timeout",
    type=float,
    default=float(os.environ.get("APP_TIMEOUT", "30")),
    help="Timeout in seconds (env: APP_TIMEOUT).",
)
```

### 情况二：需要 config.py

真正有配置需求时（接网络设备、数据库、API）才新建，标准写法：

```python
"""Configuration loaded from environment variables, validated into a typed object."""

import os
from dataclasses import dataclass


@dataclass(frozen=True)
class Config:
    api_key: str
    timeout: float = 30.0


def load_config() -> Config:
    api_key = os.environ.get("APP_API_KEY", "").strip()
    if not api_key:
        raise SystemExit("APP_API_KEY is not set. Copy .env.example to .env first.")
    return Config(
        api_key=api_key,
        timeout=float(os.environ.get("APP_TIMEOUT", "30")),
    )
```

设计要点：

- `frozen=True` 防止运行期被意外改写。
- 缺失必需项时直接 `raise SystemExit` 并给出修复提示，比 `KeyError` 友好。
- `load_config()` 在一处集中校验，避免各处零散读 `os.environ`。
- 调用位置：`cli.py` 的 `main()` 开头（校验前置），或 `web.py` 的启动钩子。**不要**在 `services.py` 里读环境变量——那会破坏业务层的可测性。

### 结论

| 你的情况 | 建议 |
| --- | --- |
| 文本统计这类纯标准库骨架 | 保持 `cli.py`，不加 `config.py` |
| 后面接网络设备 / 数据库 / API | 加 `config.py`，配 `.env.example` |

`.gitignore` 里的 `.env` 忽略 + `!.env.example` 例外，是给未来留的口子；但当前阶段不该提前加空文件。

## 应用代码

### python_app/services.py

业务逻辑层。零 I/O、零参数解析，只接收字符串、返回数据对象，因此可被 CLI、脚本、Web 入口和测试共同复用。

```python
"""Application logic shared by command-line, script, and future Web entry points."""

from dataclasses import dataclass


@dataclass(frozen=True)
class TextSummary:
    lines: int
    nonempty_lines: int
    characters: int


def summarize_text(text: str) -> TextSummary:
    """Count lines, nonempty lines, and Unicode characters in decoded text."""
    lines = text.splitlines()
    return TextSummary(
        lines=len(lines),
        nonempty_lines=sum(bool(line.strip()) for line in lines),
        characters=len(text),
    )
```

设计要点：

- `@dataclass(frozen=True)` 生成不可变结果对象，`asdict()` 可直接转字典给 JSON 用。
- `text.splitlines()` 统一处理 `\n`、`\r\n`、`\r`，无需手动规整换行。
- `sum(bool(...))` 统计非空行，布尔值直接当 0/1 累加。

### python_app/cli.py

接口层。负责参数解析、文件读取、输出格式化，并把实际计算交给 `services.py`。

```python
"""Command-line argument parsing, UTF-8 file input, and output formatting."""

import argparse
from dataclasses import asdict
import json
from pathlib import Path
import sys

from python_app.services import summarize_text


def _run_summary(args: argparse.Namespace) -> int:
    try:
        text = args.path.read_text(encoding="utf-8-sig")
    except (OSError, UnicodeError) as error:
        print(f"Could not read UTF-8 input: {error}", file=sys.stderr)
        return 1

    summary = summarize_text(text)
    if args.json:
        print(json.dumps(asdict(summary)))
    else:
        print(f"Lines: {summary.lines}")
        print(f"Nonempty lines: {summary.nonempty_lines}")
        print(f"Characters: {summary.characters}")
    return 0


def main(argv: list[str] | None = None) -> int:
    parser = argparse.ArgumentParser(description="Utilities for working with local files.")
    commands = parser.add_subparsers(dest="command", required=True)
    summarize = commands.add_parser("summarize", help="Summarize a UTF-8 text file.")
    summarize.add_argument("path", type=Path, help="Path to the input file.")
    summarize.add_argument("--json", action="store_true", help="Print machine-readable output.")
    summarize.set_defaults(handler=_run_summary)

    args = parser.parse_args(argv)
    return args.handler(args)
```

设计要点：

- `main(argv=None)` 显式接收参数列表，测试时可直接传数组，无需 mock `sys.argv`。
- 每个子命令用 `set_defaults(handler=...)` 绑定处理函数，`main` 末尾统一 `args.handler(args)` 分发；新增子命令只加一个 handler，不改 `main` 主体。
- `encoding="utf-8-sig"` 自动吃掉 UTF-8 BOM，避免首行统计偏差。
- 错误信息写 `stderr`，返回码语义明确：成功 `0`、读文件失败 `1`、参数错误由 argparse 返回 `2`。
- `type=Path` 让 argparse 直接产出 `Path` 对象，省去手工转换。

### python_app/__main__.py

让 `python -m python_app` 可用。

```python
from .cli import main


if __name__ == "__main__":
    raise SystemExit(main())
```

`raise SystemExit(main())` 把 `main` 的返回码透传给进程，这是 CLI 可测性的关键。

### python_app/__init__.py

```python
"""Reusable application code and entry points."""
```

仅作文档字符串与包标记，不放业务代码。

## 脚本入口

### scripts/__init__.py

```python
"""Small project-specific scripts launched from the project root."""
```

### scripts/summarize.py

批处理脚本直接复用 CLI 的 `main`，只预置子命令名，其余参数原样透传。

```python
"""Run the summary command directly as a script module."""

import sys

from python_app.cli import main


if __name__ == "__main__":
    raise SystemExit(main(["summarize", *sys.argv[1:]]))
```

用法：`python -m scripts.summarize <文件>`。这样脚本与 CLI 的行为、退出码完全一致，不会出现两套逻辑漂移。

## 测试

### tests/test_app.py

两层测试：纯逻辑层直接断言数据对象，接口层通过 `main([...])` + `redirect_stdout/stderr` 验证输出与返回码。

```python
import contextlib
import io
import json
from pathlib import Path
import tempfile
import unittest

from python_app.cli import main
from python_app.services import TextSummary, summarize_text


class TextSummaryTests(unittest.TestCase):
    def test_empty_text(self):
        self.assertEqual(summarize_text(""), TextSummary(0, 0, 0))

    def test_whitespace_and_unicode(self):
        self.assertEqual(summarize_text("中文\n \n末"), TextSummary(3, 2, 6))


class CommandLineTests(unittest.TestCase):
    def test_json_for_utf8_bom_and_windows_newlines(self):
        with tempfile.TemporaryDirectory() as directory:
            path = Path(directory, "中文 笔记.md")
            path.write_bytes("甲\r\n\r\n乙\r\n".encode("utf-8-sig"))
            output = io.StringIO()
            with contextlib.redirect_stdout(output):
                self.assertEqual(main(["summarize", str(path), "--json"]), 0)

        self.assertEqual(
            json.loads(output.getvalue()),
            {"lines": 3, "nonempty_lines": 2, "characters": 5},
        )

    def test_missing_file_returns_error(self):
        with tempfile.TemporaryDirectory() as directory:
            missing = Path(directory, "missing.md")
            errors = io.StringIO()
            with contextlib.redirect_stderr(errors):
                self.assertEqual(main(["summarize", str(missing)]), 1)

        self.assertIn("Could not read UTF-8 input", errors.getvalue())


if __name__ == "__main__":
    unittest.main()
```

测试覆盖的四个真实坑点：空文本、空白行与中文计数、UTF-8 BOM + Windows `\r\n` 换行、文件不存在时的错误路径。

`characters` 的断言值是 **5** 而非 6：`read_text` 默认开启通用换行模式，`\r\n` 被归一为 `\n`，`'甲\r\n\r\n乙\r\n'`（8 字符）解码后是 `'甲\n\n乙\n'`（5 字符），`splitlines()` 得 `['甲', '', '乙']` 三行、非空两行。这正是「换行统一后再统计字符数」的含义。

## 复制到新项目后

1. 在 `pyproject.toml` 里修改项目名和描述。按需改命令名 `python-app`。如果重命名 `python_app`，同步更新 `where` / `include` 包发现规则、命令入口、导入和运行命令。
2. 把实际业务写进 `services.py`。功能增多时，按业务拆成模块，把网络、数据库和文件访问放到相应的接口模块。
3. 在 `cli.py` 追加子命令，或在 `scripts/` 里增加单用途脚本。新增依赖写进 `pyproject.toml`，环境配置从命令参数或环境变量读取。
4. 首次运行前必须 `pip install -e .`（src layout 无法靠 `PYTHONPATH=.` 免安装运行）。

虚拟环境安装（PowerShell）：

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -e .
.\.venv\Scripts\python-app.exe --help
```

安装时，pip 可能需要下载构建依赖。使用虚拟环境里的解释器和命令即可，无需激活虚拟环境。

不想每次都安装，可改用 **flat layout**（把 `python_app/` 移到项目根，删掉 `where = ["src"]`），代价是根目录杂项文件可能被误打包——需靠 `include` 严格收口。

## 扩展为 Web 应用

在 `python_app/web.py` 添加 Web 入口，把请求数据传给 `services.py`，再把返回结果转换为 HTTP 响应。框架和服务器可放进 `pyproject.toml` 的 `[project.optional-dependencies]`，例如定义 `web` 依赖组。CLI 和脚本仍可在没有 Web 依赖的环境里使用。

## 分层原则

| 层 | 文件 | 允许做的事 | 禁止做的事 |
| --- | --- | --- | --- |
| 业务层 | `services.py` | 纯计算、数据结构 | 读文件、解析参数、打印输出、读环境变量 |
| 接口层 | `cli.py` / `web.py` | I/O、参数解析、格式化、退出码 | 写业务规则 |
| 配置层 | `config.py` | 读环境变量 / 配置文件、校验、产出类型化对象 | 业务计算、I/O 之外副作用 |
| 脚本层 | `scripts/*.py` | 组装调用、批量循环 | 复制业务逻辑 |

守住这条边界，CLI、脚本、Web 三种入口就能共享同一份实现，测试也只需针对业务层写一遍。
<!-- publish.py -->
