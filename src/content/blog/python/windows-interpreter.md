---
title: Windows 下安装 Python 并核对解释器
published: 2026-12-16
description: 区分 Windows 上的 Python 安装方式，排查 PATH、命令别名和多版本冲突，为项目选定解释器。
tags: [Python, Windows, PATH, 环境变量, 虚拟环境, venv, PowerShell]
category: 开发环境
series: Python 安装与依赖管理
seriesOrder: 1
draft: false
---

装好 Python 后，先别急着装库。能看到版本号，只说明有一个 Python 能运行。要知道项目会用哪一个，还得看解释器的路径。

## 先选版本和安装方式

在 Windows 11 上安装 32 位的 Python 3.10.7 只是旧教程中的一个示例。这里的“32 位”指解释器进程的位数，并不表示 Windows 11 要求使用 32 位 Python。有些库不提供对应的 32 位预编译包，照搬旧选择可能让安装依赖变得困难。

先查项目要求的 Python 版本，再到 Windows「设置 → 系统 → 系统信息」查看系统类型。普通 x64 电脑优先选 x64，Arm 设备还要核对依赖的架构支持。只有明确依赖 32 位组件时才考虑 32 位解释器。

从 [Python 官方 Windows 下载页](https://www.python.org/downloads/windows/) 选择安装入口：

- **Python Install Manager**：安装管理器后，还要选定运行时。例如项目要求 3.13，可在 PowerShell 中用 `py install 3.13` 安装，再用 `py list` 查看。旧版启动器也叫 `py`，但不支持这套管理命令。
- **传统安装程序**：如果目标版本提供对应架构的安装程序，可直接安装。希望用 `python` 启动它时，留意添加到 PATH 的选项。已有多个版本时，先决定哪个应当成为默认值。管理器界面不一定有旧安装器的复选框。

安装或修改 PATH 后，关闭整个终端应用再打开。编辑器内置终端仍不生效时，也重启编辑器，新标签页可能继承旧进程的环境。通常不必先重启电脑。

## 从命令入口查到实际进程

在 PowerShell 中执行下面三行，不要输入到 Python 的 `>>>` 提示符里：

```powershell
Get-Command python -All
where.exe python
python -c "import sys, struct; print(sys.executable); print(sys.version); print(struct.calcsize('P') * 8)"
```

第一行显示 PowerShell 识别的命令，包括别名和函数。第二行列出当前目录和 PATH 中的候选程序，写全 `where.exe` 可以避开 PowerShell 的 `where` 别名。第三行由解释器自己报告可执行文件、版本和进程位数。**判断脚本实际用哪一版，以相同启动方式下的 `sys.executable` 为准。**

如果输入命令后跳到应用商店，在 Windows 设置中搜索「应用执行别名」，检查 `python.exe` 指向的提供程序。管理器也可能通过别名工作，不要仅凭路径中出现 `WindowsApps` 就删掉整条系统路径。

## 传统安装漏选 PATH，补哪一层？

PATH 是终端查找命令时使用的目录列表。传统安装中有两个容易混淆的位置：

| 目录 | 常见内容 | 缺少入口时的表现 |
| --- | --- | --- |
| 安装根目录 | `python.exe` | 找不到 `python`，或启动了另一版 |
| 根目录下的 `Scripts` | `pip.exe` 和第三方命令行工具 | 解释器可用，直接输入工具名却找不到 |

可先用安装程序的修改功能补选 PATH。手动处理时，在「编辑账户的环境变量 → Path → 编辑」中逐条新增实际存在的目录，不填可执行文件名，也不要覆盖原列表。只需要运行 pip 时，能用 `python -m pip` 就不必为了裸命令 `pip` 调整顺序。不要把单个项目的虚拟环境永久加入用户 PATH。

## 多版本共存：给项目固定一个解释器

如果 `python` 和 `py` 启动的版本不同，前者要查终端的命令解析，后者要查运行时选择。管理器用 `py list`，传统启动器可用 `py -0p` 列出版本与路径。

假设已安装项目要求的 3.13，且项目目录中还没有 `.venv`，在该目录中执行：

```powershell
py -3.13 -c "import sys; print(sys.executable)"
py -3.13 -m venv .venv
.\.venv\Scripts\python.exe -c "import sys; print(sys.executable)"
.\.venv\Scripts\python.exe -m pip --version
```

第一行应指向选定的基础解释器，第三行应指向项目内的解释器。直接写出路径无需激活环境。若终端能导入包、编辑器却报找不到模块，在编辑器里运行 `import sys; print(sys.executable)`，比较路径，再把项目解释器选到同一个文件。

确认环境后，再看[pip 镜像的临时使用与持久配置](/posts/python/pip-mirrors/)。换下载地址解决不了解释器选错的问题。

官方参考：[在 Windows 上使用 Python](https://docs.python.org/zh-cn/3/using/windows.html) · [venv 虚拟环境](https://docs.python.org/zh-cn/3/library/venv.html)
