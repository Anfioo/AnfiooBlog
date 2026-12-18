---
title: Linux 防火墙状态与规则管理的版本差异
published: 2026-12-16
description: 对比 CentOS 和 Ubuntu 上的 iptables、firewalld 与 UFW，用只读命令区分服务状态、当前规则和重启后会加载的配置。
tags: [Linux, 防火墙, CentOS, Ubuntu, iptables, firewalld, UFW, 配置管理]
category: 系统运维
series: Linux 网络服务管理
seriesOrder: 2
draft: false
---

看到 `firewalld` 显示 `active`，能否确认某项访问符合策略？不能。它只说明服务处于活动状态。反过来，某个管理工具显示未启用，也不能断定内核没有过滤规则。

管理员在自有主机上核对防护时，最好把结论分成三栏：**谁在管理、现在执行什么、下次加载会恢复什么**。本文只列本机只读查询，不通过改变防护状态来排查故障。

## 先选对管理工具

| 系统与适用条件 | 管理方式 | 最容易误读的地方 |
| --- | --- | --- |
| CentOS 6，沿用发行版传统服务脚本 | `iptables` 和 `ip6tables` 服务分别管理两种地址族 | 服务脚本负责装载规则，不需要常驻一个同名进程 |
| CentOS 7，采用默认的 firewalld 方案 | systemd 管服务，`firewall-cmd` 查区域和规则 | 默认区域不一定是业务接口或来源实际所属的区域 |
| Ubuntu 22.04、24.04 LTS，已选用 UFW | `ufw` 管理主机防火墙策略 | UFW 的状态和规则摘要不代表其他工具维护的全部规则 |

CentOS 6 和 7 均已结束常规维护，这里只用于识别遗留环境。CentOS 7 也可能改用 `iptables-services`。先核对主机维护记录；如果实际管理工具与表中条件不符，或多个工具同时写入规则，先确认责任归属，不要依次套用各套方案。

## 分系统核对当前状态和持久配置

### CentOS 6：区分服务脚本与内核规则

```bash
sudo service iptables status
sudo chkconfig --list iptables
sudo iptables -S
```

第一行查看服务脚本报告，第二行查看各运行级别的启动设置，第三行列出当前 IPv4 默认 `filter` 表的链策略和规则。`-S` 不指定表时并不展示所有表。启用 IPv6 且由传统服务管理时，还要单独核对：

```bash
sudo service ip6tables status
sudo chkconfig --list ip6tables
sudo ip6tables -S
```

传统服务通常从 `/etc/sysconfig/iptables` 和 `/etc/sysconfig/ip6tables` 恢复规则。将对应文件中的过滤表与当前链策略、规则顺序和跳转目标对照。启动设置不能证明文件内容正确，当前规则也不一定已经写入文件。

### CentOS 7：对照同一区域的两份配置

```bash
systemctl is-active firewalld.service
systemctl is-enabled firewalld.service
sudo firewall-cmd --state
```

`is-active` 看现在，`is-enabled` 看单元的启用设置。确认守护进程正在运行后，再查区域：

```bash
sudo firewall-cmd --get-active-zones
sudo firewall-cmd --get-default-zone
```

先按来源和接口找出业务所属区域，再看默认区域是否适用。假设已确认目标区域为 `public`，可以这样对照；实际核对时应替换为本机确认的区域名：

```bash
sudo firewall-cmd --zone=public --list-all
sudo firewall-cmd --permanent --zone=public --list-all
```

第一行查运行时配置，第二行查永久配置。重点对照目标策略、服务、端口和富规则。接口绑定还可能由网络连接配置提供，不能只按两段输出是否逐字相同来验收。

例如，某项服务只出现在运行时列表中，说明该区域的永久服务列表没有同一项。下次从永久配置重新加载时，这项临时设置可能消失。先查审批记录和有效期，不要把全部运行时差异一并固化。

### Ubuntu：把 UFW 摘要与启动配置分开看

```bash
sudo ufw status verbose
sudo ufw status numbered
```

前者用于核对 UFW 状态及启用时的默认策略，后者便于按顺序复核用户规则。编号会随规则变化，不适合作为长期审批标识。记录时应写明方向、协议、来源、目标、动作和地址族。

持久化核对包括 `/etc/ufw/ufw.conf` 中的启用设置、`/etc/default/ufw` 中的默认策略和 IPv6 设置，以及 `/etc/ufw/` 下对应的用户规则与前后置规则文件。`status` 不会完整列出这些文件的所有内容。若显示 `inactive`，只能据此记录 UFW 未启用，不能推断其他规则不存在。

## 怎样判断一条规则的影响

单条规则只对满足条件并且执行到该位置的流量起作用。核对时，先分清流量是发往本机还是由本机转发，再查地址族、接口或区域、协议和地址范围，最后结合前序规则、链跳转与默认策略判断。**一条允许规则不是关闭防火墙；一条拒绝规则也不能证明其他路径均被拒绝。**

如果问题是网站变更后出现错误，先看 [Nginx 服务启停、配置检查与平滑重载](/posts/linux/nginx-reload/)。服务配置是否生效、请求是否到达应用，与主机过滤策略是否符合审批，是三个不同的问题。

## 变更审批与恢复检查

1. **变更前**：在受控位置保留当前规则和持久配置的基线，注明管理工具、适用范围、临时项到期时间和恢复负责人。确认有独立管理通道及可用的已批准恢复版本。
2. **审批时**：逐项说明业务理由、最小必要范围、是否持久化、验收条件和回退触发条件。未能解释的差异不纳入本次变更。
3. **变更后**：重复对应的只读查询，核对两种地址族、默认策略和非目标规则。结合已有管理会话、业务监控及本机日志检查异常；已有连接仍在并不能证明新连接的策略正确。
4. **需要恢复时**：由责任人按获批预案恢复相应配置，分别复核运行时和持久层。若尚未经历计划内的重新加载或启动，把“重新加载后是否按预期恢复”标为待验证，不为验收临时重启主机。

## 官方参考

- [Red Hat Enterprise Linux 6 安全指南：iptables 防火墙](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/6/html/security_guide/sect-security_guide-iptables_firewall)（传统服务机制参考）
- [firewalld：运行时与永久配置](https://firewalld.org/documentation/configuration/runtime-versus-permanent.html)
- [firewalld：firewall-cmd 手册](https://firewalld.org/documentation/man-pages/firewall-cmd.html)
- [Ubuntu Server：防火墙与 UFW](https://documentation.ubuntu.com/server/how-to/security/firewalls/)
