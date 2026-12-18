---
title: Windows 下安装 Node.js 并验证 npm
published: 2026-12-16
description: 在 Windows 11 上选择 Node.js 版本和架构，安装后核对运行路径、版本及 PATH。
tags: [Node.js, npm, Windows, Windows 11, 安装, PATH, 环境变量]
category: 开发环境
series: Node.js 与 npm 配置
seriesOrder: 1
draft: false
---

装完 Node.js，先离开安装目录再查版本。这样既能验证程序能启动，也能检查日常工作目录里的终端能否找到它。

## 选对版本和架构

接手已有项目，先看项目说明、`.nvmrc` 或 `package.json` 中的 `engines.node`，选择满足要求且仍受支持的版本。没有项目限制时，优先选 [Node.js 官网](https://nodejs.org/zh-cn/download) 的 LTS（长期支持）版本。需要尝试新特性时再考虑 Current。支持周期见[官方版本说明](https://nodejs.org/en/about/previous-releases)。

在 Windows 11 的 **设置 → 系统 → 系统信息** 中查看“系统类型”。基于 x64 的处理器选 x64；基于 ARM 的 64 位设备优先选该版本提供的 ARM64 安装包。只看“64 位”还不能区分两者。

## 安装并重开终端

1. 如果以前装过 Node.js，先用下文的 `where.exe` 查看来源。已有版本管理器时，优先沿用它，避免和独立安装包争用 PATH。
2. 从官网下载对应架构的 Windows Installer（`.msi`）。运行向导，确认安装位置，保留 Node.js 运行时、npm 包管理器和加入 PATH 的选项。仅验证这两个程序不需要额外安装原生模块编译工具。
3. 安装完成后退出并重新打开终端应用。使用编辑器内置终端时，也要重启编辑器。只开一个新标签页可能仍会继承旧的环境变量。

## 在用户目录核对 Node.js 和 npm 的版本与路径

打开命令提示符（cmd.exe），运行：

```bat
cd /d "%USERPROFILE%"
node -v
npm -v
where.exe node
where.exe npm
node -p "process.execPath"
node -p "process.arch"
```

两个版本号分别属于 Node.js 和 npm，不要求相同。`where.exe` 列出候选位置，`process.execPath` 给出本次启动的 Node.js 路径，`process.arch` 表示运行时架构。版本查询不需要下载依赖，也不能证明软件源可访问。

## 找不到命令，还是启动了旧版本？

- **两个命令都找不到**：检查安装目录里是否有 `node.exe` 和 `npm.cmd`。文件齐全时，搜索“编辑账户的环境变量”，查看 Path。若缺少安装目录，把实际目录（例如 `C:\Program Files\nodejs`）作为单独一项加入用户 Path。不要填文件名或覆盖整个列表。重开终端再查。
- **版本不对**：对照 `where.exe node` 和 `process.execPath`，确认旧入口来自哪套安装，再用相应安装器或版本管理器处理。同一目录下同时列出 `npm` 和 `npm.cmd` 本身不代表装了两套 npm。
- **只有 npm 失败**：若缺少 `npm.cmd`，用安装程序检查 npm 组件。若只有 PowerShell 提示禁止运行 `npm.ps1`，可用 `npm.cmd -v` 区分脚本策略和安装问题，无需放宽系统策略。

如果只有后来安装的工具换个目录就失效，请看[npm 全局目录、镜像与权限问题排查](/posts/nodejs/npm-config/)。
