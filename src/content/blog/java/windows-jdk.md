---
title: Windows 下配置 JDK 与 JAVA_HOME
published: 2026-12-16
description: 在 Windows 上设置 JAVA_HOME 和 Path，通过命令位置与版本排查多套 JDK 冲突。
tags: [Java, JDK, Windows, JAVA_HOME, PATH, 环境变量, PowerShell]
category: 开发环境
series: Java 与 Maven 开发环境
seriesOrder: 1
draft: false
---

`java -version` 有输出，只说明终端找到了 Java 启动器。要确认开发环境可用，还得看编译器 `javac` 来自哪里，以及构建工具能否通过 `JAVA_HOME` 找到预期的 JDK。

## 1. 先找对安装目录

以下以 Windows 10/11 和 PowerShell 为例。已有项目先核对构建说明和持续集成使用的版本。新项目可选框架支持、发行方仍维护的长期支持版本，例如 JDK 17 或 21。应用要兼容 Java 8，不一定要求构建工具也运行在 JDK 8 上。

从发行方官网下载与系统架构匹配的 JDK。使用安装包时记下安装目录；使用 ZIP 时先解压到固定位置。打开目录，确认能同时找到 `bin\java.exe` 和 `bin\javac.exe`。只有前者时，检查是否误装了运行环境，或进入了错误的子目录。

## 2. 设置 JAVA_HOME 和 Path

在开始菜单搜索“编辑账户的环境变量”。记下原有 `JAVA_HOME` 值、Java 相关的 Path 条目及顺序。仅供自己使用时优先修改用户变量；系统变量会影响其他账户。

1. 新建或编辑 `JAVA_HOME`，填入上一步确认的 **JDK 根目录**，不加引号，也不追加 `\bin`。
2. 编辑同一作用域的 `Path`，单独新增 `%JAVA_HOME%\bin`。已有这一项就不必重复添加，保留其他软件的条目。
3. 逐层确认保存，完全退出并重新打开终端和 IDE。只在旧终端里新建标签页，仍可能沿用旧环境。

### 以 JDK 8 为例：JAVA_HOME 应指向哪一级目录？

如果项目明确要求 JDK 8，选择仍获维护的更新版。在变量窗口选中包含编译器的安装根目录，不要选部分 JDK 8 发行包里的 `jre` 子目录。

1. 在文件资源管理器中打开 JDK 8 的 `bin` 目录，确认其中有 `java.exe` 和 `javac.exe`。
2. 返回上一级，复制地址栏中的完整路径。例如，若编译器位于 `C:\Java\jdk8\bin\javac.exe`，就复制 `C:\Java\jdk8`。
3. 在“环境变量”窗口中新建或编辑 `JAVA_HOME`，将复制的路径粘贴到“变量值”，逐层点击“确定”保存。

历史示例参考 CSDN 博客《java 环境配置 (详细教程)》。原文以系统变量为例；仅供自己使用时可选用户变量，更新号和安装路径以本机为准。

Windows 环境变量名不区分大小写，建议统一写作 `JAVA_HOME`。现代 JDK 不必另找 `jre` 目录。无论新旧版，普通开发都不必把 `tools.jar`、`dt.jar` 写进全局 `CLASSPATH`。Maven 项目由构建工具组织依赖；手工运行程序时可用 `-cp` 指定本次运行的类路径。

## 3. 对照完整路径和短命令

先在新的 PowerShell 中查看变量。如果为空，先检查保存位置；有值时再按完整路径调用两个工具：

```powershell
$env:JAVA_HOME
& "$env:JAVA_HOME\bin\java.exe" -version
& "$env:JAVA_HOME\bin\javac.exe" -version
```

再检查省略路径时实际用的是哪一份：

```powershell
Get-Command java, javac -All | Select-Object Name, CommandType, Source
java -version
javac -version
```

分别比较两次 `java` 和两次 `javac` 的版本，并核对每个命令优先命中的位置。JDK 8 常显示 `1.8.0_…`，JDK 21 则以 `21` 开头。即使版本相同，也可能来自两个安装目录。

| 现象 | 先查哪里 |
| --- | --- |
| 完整路径找不到编译器 | 检查是否选了 JRE、解压目录的外层，或把 `bin` 写进了变量值。 |
| 完整路径正确，短命令仍是旧版 | 检查别名和旧启动器。系统 Path 中的旧项可能排在用户 Path 之前，只调整用户 Path 中的条目顺序未必有效。 |
| 终端正确，构建仍是旧版 | 重启 IDE，检查项目 SDK、构建运行时和 `mvn -v` 所示的 Java 版本。 |

**恢复：**还原原变量值和条目顺序。若原来没有 `JAVA_HOME`，仅移除本次新增的变量和对应 Path 项。重开终端重复两组检查，不要用整段新值覆盖原有 Path。

## 官方参考

- [Oracle：在 Windows 上安装 JDK 21](https://docs.oracle.com/en/java/javase/21/install/installation-jdk-microsoft-windows-platforms.html)
- [Oracle：JDK 8 的 PATH 与 CLASSPATH](https://docs.oracle.com/javase/tutorial/essential/environment/paths.html)
- [Microsoft：PowerShell 命令优先级](https://learn.microsoft.com/zh-cn/powershell/module/microsoft.powershell.core/about/about_command_precedence)

配套阅读：[Maven 仓库、镜像与 IDE 配置](/posts/java/maven-repositories/)。
