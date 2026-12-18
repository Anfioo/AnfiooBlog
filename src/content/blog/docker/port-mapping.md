---
title: Docker 容器启动与端口映射
published: 2026-12-16
description: 用本机回环地址发布 Nginx 端口，区分创建、重新启动和在容器内执行命令。
tags: [Docker, 容器, Nginx, 端口映射, 容器网络, 故障排查]
category: 容器技术
series: Docker 安装与容器管理
seriesOrder: 3
draft: false
---

昨天停掉的容器，今天想接着用，通常用 `docker start` 就行。镜像是模板，实际运行的是容器。每次执行 `docker run`，Docker 都会尝试新建一个容器。

## 第一次创建：从访问地址倒推端口

假设终端能访问本机 Linux 容器引擎，名字 `web-demo` 和主机端口 8080 均可用。浏览器要访问 `http://127.0.0.1:8080/`，而官方 Nginx 镜像默认监听容器内的 TCP 80：

```bash
docker run -d --name web-demo -p 127.0.0.1:8080:80 nginx:alpine
docker ps --filter name=web-demo
docker port web-demo 80/tcp
curl -I http://127.0.0.1:8080/
```

`-d` 表示后台运行。`-p` 依次写 **主机绑定地址、主机端口、容器端口**。反查 `80/tcp` 时，应得到主机端的 `127.0.0.1:8080`。收到 HTTP 响应后还要检查状态码和页面内容。

省略绑定地址通常会向所有主机接口发布端口。本地开发建议显式绑定回环地址并使用受支持的新版本。Docker 官方提示，28.0.0 之前的版本存在同一二层网络中的其他主机仍可访问本机发布端口的情况。镜像中的 `EXPOSE` 声明也不能代替 `-p`。

## 第二次使用：根据状态选命令

| 目的 | 命令 | 条件或结果 |
| --- | --- | --- |
| 找回已退出的容器 | `docker ps -a --filter name=web-demo` | 核对名字、镜像和状态 |
| 重新启动 | `docker start web-demo` | 沿用已有配置 |
| 查最近输出 | `docker logs --tail 50 web-demo` | 查看启动错误和访问记录 |
| 打开交互终端 | `docker exec -it web-demo sh` | 容器正在运行且有 `sh` |
| 停止服务 | `docker stop web-demo` | 保留容器供下次启动 |

`exec` 后面写容器名或容器 ID，再接实际存在的程序。它不能启动已退出的容器，也不能假定精简镜像里有 Bash。退出这个额外的 `sh` 通常不会停止 Nginx 主进程。

## 有映射却打不开

先查容器是否退出，再核对 `docker port`。应用若只监听容器自己的 `127.0.0.1`，从容器网卡进入的请求仍可能失败。应用可以在容器内监听 `0.0.0.0:80`，同时主机端只绑定回环地址。

若主机 8080 已被占用，可给新容器另取名字并改用 `127.0.0.1:8081:80`。`docker start` 不能更改已有映射；替换旧容器前先核对数据去向。

官方依据：[端口发布及版本例外](https://docs.docker.com/engine/network/port-publishing/)、[run](https://docs.docker.com/reference/cli/docker/container/run/) 和 [exec](https://docs.docker.com/reference/cli/docker/container/exec/)。

[上一篇：Windows 虚拟化选项](/posts/docker/windows-desktop/) · [下一篇：镜像迁移](/posts/docker/image-transfer/)
