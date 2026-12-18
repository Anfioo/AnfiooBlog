---
title: Docker 容器与镜像的依赖及清理
published: 2026-12-16
description: 从停止容器仍引用镜像的报错入手，核对数据和引用范围，只清理确认不再使用的对象。
tags: [Docker, 容器, 镜像, 数据卷, 磁盘清理, 故障排查]
category: 容器技术
series: Docker 安装与容器管理
seriesOrder: 5
draft: false
---

`docker stop web-demo` 后，`docker ps` 已经看不到它，删除镜像却仍提示有已停止的容器在使用。原因是 `docker ps` 默认只列运行中的容器。停止进程没有删除容器记录，也没有解除它与镜像的关系。

## 先确定要释放什么

若只想释放主机监听端口，停止服务通常已足够。若打算用 `docker start` 恢复环境，请保留容器。只有准备放弃这个实例时才继续。

下面以容器 `web-demo` 和镜像 `nginx:alpine` 为例。实际操作应以报错中的对象为准，不要仅凭相似的名称判断。

```bash
docker context show
docker ps -a --no-trunc --filter name=web-demo
docker inspect --format '{{.Name}} {{.State.Status}} {{.Image}}' web-demo
docker image inspect --format '{{.Id}} {{json .RepoTags}}' nginx:alpine
docker ps -a --no-trunc --filter ancestor=nginx:alpine
```

确认上下文没有指向其他环境。比较容器的 `.Image` 和标签当前指向的 `.Id`。若不同，标签可能已移动，应改用报错中的镜像 ID 查询。`ancestor` 也可能列出使用后代镜像的容器，只能用作候选清单；逐个核对 `.Image` 才能确认直接引用。

## 删除前核对数据

```bash
docker inspect --format '{{range .Mounts}}{{println .Type .Name .Destination}}{{end}}' web-demo
docker diff web-demo
```

- **可写层**随容器删除。根据变更列表检查应用生成的文件，先备份需要保留的内容，并确认能够恢复。
- **卷**要记录卷名、挂载位置和恢复方式。匿名卷也要记下标识，否则新容器未必接回原卷。持续写入的数据应使用应用支持的一致性备份方式。
- **绑定挂载**的文件在主机上。核对实际源目录和备份，不要把删除主机文件当成清理容器的一部分。

如果容器由 Compose 等工具管理，先找到服务定义，确认不会被自动重建。无法确认用途或恢复方式时，停在检查阶段。

## 一次处理一个对象

确认示例容器已经停止、可写层不再需要，且无需恢复原实例后，才执行：

```bash
docker container rm web-demo
```

这里没有使用 `-v`，也没有强制删除。重新检查目标镜像的引用和标签。若其他容器仍有依赖，保留镜像并核对用途。只有确认目标标签不再需要、相关引用已处理，才执行：

```bash
docker image rm nginx:alpine
docker image ls --no-trunc
docker system df
```

`Untagged` 表示标签被移除，不代表所有层都已释放。比如上一篇路线 A 创建的标签仍可能指向同一镜像。即使最后一个标签已删除，其他镜像共享的层也可能继续占用空间。

旧笔记提供了停止与删除冲突的场景，这里只保留单对象流程。官方参考：[容器列表与过滤](https://docs.docker.com/reference/cli/docker/container/ls/)、[删除容器](https://docs.docker.com/reference/cli/docker/container/rm/) 和 [删除镜像标签或镜像](https://docs.docker.com/reference/cli/docker/image/rm/)。

[上一篇：镜像迁移](/posts/docker/image-transfer/) · [下一篇：挂载 PHP 项目](/posts/docker/php-mounts/)
