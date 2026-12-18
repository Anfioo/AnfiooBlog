---
title: Docker 镜像打包、迁移与加载
published: 2026-12-16
description: 按需选择原镜像或容器快照，校验 tar 归档，明确需要另外迁移的数据。
tags: [Docker, 容器, 镜像, 迁移, 备份恢复, 数据卷, SHA-256]
category: 容器技术
series: Docker 安装与容器管理
seriesOrder: 4
draft: false
---

如果只是把现成镜像带到离线机器，直接用 `docker save` 和 `docker load` 即可。[早期的镜像操作笔记](/posts/docker操作-镜像操作/)里先用了 `docker commit`，这一步只在需要保留容器可写层里的改动时才有必要。

## 先分清两个 ID

下面以源机上已有的 `web-demo` 容器为例。源机和目标机都使用 Linux 容器，两边的终端都能运行 `sha256sum`。

```bash
docker ps -a --no-trunc --filter name=web-demo
docker inspect --format '{{.Id}} {{.Image}}' web-demo
docker image ls --no-trunc
docker inspect --format '{{range .Mounts}}{{println .Type .Destination}}{{end}}' web-demo
docker diff web-demo
```

第二条中的 `.Id` 是容器 ID，`.Image` 是创建它时使用的镜像 ID。原标签后来可能指向了新版本。挂载清单告诉你哪些目录需要另外迁移；`docker diff` 只帮助定位可写层的增删改，不能代替内容审查。

## 两条路线只选一条

**A．搬运原镜像。** 确认 `demo-web:transfer-v1` 尚未被占用，再给容器实际使用的镜像添加这个标签：

```bash
docker image tag "$(docker inspect --format '{{.Image}}' web-demo)" demo-web:transfer-v1
```

**B．保留人工改动。** 检查文件内容和容器配置，排除私密配置和临时文件。确认允许短暂停顿后，用容器名作输入：

```bash
docker commit web-demo demo-web:transfer-v1
```

`commit` 默认会暂停运行中的容器以降低不一致的可能，但不保存进程内存。**挂载卷里的数据不在镜像中**，绑定挂载的主机目录也要另行迁移。长期维护宜将改动写入 Dockerfile。

## 源机保存，目标机校验

在空的工作目录中记录镜像 ID 和平台，再保存带标签的镜像：

```bash
docker image inspect --format '{{.Id}} {{.Os}}/{{.Architecture}}' demo-web:transfer-v1
docker image save -o demo-web-v1.tar demo-web:transfer-v1
sha256sum demo-web-v1.tar > demo-web-v1.tar.sha256
```

将归档和校验文件放到目标机同一目录。通过可信渠道核对源端摘要；随包传输的校验文件本身不能证明来源。在目标机确认平台兼容、没有需要保留的同名标签，再做校验：

```bash
sha256sum -c demo-web-v1.tar.sha256
```

只有校验通过才继续：

```bash
docker image load -i demo-web-v1.tar
docker image inspect --format '{{.Id}} {{.Os}}/{{.Architecture}}' demo-web:transfer-v1
```

对照源机记录核验同一平台的镜像 ID。`load` 不会启动容器。先恢复卷和项目文件，再根据部署说明重建端口、网络和挂载，最后核对服务响应与业务数据。

官方参考：[commit](https://docs.docker.com/reference/cli/docker/container/commit/)、[save](https://docs.docker.com/reference/cli/docker/image/save/)、[load](https://docs.docker.com/reference/cli/docker/image/load/) 与 [卷备份和恢复](https://docs.docker.com/engine/storage/volumes/#back-up-restore-or-migrate-data-volumes)。

[上一篇：端口映射](/posts/docker/port-mapping/) · [下一篇：容器与镜像清理](/posts/docker/cleanup/)
