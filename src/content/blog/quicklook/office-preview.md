---
title: 用 QuickLook 预览 Office 文件
published: 2026-12-16
description: 给 QuickLook 安装 OfficeViewer，按空格键预览 Word、Excel 和 PowerPoint 文件，排查图片能预览但文档打不开的问题。
tags: [QuickLook, Windows, OfficeViewer, 文件预览, Microsoft Office, 插件配置, 故障排查]
category: 工具与效率
series: QuickLook 文件预览
seriesOrder: 1
draft: false
---

文件夹里有几份名字相近的周报，想看看哪份包含本周数据？在 Windows 文件资源管理器里单击选中文件，按一下空格键，就能用 QuickLook 查看内容。要是图片能预览，表格却只显示文件信息，先检查 OfficeViewer 插件，不必急着重装 QuickLook。

## 没装 Microsoft Office，也能预览吗？

可以。QuickLook 主程序负责响应空格键、打开预览窗口；本文使用的 OfficeViewer 插件负责把 Office 文档渲染出来，不要求先安装 Microsoft Office。

**预览适合找文件，不代替编辑。** 要修改正文、核对公式重算结果或播放幻灯片动画，请用相应的办公软件打开原文件。

## 安装前，怎样确认主程序可用？

1. 如果还没安装 QuickLook，打开 [QuickLook 官方发行页](https://github.com/QL-Win/QuickLook/releases)，按发行说明选择适合当前 Windows 环境的版本，安装后启动。已有主程序则先试下一步。
2. 在文件资源管理器中单击一张本地 JPG 图片，按空格键。如果弹出 QuickLook 窗口并显示图片，说明主程序已响应。关闭预览窗口，再准备安装插件。
3. 打开 [OfficeViewer 官方发行页](https://github.com/QL-Win/QuickLook.Plugin.OfficeViewer/releases)，对照已安装的 QuickLook 版本查看插件的兼容性说明。两者独立发布，版本号不必相同。若发行说明没有列出你的版本组合，就不能据此认定兼容。

## 下载哪个文件？怎样安装？

1. 在选定的 **OfficeViewer** 发行条目下展开 **Assets**，下载以 `.qlplugin` 结尾的插件包。不要选 **Source code** 源码压缩包，也不要把压缩包改名当插件用。
2. 保持 QuickLook 运行。在文件资源管理器中打开下载目录，单击选中插件包，**按空格键**，而不是双击文件。
3. 在 QuickLook 窗口核对插件名称，点击 **安装（Install）**，等待安装完成。
4. 从任务栏通知区域的 QuickLook 图标菜单退出主程序，再从开始菜单或原启动位置重新打开。只关掉预览窗口并没有重启主程序。

## 如何验证三类文件都能预览？

各选一个内容熟悉、未加密、已保存在本地的小文件，逐个选中并按空格键。每次先关闭上一个预览窗口。判断标准是能看到文档内容，而不只是文件名和大小。

| 文件 | 建议核对的内容 |
| --- | --- |
| Word（.docx） | 标题和首段文字是否与原文一致 |
| Excel（.xlsx） | 表头和几格已知数据是否可读 |
| PowerPoint（.pptx） | 封面标题和下一页的图文是否可见 |

## 预览失败，先查哪一项？

- **连 JPG 都没反应**：确认 QuickLook 正在运行。退出文件重命名状态，单击文件列表里的图片再按空格，避免把空格输入搜索框或文件名。
- **图片正常，但没有安装按钮**：在资源管理器中显示文件扩展名，核对完整文件名是否以 .qlplugin 结尾。若下载的是源码包，回到插件发行页重新选择。
- **图片正常，三类文档都打不开**：先完整退出并重启 QuickLook。仍无效时，核对安装时显示的插件名称、主程序版本和插件发行说明，再决定是否更换版本。
- **只有某一类或某一个文件失败**：换一个同扩展名的简单文档对照。如果对照文件正常，检查原文件是否已完整下载、是否需要密码，以及能否在办公软件中正常打开。如果同类文件都失败，查看插件对该格式的支持说明。
- **能看到内容，但布局不同**：用原办公软件比对字体、分页和图表。涉及打印或交付时，以目标办公软件中的显示和打印预览为准。

## 安装使用和再分发，许可一样吗？

不能把主程序的许可直接套用到插件和第三方组件上。请分别查看 [QuickLook 项目](https://github.com/QL-Win/QuickLook) 和 [OfficeViewer 项目](https://github.com/QL-Win/QuickLook.Plugin.OfficeViewer) 对应版本的许可文件与说明。若要修改、编译或随其他软件分发插件，还要核对所用版本涉及的 [Syncfusion 许可条款](https://www.syncfusion.com/sales/licensing)。能下载安装发行包，不代表自动获得第三方组件的开发或再分发授权。
