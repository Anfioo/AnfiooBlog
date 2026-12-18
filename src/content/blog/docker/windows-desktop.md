---
title: Windows 上的 Docker Desktop 与虚拟化选项
published: 2026-12-16
description: 按系统条件选择 WSL 2 或 Hyper-V，核对硬件虚拟化和实际容器模式。
tags: [Docker, Docker Desktop, Windows, WSL, WSL2, Hyper-V, 虚拟化]
category: 容器技术
series: Docker 安装与容器管理
seriesOrder: 2
draft: false
---

本系列的 Nginx 和 PHP 示例使用 Linux 容器。Windows 上的 Docker Desktop 可以通过 WSL 2 或受支持的 Hyper-V 后端提供 Linux 环境。选择 Hyper-V 不等于切换到了 Windows 容器。

## 先查版本和硬件

用 `winver` 查看 Windows 版本和内部版本号，再从系统信息确认版本类型与架构。对照 [Docker Desktop 官方安装要求](https://docs.docker.com/desktop/setup/install/windows-install/)，确认当前安装包支持你的系统后，再从该页下载。尤其是 Windows 10，不要只看旧教程里的版本要求。

在任务管理器的“性能 → CPU”查看虚拟化状态。如果显示禁用，先查设备厂商的 UEFI 设置说明；受管设备请管理员处理。在虚拟机里安装还要确认宿主平台支持并开放嵌套虚拟化。

## 分支一：使用 WSL 2

主要开发 Linux 项目且系统符合要求时，可优先选择 WSL 2。在 PowerShell 中检查：

```powershell
wsl --status
wsl --version
wsl --list --verbose
```

`wsl --version` 显示组件版本，列表中的 `VERSION` 则表示各发行版使用 WSL 1 还是 WSL 2。尚未安装时按[微软 WSL 安装指南](https://learn.microsoft.com/zh-cn/windows/wsl/install)操作；组件过旧时可用 `wsl --update` 更新。按提示完成重启。如果 Ubuntu 仍提示虚拟化错误，可对照 [WSL 2 安装 Ubuntu 与虚拟化检查](/posts/wsl/ubuntu-install/)逐项排查。

安装 Desktop 时选择 WSL 2 后端，启动后在 General 设置中确认，部分版本会自动选择。要从自己的 Linux 发行版终端调用 Docker，再检查 Resources → WSL Integration 中该发行版的开关。只用 PowerShell 时，无须另外在 Ubuntu 中安装一套引擎。

## 分支二：旧版 Hyper-V 选项怎么读

团队指定 Hyper-V 时，先确认 Windows 版本类型和 Desktop 安装模式支持该后端。旧 Windows 10 经验中的入口是 `optionalfeatures.exe`，即“启用或关闭 Windows 功能”。展开“Hyper-V”后有两组不同的选项：

- **Hyper-V 管理工具**提供管理界面等工具。只安装管理工具不能说明虚拟化平台已运行。
- **Hyper-V 平台**下列有“Hyper-V 服务”和“Hyper-V 虚拟机监控程序”。按官方安装要求启用所需组件并重启。

找不到这一项时先核对系统支持范围。WSL 2 同样依赖硬件虚拟化，但不要求照搬旧教程的整套管理选项。

## 验证容器模式

```powershell
docker context show
docker version
docker info --format '{{.OSType}}'
```

确认上下文指向本机 Desktop，再看是否有 Server 信息。最后一项为 `linux` 才符合后续示例；它不能单独证明使用了哪种后端。若 PowerShell 正常而发行版终端异常，再查 [Docker 官方 WSL 集成说明](https://docs.docker.com/desktop/features/wsl/)。需要 Windows 容器的项目应另查安装页的系统限制和模式切换要求。

[上一篇：Ubuntu 安装](/posts/docker/ubuntu-engine/) · [下一篇：容器启动与端口映射](/posts/docker/port-mapping/)
