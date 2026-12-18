---
title: pip 镜像的临时使用与持久配置
published: 2026-12-16
description: 核对 Windows 和 Linux 项目中的 pip，按需使用清华镜像，检查配置优先级并撤销用户设置。
tags: [Python, pip, PyPI, 镜像站, 依赖管理, 虚拟环境, Conda]
category: 开发环境
series: Python 安装与依赖管理
seriesOrder: 2
draft: false
---

只想给这一次安装换个下载地址，用 `-i` 就够了。只有希望同一账户下的多个项目都沿用这个选择，才考虑写入用户配置。两种做法都不会替你选择 Python 环境。

## 先确认 pip 和 Python 是否来自同一个虚拟环境

假设项目已有名为 `.venv` 的虚拟环境，从项目根目录执行。尚未准备好 Windows 环境，可先读[Windows 下安装 Python 并核对解释器](/posts/python/windows-interpreter/)。

**Windows（PowerShell）**：

```powershell
.\.venv\Scripts\python.exe -c "import sys; print(sys.executable)"
.\.venv\Scripts\python.exe -m pip --version
```

**Linux（Bash）**：

```bash
./.venv/bin/python -c "import sys; print(sys.executable)"
./.venv/bin/python -m pip --version
```

对照解释器路径和 pip 输出中的模块位置、Python 版本。普通隔离环境中，两条路径都应落在目标环境内。若提示 `No module named pip`，说明这个解释器无法加载 pip，换镜像没有用。Linux 若提示系统环境由发行版管理，优先按发行版说明创建虚拟环境，不要强行写入系统 Python。

下文用 `python` 简写已核对的解释器。未激活环境时，把每行开头的 `python` 换成上面对应平台的解释器路径。

## 只给一次安装指定清华镜像

```shell
python -m pip install -i https://pypi.tuna.tsinghua.edu.cn/simple numpy
python -c "import numpy; print(numpy.__version__); print(numpy.__file__)"
```

`-i` 是 `--index-url` 的简写。这里用的是清华 TUNA 的 PyPI **HTTPS 简单索引**，要保留末尾的 `/simple`。它只替换本次命令的主索引，不写入配置，也不会清除另设的附加索引。若项目依赖内部仓库，先确认项目的包来源要求，不要随意混用。

第二行检查当前解释器能否导入 NumPy，以及实际导入的是哪个文件。如果安装时显示已满足依赖，或者使用了缓存，即使导入成功，也不能证明刚才从镜像下载过文件。

正常 HTTPS 访问不需要 `trusted-host`。遇到证书错误，先核对系统时间、证书链和网络代理设置，不要把降低校验要求当作常规配置。

## 长期使用：先检查，再写入用户层

先在本机查看配置来源和用户层原有设置。输出可能包含私有地址或凭据，不要公开粘贴。若已有主索引，先在本地安全保留原设置，以便恢复；受组织管理的配置不要自行覆盖。

```shell
python -m pip config debug
python -m pip config --user list
```

Windows 常见用户文件是 `%APPDATA%\pip\pip.ini`；Linux 通常是 `$HOME/.config/pip/pip.conf`，设置了 `XDG_CONFIG_HOME` 时位置可能不同。旧文件也可能参与加载，以 `config debug` 列出的路径为准。用 pip 写配置，可以避免手建文件时误存成 `pip.ini.txt`。

```shell
python -m pip config --user set global.index-url https://pypi.tuna.tsinghua.edu.cn/simple
python -m pip config --user get global.index-url
```

`--user` 指写入当前账户的配置文件；`global` 指文件中的通用节，不代表全机生效。即使通过虚拟环境执行，这项用户配置也可能影响同一账户的其他环境。

也可以[下载最小公共源示例（62 B）](https://siloapi.anfioo.com/blog/Python%20%E5%AE%89%E8%A3%85%E4%B8%8E%E4%BE%9D%E8%B5%96%E7%AE%A1%E7%90%86/assets/pip-tsinghua-d4bcb0da1ab0.ini)，在浏览器中另存为 `pip.ini` 或 `pip.conf`。若已有配置，请先核对，再合并 `[global]` 下的 `index-url`，不要覆盖原文件。

**读回正确，安装仍走别处？** 对同一选项，通常命令行参数优先于环境变量，环境变量优先于配置文件。检查是否设置了 `PIP_INDEX_URL`，是否有虚拟环境配置或 `PIP_CONFIG_FILE` 指定的文件，以及安装命令专用的 `install.index-url` 是否覆盖了通用项。读回用户层的值只证明该层的设置，不代表最终网络请求。

## 撤销这次修改

如果用户层原先没有这一项，删除刚新增的键，再检查配置来源：

```shell
python -m pip config --user unset global.index-url
python -m pip config debug
```

如果原先有值，应恢复原设置，而不是直接删除。撤销用户配置不会卸载包，也不保证立即回到官方 PyPI：其他配置层仍可能指定索引。只使用过一次 `-i` 则无需撤销。

## Conda 通道要另外处理

在 Conda 环境里，`python -m pip install` 使用 pip 的索引规则，`conda install` 使用 Conda 通道。修改 pip 的主索引不会改变 Conda 通道，也不要把 PyPI 的 `/simple` 地址填进 Conda 的 `channels`。

官方参考：[pip 配置与优先级](https://pip.pypa.io/en/stable/topics/configuration/) · [pip config 命令](https://pip.pypa.io/en/stable/cli/pip_config/) · [清华 TUNA PyPI 镜像说明](https://mirrors.tuna.tsinghua.edu.cn/help/pypi/) · [Conda 通道](https://docs.conda.io/projects/conda/en/latest/user-guide/concepts/channels.html)
