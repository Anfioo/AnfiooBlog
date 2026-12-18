---
title: 自定义 Typora 插件菜单与样式覆盖
published: 2026-12-16
description: 用标题层级提示说明二级菜单的可见性与调用时机，再用局部 CSS 调整工具栏。
tags: [Typora, Markdown, 插件配置, 插件样式, TOML, CSS, 菜单定制]
category: 工具与效率
series: Typora 插件与主题
seriesOrder: 2
draft: false
---

在 typora_plugin 1.11.8 中，找不到菜单项，先查菜单配置；看得到却点不了，再查插件如何判断光标位置。要改工具栏的外观，才需要看样式。下面用「查看标题层级」这个菜单项来区分前两种情况。

## 设置菜单名称、可见性和顺序

二级插件的用户配置放在 `plugin/global/settings/custom_plugin.user.toml`。下面假设已有标识为 `headingInfo` 的插件，示例只说明配置字段，**单写这几行不会创建功能**。

```toml
[headingInfo]
name = "查看标题层级"
enable = true
hide = false
order = 5
```

`name` 是读者看到的名称，节名则要与插件标识一致。`enable` 决定是否启用，`hide` 只决定是否隐藏菜单入口。若希望少用的项目往后排，调大 `order`；它也接受负数。保存并重启后，在「常用插件 → 二级插件」中检查顺序。

## 从加载到点击

假设光标现在落在二级标题里，理想结果是看到「当前为二级标题」，正文、文件和剪贴板都不变。可以按下面的时机理解各个接口：

- **加载时**：`beforeProcess` 做前置检查，`init` 准备初始状态。`process` 在初始化时运行，不应在这里提示标题层级，因为此时用户还没选择标题。
- **打开菜单时**：`selector` 限定入口在正文标题处可用，`hint` 提示「将光标放在标题中查看层级」。换到普通段落，入口即使可见也不应给出上一处标题的结果。
- **点击时**：`callback` 根据本次调用传入的 `anchorNode` 判断所在标题，只显示层级。若插件声明了 `hotkey`，快捷键也可以触发同一个回调。

因此，找不到菜单项先查 `enable` 和 `hide`；能看见却不能用，先检查光标所在位置。

## 只调整工具栏外观

先看插件的 TOML 是否已有合适选项。没有时，再区分两种 CSS 用法：

**新增一条规则**：在 `plugin/global/user_styles/customize.css` 中追加局部样式。例如只给工具栏加圆角，不改正文或其他面板：

```css
#plugin-toolbar {
  border-radius: 8px;
}
```

[下载工具栏圆角 CSS 示例片段](https://siloapi.anfioo.com/blog/Typora%20%E6%8F%92%E4%BB%B6%E4%B8%8E%E4%B8%BB%E9%A2%98/assets/toolbar-radius-ae32dedb0d54.css)（42 B）。将片段追加到用户的 `customize.css` 末尾，不要替换原文件。

**替换某个插件的样式文件**：若需要调整多处布局，把 `plugin/global/styles/toolbar.css` 完整复制到 `plugin/global/user_styles/toolbar.css`，只改副本。同名文件优先取用户版，并非把两个文件逐行合并。保留 `${topPercent}` 这类占位符，加载时插件会填入实际值。

重启后打开工具栏，对照修改前的边角和位置。升级后若布局错位，先备份并移走同名用户副本，让插件重新读取自带样式；若用的是 `customize.css`，只撤回新增规则。整篇文档的明暗和排版则应从主题入手。

相关：[Typora 插件配置、常用功能与恢复](/posts/typora/plugin-settings/) · [Typora 主题安装与 Mdmdt 显示检查](/posts/typora/mdmdt-theme/)。上游参考：[typora_plugin](https://github.com/obgnail/typora_plugin)（1.11.8 的 custom 与 user_styles 说明）。
