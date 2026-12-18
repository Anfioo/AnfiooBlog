---
title: 迁移 WSL 发行版并恢复默认用户
published: 2026-12-16
description: 保留原有的 Ubuntu 实例，用新名称导入已核验的备份，恢复默认用户，确认文件和应用数据无误后再切换。
tags: [WSL, WSL2, Ubuntu, Windows, PowerShell, 迁移, 备份恢复, 用户管理]
category: 系统运维
series: WSL 与 Ubuntu 运行环境
seriesOrder: 2
draft: false
---

把迁移当作一次恢复演练：先让副本独立通过验收，再切换默认发行版。**整个过程不需要注销源发行版。**

## 确认名称和存储边界

在 PowerShell 中运行 `wsl --list --verbose`，记下源发行版的名称和 `VERSION` 列的值，以及带星号的默认发行版。示例假设源实例使用 WSL 2，目标名称尚未注册。替换示例值，选择已有的受保护备份目录和全新的目标目录，预留归档与展开副本所需空间。

在源发行版内用 `id -un` 和 `id -u` 本地确认日常普通用户及 UID。选几份关键文件作为验收样本。外部挂载、Windows 盘中的文件和 Windows 侧设置需单独核对。先按应用要求备份数据库、停止写入，关闭可能自动唤醒源实例的工具。

## 停止源实例并导出

以下 PowerShell 片段共用同一会话。任一步报错都应停下，查清原因再继续。源实例停止后，在验收前不要重新打开它。

```powershell
$src = 'Ubuntu'
$dst = 'Ubuntu-Moved'
$tar = 'D:\Backups\ubuntu-move.tar'
$dir = 'D:\WSL\Ubuntu-Moved'
if ((Test-Path -LiteralPath $tar) -or (Test-Path -LiteralPath $dir)) { throw '请另选新路径' }
wsl --terminate $src
if ($LASTEXITCODE -ne 0) { throw '停止失败' }
wsl --export $src $tar
if ($LASTEXITCODE -ne 0) { throw '导出失败' }
```

## 核验归档，再异名导入

```powershell
if ((Get-Item -LiteralPath $tar -ErrorAction Stop).Length -le 0) { throw '归档为空' }
$hash = (Get-FileHash -LiteralPath $tar -Algorithm SHA256 -ErrorAction Stop).Hash
$hash
tar.exe -tf $tar > $null
if ($LASTEXITCODE -ne 0) { throw '归档目录不可读' }
```

将摘要单独保存在本地。若移动归档，更新 `$tar` 并与最初的摘要比对。目录可读不代表所有数据可恢复，哈希也只能判断文件是否改变。归档可能包含私有数据，不要放入公开或同步目录。

```powershell
if ((Get-FileHash -LiteralPath $tar -Algorithm SHA256 -ErrorAction Stop).Hash -ne $hash) { throw '摘要不符' }
wsl --import $dst $dir $tar --version 2
if ($LASTEXITCODE -ne 0) { throw '导入失败，保留原实例' }
wsl --list --verbose
wsl -d $dst
```

## 恢复默认普通用户

导入实例可能默认进入 root。先在副本中用 `id -u` 检查当前身份，用 `id -u devuser` 确认原普通用户存在且 UID 与迁移前一致。`devuser` 仅为占位符；不存在时先核对归档，不要直接创建同名用户或批量修改所有权。

在副本内以必要权限编辑 `/etc/wsl.conf`，保留其他设置；若已有 `[user]` 段，修改其中的 `default`，不要重复添加段落。

```ini
[user]
default=devuser
```

保存并退出副本，确认没有未保存的任务，再回到 PowerShell：

```powershell
wsl --terminate $dst
wsl -d $dst -- id -un
wsl -d $dst -- id -u
```

用户名应符合预期且 UID 不为 `0`。再以默认身份进入副本，核对主目录、样本文件内容与权限、挂载位置和应用数据。两份实例若使用同一外部目录，验收时避免并发写入。

## 切换与回退

- 验收通过后，如需让不带参数的 `wsl` 打开副本，执行 `wsl --set-default $dst`。它选择发行版，不设置 Linux 用户。
- 导出、核验或导入失败时立即停止，不覆盖已有归档或残留目录。若副本已运行，先保存工作并停止副本，再用 `wsl -d $src` 返回源实例。
- 若已切换默认项，用 `wsl --set-default` 加原先带星号的名称恢复。副本的新写入不会自动回流；先单独保全增量数据，再决定如何合并。保留源实例和已核验归档，直到确认恢复可靠。

## 官方说明

[微软：WSL 基本命令](https://learn.microsoft.com/zh-cn/windows/wsl/basic-commands) · [导入发行版与默认用户](https://learn.microsoft.com/zh-cn/windows/wsl/use-custom-distro) · [wsl.conf 配置](https://learn.microsoft.com/zh-cn/windows/wsl/wsl-config)

## 相关阅读

[WSL 2 安装 Ubuntu 与虚拟化检查](/posts/wsl/ubuntu-install/) · [WSL 中 OpenSSH 服务的配置与自检](/posts/wsl/openssh/)
