---
title: Ubuntu 安装 Docker Engine 与服务检查
published: 2026-12-16
description: 核对 Ubuntu 版本，配置 Docker 官方签名仓库，并分层检查服务和容器运行状态。
tags: [Docker, Docker Engine, Ubuntu, Linux, APT, systemd, 服务管理, 安装]
category: 容器技术
series: Docker 安装与容器管理
seriesOrder: 1
draft: false
---

以下步骤适用于使用 systemd 的全新 Ubuntu 主机，需要 sudo 权限和可用的网络。

配置 Docker 软件源前，先查清系统版本和代号。旧安装记录里的 **Ubuntu 20.05** 是误记，不要据此猜测版本或填写发行代号。

## 先核对机器

```bash
cat /etc/os-release
dpkg --print-architecture
dpkg -l docker.io docker-compose docker-compose-v2 docker-doc podman-docker containerd runc docker-ce
```

把 `ID`、`VERSION_ID` 和架构与 [Docker 官方 Ubuntu 安装页](https://docs.docker.com/engine/install/ubuntu/)的支持列表对照。若不是 Ubuntu、版本不受支持或 `VERSION_CODENAME` 为空，先停下核实。`dpkg` 输出中的 `ii` 表示已安装。若已有容器引擎或独立的 containerd，先核实服务依赖、工作负载和备份，再按官方冲突包清单安排迁移。

## 只为 Docker 仓库指定签名密钥

旧教程采用 `apt-key`。这里将公钥存入独立文件，用 `Signed-By` 限定用途。若已有 Docker 软件源或下列同名文件，先核对，不要重复添加或覆盖。

```bash
sudo apt update
sudo apt install ca-certificates curl
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc
```

确认下载成功后，在 Bash 中读取本机代号，生成 APT 的 deb822 格式配置：

```bash
. /etc/os-release
sudo tee /etc/apt/sources.list.d/docker.sources > /dev/null <<EOF
Types: deb
URIs: https://download.docker.com/linux/ubuntu
Suites: ${VERSION_CODENAME:?Ubuntu codename missing}
Components: stable
Architectures: $(dpkg --print-architecture)
Signed-By: /etc/apt/keyrings/docker.asc
EOF
sudo apt update
apt-cache policy docker-ce
```

确认没有签名错误，且候选版本来自 `download.docker.com/linux/ubuntu` 的对应套件。候选为空时回查代号、架构和更新日志，不要关闭签名验证。确认无误后安装：

```bash
sudo apt install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

## 分三层验收

1. **服务**：`sudo systemctl is-active docker` 检查现在是否运行，`sudo systemctl is-enabled docker` 检查是否随系统启动。服务未运行时用 `sudo systemctl start docker` 启动。失败时查看 `sudo journalctl -u docker -n 50 --no-pager`。
2. **连接**：`sudo docker version` 应同时列出 Client 和 Server。仅有客户端版本不能证明引擎可用。
3. **执行**：`sudo docker run --rm hello-world` 用一次性容器检查创建和运行。没有缓存时还需要拉取镜像，网络错误不一定是服务故障。

旧服务笔记中的 `sudo systemctl restart docker` 和 `sudo systemctl stop docker` 作用于整台主机的服务，可能中断其他容器。只想停止单个实例时，应核对容器名后使用 `docker stop`。开机启动与访问权限另见 [Linux 安装后配置](https://docs.docker.com/engine/install/linux-postinstall/)。

[下一篇：Windows 上的 Docker Desktop 与虚拟化选项](/posts/docker/windows-desktop/)
