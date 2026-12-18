---
title: Typora 插件配置、常用功能与恢复
published: 2026-12-16
description: 按菜单定位配置文件，用只读模式演示快捷键覆盖，并排查重启后配置不生效的问题。
tags: [Typora, Markdown, 插件配置, TOML, 快捷键, 备份恢复, 故障排查]
category: 工具与效率
series: Typora 插件与主题
seriesOrder: 1
draft: false
---

本文适用于已安装 **typora_plugin 1.11.8** 的 Typora。先在正文里点右键，找「常用插件」。按这一版的默认布局，能看到它说明插件菜单已加载；某项功能没出现时，还可以从「少用插件 → 启停插件」检查它是否启用。

## 从菜单找到对应的 TOML

打开插件包的 `plugin/global/settings/`。先用 `Ctrl+F` 在默认文件里查菜单上的中文名，确认所属小节，再到同组的用户文件里改值。

| 要改什么 | 只查阅 | 写入个人设置 |
| --- | --- | --- |
| 一级插件，如只读模式 | `settings.default.toml` | `settings.user.toml` |
| 「常用插件 → 二级插件」中的项目 | `custom_plugin.default.toml` | `custom_plugin.user.toml` |
| 集中管理快捷键 | `hotkey.default.toml` | `hotkey.user.toml` |

第三组需要启用 `hotkeyHub`。如果插件本身就有 `HOTKEY`，直接改它即可，不必再绑定一次。

**同一项先看用户值，没写才取默认值。** 如果另外启用了独立配置目录 `.config/typora_plugin/`，那里对应的用户文件优先级最高。排查时先确认自己改的是哪一份。只写有意改变的项，升级后其余设置才会跟随新默认值。

## 只改一个快捷键

只读模式默认用 `Ctrl+Shift+R` 切换。若这个组合键已被占用，先备份有效的 `settings.user.toml`，再把快捷键改为一个空闲组合，例如：

```toml
[read_only]
HOTKEY = "ctrl+alt+shift+r"
```

[下载只读快捷键 TOML 片段](https://siloapi.anfioo.com/blog/Typora%20%E6%8F%92%E4%BB%B6%E4%B8%8E%E4%B8%BB%E9%A2%98/assets/read-only-hotkey-62e3a38c7c96.toml)（40 B）。另存后，将 `HOTKEY` 合并到 `settings.user.toml` 的 `[read_only]` 节，不要重复声明该节，也不要用片段覆盖整份设置。

键名区分大小写。这个片段只改快捷键，不改 `READ_ONLY_DEFAULT`。如果没有其他设置覆盖默认值，启动后仍可编辑。

保存并重启 Typora，在空白文档里按一次新组合键，检查是否出现只读提示；再按一次，确认能恢复编辑。

## 代码围栏和表格怎么用

把鼠标移到代码块右上角，查看 `fence_enhance` 的按钮。阅读长文时用折叠收起细节，需要复用内容时点复制。格式化可能改变代码排版，如果只是查看原文，选折叠即可。

![代码块右上角的折叠、格式化与复制按钮](./assets/code-fence-controls-418e20ba51f9.png)

*图源：obgnail/typora_plugin 1.11.8，`assets/fence_enhance.png`。*

表格增强则要先把光标放进单元格，再打开「少用插件 → 表格增强」。如果普通段落中看不到可用操作，先换到表格内检查，不必急着改配置。

## 改完不生效或无法正常编辑

1. 只有快捷键失效：从菜单试同一功能。菜单能用时，检查按键冲突、键名大小写和独立配置目录。
2. 重启后一直只读：用菜单退出只读，检查 `READ_ONLY_DEFAULT` 是否被设为 `true`。撤去该项覆盖即可重新采用默认值。
3. 多项异常：退出 Typora，先还原最近改过的用户文件。没有备份时，先另存现有内容，再清空有效的 `settings.user.toml` 和 `custom_plugin.user.toml` 的内容，保留文件并重启。若也改过集中快捷键，单独还原 `hotkey.user.toml`。确认正常后逐节加回设置。

延伸阅读：[自定义 Typora 插件菜单与样式覆盖](/posts/typora/plugin-menu/)。上游参考：[typora_plugin](https://github.com/obgnail/typora_plugin)（本文按 1.11.8 整理）。
