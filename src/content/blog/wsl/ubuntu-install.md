---
title: WSL 2 安装 Ubuntu 与虚拟化检查
published: 2026-12-16
description: 在 Windows 上检查硬件虚拟化，按系统版本选择 Ubuntu 安装方式，再确认发行版运行在 WSL 1 还是 WSL 2。
tags: [WSL, WSL2, Windows, Ubuntu, Linux, 虚拟化, PowerShell, 安装]
category: 系统运维
series: WSL 与 Ubuntu 运行环境
seriesOrder: 1
draft: false
---

先确认 Windows 能运行 WSL 2，再安装 Ubuntu。排查时要分清三个版本号：Windows 的内部版本号、WSL 软件本身的版本号，以及 Ubuntu 实例使用的是 WSL 1 还是 WSL 2。

## 安装前检查

1. 用 `winver` 查看 Windows 版本。简化安装命令适用于 Windows 11 或 Windows 10 版本 2004（内部版本 19041）及以上。命令可用的最低版本不代表系统仍在支持期内，优先选用仍受支持且已更新的系统。
2. 确认处理器支持硬件虚拟化和二级地址转换（SLAT）。在任务管理器的“性能 → CPU”查看“虚拟化”。若显示禁用，按厂商说明检查 UEFI/BIOS 中的 Intel VT-x 或 AMD SVM。若 Windows 本身是虚拟机，还需宿主支持并开放嵌套虚拟化。
3. 已有 WSL 时，先用 `wsl --list --verbose` 查看是否已有 Ubuntu。已有数据时不要为排错重装发行版。

## 现行路径：由 WSL 安装 Ubuntu

首次安装时，以管理员身份打开 PowerShell：

```powershell
wsl --install -d Ubuntu
```

按提示重启 Windows，打开 Ubuntu 完成首次初始化。已有 WSL 而缺少目标发行版时，先用 `wsl --list --online` 查可用名称，再将命令中的 `Ubuntu` 换成对应名称。需要特定 Ubuntu 版本时不要仅凭通用名称推断版本。

## 旧版手动路径：分开启用组件和更新内核

仅在维护旧环境时参考。微软列出的 WSL 2 历史下限为 x64 Windows 10 1903 的 18362.1049 或 1909 的 18363.1049；ARM64 需要 2004（19041）或以上。低于对应下限应先升级 Windows。

1. 在“启用或关闭 Windows 功能”中分别找到“适用于 Linux 的 Windows 子系统”和“虚拟机平台”，勾选这两项并确认，随后重启。无需照搬旧教程中其他功能的勾选状态。
2. 对使用旧版内置 WSL 的系统，按微软手动安装说明选择匹配 x64 或 ARM64 的 WSL 2 内核更新包。现行 WSL 的常规更新使用 `wsl --update`，不必重复安装旧内核包。
3. 在 PowerShell 中用 `wsl --set-default-version 2` 设置后续安装的默认代数，再从 Microsoft Store 安装并初始化 Ubuntu。该设置不会转换已有发行版。

## 如何判定安装结果

在 PowerShell 中查看：

```powershell
wsl --list --verbose
```

以目标行的 `VERSION` 为准：`2` 表示使用 WSL 2，`Stopped` 只表示当前没有运行。若为 `1`，先备份并确认磁盘空间充足，再考虑用 `wsl --set-version Ubuntu 2` 转换，名称以列表为准。若启动报虚拟化错误，先复查固件、虚拟机平台及重启是否完成。

进入 Ubuntu 后，查看 `/etc/os-release` 中的 `VERSION_ID` 确认 Ubuntu 版本。它与上面的 `VERSION` 列无关。

## 官方说明

[微软：安装 WSL](https://learn.microsoft.com/zh-cn/windows/wsl/install) · [旧版手动安装](https://learn.microsoft.com/zh-cn/windows/wsl/install-manual) · [WSL 故障排除](https://learn.microsoft.com/zh-cn/windows/wsl/troubleshooting)

## 相关阅读

[迁移 WSL 发行版并恢复默认用户](/posts/wsl/distribution-migration/) · [WSL 中 OpenSSH 服务的配置与自检](/posts/wsl/openssh/)
