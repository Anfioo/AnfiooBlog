---
title: 按 Ubuntu 版本和架构选择与恢复 APT 软件源
published: 2026-12-16
description: 根据 Ubuntu 版本与架构选择镜像站，分别演示 sources.list 和 ubuntu.sources 的改法，以及如何保留安全更新、验证新源和恢复备份。
tags: [Ubuntu, Linux, APT, 软件源, 镜像站, deb822, 备份恢复, 配置管理]
category: 系统运维
series: Ubuntu 软件源管理
seriesOrder: 1
draft: false
---

同样是 Ubuntu 24.04，笔记本上的 `amd64` 系统通常从 `ubuntu/` 下载软件包，开发板上的 `arm64` 系统通常需要 `ubuntu-ports/`。两台机器的发行代号都是 `noble`，但把笔记本的源文件复制到开发板上，APT 可能连对应的架构索引都找不到。

如果目的只是改善下载速度，**只改普通 Ubuntu 仓库的下载地址，保留原来的发行代号、组件、架构限制、签名设置和安全更新入口**。先确认旧配置能否正常更新，再看新地址是否真的更好。

## 先分清要下载什么

| 需求 | 对应入口 | 如何判断 |
| --- | --- | --- |
| 制作启动盘、安装系统 | [Ubuntu Releases](https://releases.ubuntu.com/) 或镜像站的 `ubuntu-releases` | 按版本、桌面版或服务器版、架构选安装映像，核对官方签名和校验和 |
| 找特定设备或其他架构的系统映像 | [Ubuntu CD Image](https://cdimage.ubuntu.com/) 或 `ubuntu-cdimage` | 核对设备型号和启动方式；同为 ARM 也未必能用同一映像 |
| 给已安装的系统更新软件包 | [常规归档](https://archive.ubuntu.com/ubuntu/) 或 [Ports 归档](https://ports.ubuntu.com/ubuntu-ports/) | APT 从仓库根目录下的 `dists/` 取索引，再按索引下载软件包 |
| 恢复已迁出的旧发行版 | [Ubuntu 旧版本归档](https://old-releases.ubuntu.com/) | 安装映像和 APT 仓库仍须区分；后者应核对 `ubuntu/dists/` 下的具体代号 |

镜像站的 `oldubuntu-releases` 等名称只是目录线索。能下载旧 ISO，不代表那里也有可用的 APT 索引。APT 的地址应指向包含 `dists/` 的仓库根目录，不填 ISO 地址，也不填某个 `dists/noble/` 子目录。

## 用本机信息决定仓库

在需要换源的系统内检查。虚拟机看客户机，容器看容器内的用户空间，不以宿主机的处理器型号为准。

```bash
cat /etc/os-release
dpkg --print-architecture
dpkg --print-foreign-architectures
```

1. **确认发行版和代号。** 原生 Ubuntu 应看到 `ID=ubuntu`，再读 `VERSION_ID` 和 `VERSION_CODENAME`。装有 `lsb_release` 时也可用 `lsb_release -c` 交叉核对。衍生发行版可能有自己的代号和仓库，应先查该发行版的文档。
2. **确认包架构。** `amd64` 通常用常规归档；`arm64`、`armhf`、`ppc64el`、`s390x` 等通常用 Ports，具体以该发行版支持的架构为准。`uname -m` 显示的 `aarch64` 对应的包架构通常写作 `arm64`。
3. **检查附加架构。** 第三条命令没有输出通常表示没启用外来架构。若出现 `i386`，不要据此把整台 `amd64` 机器改到 Ports；较新版本只提供部分 `i386` 包。若同时需要常规归档和 Ports，分别核对各条目的 `[arch=…]` 或 `Architectures:`，不要让每个仓库都请求全部架构。

### 代号匹配，还要看维护阶段

先查 [Ubuntu 发布周期](https://ubuntu.com/about/release-cycle) 和 [发行版状态表](https://wiki.ubuntu.com/Releases)。LTS 的标准安全维护、Ubuntu Pro 提供的扩展安全维护（ESM），以及旧仓库是否迁移，是三个不同的问题。

- **仍在标准维护期：** 例如 22.04 `jammy`、24.04 `noble`，应按各自代号选仓库。换成另一个代号不是受支持的系统升级方法。
- **历史案例：** 20.04 `focal` 的标准安全维护已于 2025 年 5 月结束。旧教程里的 `focal-updates` 和 `focal-security` 只说明当时的分支命名。今天维护遗留系统，应先用 `pro status`（如已安装 Ubuntu Pro 客户端）核对实际启用的服务和覆盖范围，保留托管条目并规划升级。不能仅凭标准维护结束就切到旧归档。
- **旧版本排查：** 14.04 `trusty`、16.04 `xenial`、18.04 `bionic` 都要单独核对延长支持资格。19.04 `disco`、19.10 `eoan`、23.04 `lunar` 是已结束支持的非 LTS 版本。只有确认对应套件已迁出、旧归档确有索引时，才按 [Ubuntu 社区的 EOL 升级说明](https://help.ubuntu.com/community/EOLUpgrades) 临时恢复访问，保留原代号并安排升级或重装。旧归档能恢复下载，不能恢复持续的安全维护。

## 找到 APT 实际读取的文件

Ubuntu 24.04 新安装通常使用 `/etc/apt/sources.list.d/ubuntu.sources`。较早安装或升级过的机器可能仍用 `/etc/apt/sources.list`，也可能两种格式并存。先列出标准位置的文件，再逐个查看相关条目：

```bash
for f in /etc/apt/sources.list /etc/apt/sources.list.d/*.list /etc/apt/sources.list.d/*.sources; do
  [ -f "$f" ] && printf '%s\n' "$f"
done
apt-cache policy
```

`apt-cache policy` 反映的是本地已有索引，适合记录改动前的来源和优先级，不能证明远端此刻可用。若源文件和输出对不上，还要检查 `apt-config dump` 中的 `Dir::Etc::sourcelist` 和 `Dir::Etc::sourceparts` 是否被重定向。

传统 `.list` 每行一个条目，行首 `#` 表示注释。deb822 的 `.sources` 用空行分段，`Enabled: no` 表示该段停用。两种格式可以描述同一仓库，**不要在新文件里再添加一份已生效的条目**。

| 传统格式 | deb822 字段 | 换源时保留什么 |
| --- | --- | --- |
| `deb`、`deb-src` | `Types:` | 前者取二进制包索引，后者取源码索引。只安装软件不必额外开启源码索引 |
| 仓库根地址 | `URIs:` | 这是本次通常唯一需要修改的部分 |
| 代号及后缀 | `Suites:` | 基础发行版、常规更新 `-updates`、安全更新 `-security`；按原设置保留可选的 `-backports`，日常系统不要新增测试用的 `-proposed` |
| 行末组件 | `Components:` | `main`、`restricted`、`universe`、`multiverse` 是软件分类，不是四个镜像站。保留原有范围，不为换源扩大范围 |
| `[arch=… signed-by=…]` | `Architectures:`、`Signed-By:` | 保留架构过滤和用于验证归档签名的密钥环 |

先把 PPA、硬件厂商源、Ubuntu Pro 和其他第三方源排除在修改范围之外。若文件头注明由 cloud-init 或配置管理工具生成，先查清持久配置入口，否则本地修改可能在重建时丢失。

## 先做一份能准确还原的备份

以下示例只修改一个现有的普通文件。若实际使用传统格式，把第一行换成 `src=/etc/apt/sources.list`。在同一个 Bash 会话中操作；如果是符号链接或托管文件，先停下确认管理方式。

```bash
src=/etc/apt/sources.list.d/ubuntu.sources
if [ -f "$src" ] && [ ! -L "$src" ]; then
  backup=$(sudo mktemp -d /var/backups/apt-source.XXXXXXXX) &&
    sudo cp -a -- "$src" "$backup/original" &&
    sudo cmp -- "$src" "$backup/original" &&
    printf '原文件：%s\n备份目录：%s\n' "$src" "$backup"
else
  printf '未找到普通源文件，请重新确认路径。\n' >&2
fi
```

只有最后打印出原文件和备份目录才继续。记下这一对路径，关闭终端后变量不会保留。每个要改的文件单独备份并记录对应关系。备份放在源目录之外，以免被 APT 当成另一份配置读取。`sudo` 要求验证时，终端通常不回显输入。

## 选镜像，再做最小改动

以 `noble`、`amd64` 为例，清华 TUNA 的 `https://mirrors.tuna.tsinghua.edu.cn/ubuntu/` 和阿里云的 `https://mirrors.aliyun.com/ubuntu/` 是两个候选地址，选一个即可。先从 [清华 Ubuntu 帮助](https://mirrors.tuna.tsinghua.edu.cn/help/ubuntu/) 或 [阿里云 Ubuntu 帮助](https://developer.aliyun.com/mirror/ubuntu) 核对路径。若是 `arm64`，应另查 [清华 Ports](https://mirrors.tuna.tsinghua.edu.cn/help/ubuntu-ports/) 或 [阿里云 Ports](https://developer.aliyun.com/mirror/ubuntu-ports)，不能只替换主机名而留下错误的目录。

选站时检查目标仓库的 `dists/noble/InRelease` 和 `dists/noble-updates/InRelease`，看 `Date`、`Architectures`、`Components` 是否符合预期，并对照官方归档判断同步进度。浏览器能打开文件只说明路径可达，签名仍须由 APT 验证。中科大、网易等候选站也适用同样的检查。云服务器还要区分公网和内网；阿里云 ECS 的内网端点以所在地域和当前云平台文档为准，不要把内网地址套到普通电脑上。

桌面用户可在备份后打开“软件和更新”，从“下载自”选择服务器，再检查实际改动。手动操作可用 `sudoedit "$src"`，无需先安装 Vim。两种方法选一种即可。

### 传统格式：只替换地址这一列

假设 22.04 `jammy` 的普通更新行如下：

```text
deb http://archive.ubuntu.com/ubuntu/ jammy-updates main restricted
```

确认清华站提供该套件后，将**原行**改为：

```text
deb https://mirrors.tuna.tsinghua.edu.cn/ubuntu/ jammy-updates main restricted
```

对同一归档的 `jammy` 和原本启用的 `jammy-backports` 逐行核对。原行若带方括号选项，完整保留；源码行按原启用状态处理。单独指向 `security.ubuntu.com` 的 `jammy-security` 行保持原样，避免普通镜像同步延迟影响安全更新。

### deb822：先看同一段包含哪些套件

下面展示 24.04 `noble` 普通归档段修改后的样子。假设原段已经具有这些套件、组件和密钥环，实际只修改 `URIs:` 一行：

```text
Types: deb
URIs: https://mirrors.aliyun.com/ubuntu/
Suites: noble noble-updates noble-backports
Components: main restricted universe multiverse
Signed-By: /usr/share/keyrings/ubuntu-archive-keyring.gpg
```

这不是完整文件。原有 `Suites: noble-security` 安全段要保留，包括它自己的 `URIs:` 和 `Signed-By:`。Ports 的安全套件可能与普通套件共用 Ports 地址，不要改成 x86 的安全仓库。

若同一段同时列出普通和安全套件，直接改 `URIs:` 会让它们一起迁移。要保留安全入口，可以先将原段分成空行隔开的两段：安全段只留 `noble-security` 和原地址，普通段只留其余原有套件并改地址；两段都保留原有类型、组件、架构和签名约束。若原段包含多个 URI 或复杂选项，先厘清对应关系，不能确定就保持不动。

## 验证更新，失败时恢复

保存后先看差异，再刷新索引。`diff` 返回 1 通常表示存在差异；若出现文件读取错误，先解决错误。

```bash
sudo diff -u -- "$backup/original" "$src"
```

确认差异仅涉及计划中的地址或分段后，再执行：

```bash
sudo apt update
apt-cache policy
apt-cache policy apt
```

验收时看三点：

1. 更新输出能看到目标站的基础和更新套件，以及预期的安全套件。缓存命中也正常，但若提示某些索引下载失败、沿用旧索引，就不能算通过。
2. `apt-cache policy` 中的来源、发行代号、架构和优先级符合预期，没有意外混入其他发行版。`apt-cache policy apt` 可以抽查候选版本来自哪里，但单个包没有安全更新不代表安全源缺失。
3. 没有签名异常、重复目标、缺失 Release 文件或意外的架构跳过提示。`apt update` 只刷新索引，不升级已安装的软件。需要升级时另行审阅 `apt list --upgradable` 和 `apt-get -s upgrade` 的结果，不把实际升级当作换源测试。

| 现象 | 优先检查 |
| --- | --- |
| `404` 或缺少 Release 文件 | 仓库根路径、套件拼写、是否已迁出。不要用新代号替代旧代号来消除报错 |
| 不支持某个架构 | 对照主架构、附加架构和仓库公布的架构，检查是否混用了 `ubuntu/` 与 `ubuntu-ports/` |
| 重复配置或 `Signed-By` 冲突 | 按报错中的文件和行号对照两种格式，撤销新增的重复项，不删除签名限制 |
| 签名无效、缺少公钥、元数据过期 | 核对系统时间、官方归档密钥环、地址和镜像同步状态。不要设 `trusted=yes`、关闭有效期检查或从陌生站点导入密钥 |
| 哈希不符、超时或证书错误 | 对照原站检查网络、代理、时间和镜像同步情况；稍后重试或恢复原站，不跳过校验 |

若新地址不可用，先停止安装和升级。确认变量仍对应本次修改，且文件没有被其他管理工具更新，再恢复备份：

```bash
sudo cp -a -- "${backup:?请先确认备份目录}/original" "${src:?请先确认原文件路径}" &&
  sudo cmp -- "$backup/original" "$src" &&
  sudo apt update
```

若改了多处，按记录逐一恢复并比对，全部恢复后再统一刷新索引。最后复查 `apt-cache policy` 和安全套件。恢复源文件只能还原仓库选择，不能撤销已经安装的软件包；这正是把换源和升级分开做的原因。

进一步核对可参考 [Ubuntu 软件包管理文档](https://documentation.ubuntu.com/server/how-to/software/package-management/)、[sources.list(5)](https://manpages.ubuntu.com/manpages/noble/en/man5/sources.list.5.html) 和 [apt-secure(8)](https://manpages.ubuntu.com/manpages/noble/en/man8/apt-secure.8.html)。不同 APT 版本的可用字段以本机手册为准。
