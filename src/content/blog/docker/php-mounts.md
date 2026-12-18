---
title: 用 Docker Desktop 挂载 PHP 项目与处理端口冲突
published: 2026-12-16
description: 在 Windows 上只读挂载 PHP 项目，依次排查主机端口、HTTP 反向代理和 Swoole 扩展。
tags: [Docker, Docker Desktop, PHP, Composer, Swoole, 绑定挂载, 端口映射, Nginx]
category: 容器技术
series: Docker 安装与容器管理
seriesOrder: 6
draft: false
---

先让浏览器直连容器，再接入反向代理。这样出现错误时，可以分清是项目文件没挂进去、主机端口被占用，还是代理找不到上游。

## 从明确的项目入口开始

先确认 Docker Desktop 使用的是 Linux 容器，再用 PowerShell 进入可信项目的根目录。这里假设项目入口是 `public/index.php`。示例使用 Docker 官方 PHP CLI 镜像，版本应符合项目约束。PHP 内置服务器仅用于本地开发。

```powershell
Test-Path -PathType Leaf .\public\index.php
Get-NetTCPConnection -LocalPort 8080 -State Listen -ErrorAction SilentlyContinue
docker ps -a --filter name=php-local
```

第一项应为 `True`。若 8080 有监听者，先看下一节；若名字已使用，先查旧容器用途。条件满足后，在项目根目录运行：

```powershell
docker run -d --name php-local --mount "type=bind,source=$($PWD.Path),target=/app,readonly" -w /app -p 127.0.0.1:8080:8000 php:8.4-cli php -S 0.0.0.0:8000 -t public
```

`source` 是主机项目目录，`/app` 是容器内的挂载位置。`-w /app` 让 `-t public` 指向 `/app/public`，避免把整个项目作为网站根目录。容器内 PHP 监听 8000，浏览器访问主机的 8080。

```powershell
docker exec php-local php -r "var_dump(is_file('/app/public/index.php'));"
docker port php-local 8000/tcp
curl.exe -i http://127.0.0.1:8080/
docker logs --tail 30 php-local
```

文件检查应返回 `bool(true)`。若容器已退出，跳过 `exec`，先看日志。挂载会遮住镜像中 `/app` 的原有内容；项目缺少 `vendor` 时不会自动从镜像补齐。只读挂载也会阻止写入缓存和日志，可单独为确需写入的目录配置卷。

## 8080 被占用，改哪一端？

```powershell
docker ps --format 'table {{.Names}}\t{{.Ports}}'
Get-NetTCPConnection -LocalPort 8080 -State Listen | Select-Object LocalAddress,OwningProcess
```

先看 Docker 端口列表，再用任务管理器按 PID 核对主机进程。若已有服务要保留，选一个确认空闲的主机端口，例如把创建命令中的映射换成 `127.0.0.1:8081:8000`，浏览器也改用 8081。PHP 的监听端口仍为 8000。

创建失败可能留下同名容器。用 `docker ps -a` 核对后，另取未使用的名字或按上一篇流程处理旧实例。重启不能更改端口配置。如果没有监听者却仍提示绑定失败，再检查 Windows 的端口保留范围和本机策略。

## 代理运行在哪里？

直连正常后再接入代理。假设改用了主机端口 8081，且 Nginx **运行在 Windows 主机上**，可在已有的 `server` 块内配置：

```nginx
location / {
    proxy_pass http://127.0.0.1:8081;
    proxy_set_header Host $host;
    proxy_set_header X-Forwarded-Proto $scheme;
}
```

若代理也在容器中，`127.0.0.1` 指向代理容器自身。让两个容器加入同一用户自定义网络，假设 PHP 容器名为 `php-local`，上游应写成 `http://php-local:8000`。若只有代理需要向主机提供入口，PHP 容器可以不发布主机端口。

直连正常而代理返回 502，先核对地址、网络和协议。这里的 PHP 内置服务器使用 HTTP；换成 PHP-FPM 后应配置 FastCGI 和脚本路径，不能把 FPM 端口直接填进 HTTP 的 `proxy_pass`。

## Composer 包和 Swoole 扩展分开验收

旧 Windows 开发笔记把 Composer 和 Swoole 放在一起讨论。实际要分别回答两个问题：

1. **项目依赖是否齐全？** 对有锁文件的可信项目，在具备 Composer、与目标 PHP 环境匹配且可写的构建环境中运行 `composer install`。用 `composer check-platform-reqs` 检查实际 PHP 和扩展条件。不能假定 CLI 镜像自带 Composer，只读挂载也不能直接生成 `vendor`。
2. **实际运行 PHP 是否加载扩展？** `ext-swoole` 是平台要求，不是 Composer 自动安装的原生模块。编辑器提示包也不能替代运行时扩展。

```powershell
docker exec php-local php --ini
docker exec php-local php --ri swoole
```

若查不到扩展，先确认项目确实需要它，再按官方 PHP 镜像的扩展安装说明，在 Dockerfile 中固定兼容版本、安装并启用，重新构建和创建容器后复查。若实际服务使用 FPM，还需核对 FPM 加载的配置，不能仅凭 CLI 结果判断。

官方参考：[Docker 绑定挂载](https://docs.docker.com/engine/storage/bind-mounts/)、[PHP 官方镜像](https://hub.docker.com/_/php)、[PHP 内置服务器](https://www.php.net/manual/zh/features.commandline.webserver.php)、[Nginx 反向代理](https://nginx.org/en/docs/http/ngx_http_proxy_module.html#proxy_pass) 和 [Composer 平台依赖](https://getcomposer.org/doc/articles/composer-platform-dependencies.md)。

[上一篇：容器与镜像清理](/posts/docker/cleanup/)
