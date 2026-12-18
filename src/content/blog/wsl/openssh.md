---
title: WSL 中 OpenSSH 服务的配置与自检
published: 2026-12-16
description: 识别 Ubuntu 版本和服务管理方式，在本机核验 OpenSSH 配置、服务状态与权限边界。
tags: [WSL, Ubuntu, Linux, OpenSSH, systemd, 服务管理, 配置管理]
category: 系统运维
series: WSL 与 Ubuntu 运行环境
seriesOrder: 3
draft: false
---

如果只是从 Windows 进入 Ubuntu，直接用 `wsl -d Ubuntu` 即可，不需要启动 SSH 服务。以下步骤只用于检查自己 WSL 实例中已安装的 OpenSSH 服务端。

## 先确认所在环境

以下命令在目标发行版内以普通用户运行：

```bash
. /etc/os-release
printf '%s %s %s\n' "$ID" "$VERSION_ID" "$VERSION_CODENAME"
ps -p 1 -o comm=
dpkg-query -W -f='${Status}\n' openssh-server
```

以 `ID` 和 `VERSION_ID` 选择对应文档。Ubuntu 22.04 的代号是 `jammy`，不是 `resolute`。仅有 SSH 客户端不代表已安装服务端；若系统不是 Ubuntu 或服务端未安装，先停止，不能把缺少软件包当成启动失败。

## 确认谁管理服务

PID 1 为 `systemd` 时，分别查看服务和套接字单元：

```bash
systemctl is-active ssh.service
systemctl is-active ssh.socket
systemctl show ssh.socket -p Listen
```

`ssh.socket` 活跃时，可能由 systemd 按需启动服务。此时 `ssh.service` 暂未运行不一定是故障，监听设置也可能由套接字单元决定。不要为消除一条 `inactive` 提示同时启用两者。

若 PID 1 不是 `systemd`，且系统提供 Ubuntu 传统服务脚本，使用 `service ssh status`。两种管理方式都不适用时，先查明初始化方式，不要混用命令。

## 校验配置，不发起连接

服务端主配置为 `/etc/ssh/sshd_config`。检查其中的 `Include` 及对应片段；许多选项采用先读到的值，只看主文件末尾容易误判。不要把客户端的 `ssh_config` 当作服务端配置。

以下检查需要读取受保护的服务端文件，仅为校验临时提权。先执行第一条，退出码为 `0` 后再执行第二条：

```bash
sudo /usr/sbin/sshd -t
sudo /usr/sbin/sshd -T | grep -E '^(port|listenaddress|permitrootlogin|pubkeyauthentication) '
```

- `-t` 检查配置及启动所需文件。若失败，按本机提示区分语法、权限和运行目录问题，停止后续操作。不要通过放宽权限绕过错误。
- `-T` 显示解析后的配置，不代表运行中的进程已采用它。存在 `Match` 时，全局结果不能代表所有条件分支。
- 若已有非默认端口，只对照本机预期值。套接字激活模式还要核对 `Listen`。仅限本机时，应确认实际生效的监听范围只包含回环地址；通配地址不符合这一要求。范围不明或不符时不要启动或重载。
- 按最小权限原则核对禁止 root 登录的要求。公钥认证开关只表示配置策略，不证明认证成功。这里不进行登录验证，也不处理凭据。

## 按状态决定是否操作

仅在确有本机需求、配置校验通过、确认仅限回环且由独立服务管理时，才考虑下列操作。套接字激活模式不套用此表。

| 目的 | systemd 独立服务 | 传统服务脚本 |
| --- | --- | --- |
| 从停止状态启动 | `sudo systemctl start ssh.service` | `sudo service ssh start` |
| 已运行且支持重载时重读配置 | `sudo systemctl reload ssh.service` | `sudo service ssh reload` |

`start` 不会让已运行的服务重新读取配置。`restart` 会停止再启动，可能中断工作，不是例行自检步骤。只做状态检查时，两者都不需要。

操作后用原管理方式复查状态。若配置变更后校验失败，保留本机终端，恢复本次变更前的配置并重新校验。状态正常只能说明服务管理层的结果，不能据此宣称认证已通过。

## 官方说明

[微软：在 WSL 中使用 systemd](https://learn.microsoft.com/zh-cn/windows/wsl/systemd) · [Ubuntu：OpenSSH 服务端](https://documentation.ubuntu.com/server/how-to/security/openssh-server/) · [OpenSSH：sshd 参数](https://man.openbsd.org/sshd.8) · [Ubuntu 发行版列表](https://wiki.ubuntu.com/Releases)

## 相关阅读

[WSL 2 安装 Ubuntu 与虚拟化检查](/posts/wsl/ubuntu-install/) · [迁移 WSL 发行版并恢复默认用户](/posts/wsl/distribution-migration/)
