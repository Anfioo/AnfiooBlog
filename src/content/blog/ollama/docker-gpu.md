---
title: Ubuntu 上用 Docker 运行 Ollama 的 GPU 检查清单
published: 2026-12-16
description: 在 Ubuntu 22.04 上分步验证 NVIDIA 驱动、Docker 容器设备可见性与 Ollama 推理负载，并保留 CPU 回退方案。
tags: [Ollama, 本地推理, Ubuntu, Docker, NVIDIA, GPU, 故障排查]
category: 人工智能
series: Ollama 本地推理
seriesOrder: 2
draft: false
---

容器能回答问题，为什么显卡利用率还是零？先别重装驱动。短回答可能刚好落在两次采样之间，模型也可能全程跑在 CPU 上。要区分这两种情况，需要把主机、容器和正在生成的模型分开看。

本文以 Ubuntu 22.04、NVIDIA 显卡和常规有根模式的 Docker Engine 为例。原生安装和其他硬件后端也能运行 Ollama，不必为了本地对话专门改用这套环境。

## 1. 主机能否识别显卡？

在 Ubuntu 主机上执行：

```bash
nvidia-smi
docker version
```

- [ ] `nvidia-smi` 能列出预期显卡、驱动版本和显存用量。记下空闲时的占用，稍后用来对照。
- [ ] `docker version` 同时返回客户端和服务端信息。

第一项失败，先按 [Ubuntu 驱动安装说明](https://documentation.ubuntu.com/server/how-to/graphics/install-nvidia-drivers/)处理主机驱动，并对照 [Ollama 硬件支持说明](https://docs.ollama.com/gpu)核对显卡和驱动。容器工具包替代不了主机驱动。

第二项失败，先[检查 Docker 服务](/posts/docker/ubuntu-engine/)和当前用户的访问权限。

## 2. 临时容器能否看到同一张卡？

如果已经配置过 GPU 容器，直接做下面的临时容器测试。首次配置时，按 [NVIDIA Container Toolkit 安装指南](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/latest/install-guide.html)核对发行版支持、配置软件源并安装工具包。安装后，常规 Docker Engine 的运行时配置如下：

```bash
sudo nvidia-ctk runtime configure --runtime=docker
sudo systemctl restart docker
```

这会修改 Docker 配置并重启服务，可能中断其他容器。共享主机应先安排维护窗口；Rootless Docker 请改用指南中的专门步骤。

用一次性容器隔离测试，首次运行可能拉取 Ubuntu 镜像：

```bash
docker run --rm --runtime=nvidia --gpus all ubuntu:22.04 nvidia-smi
```

- [ ] 对照主机输出，确认容器列出了预期设备。若提示运行时未知或无法选择 GPU 设备，回查工具包和 Docker 配置。若只是镜像拉取失败，尚未测到 GPU。

这一步只证明设备可见，还没有运行任何模型。

## 3. 保存模型，只在本机发布端口

先确认容器名、卷名和主机端口没有被其他服务占用。若原生 Ollama 已使用 `11434`，可以把映射左侧改为 `127.0.0.1:11435`，后面的主机请求也要同步换端口。

```bash
docker volume create ollama-data
docker run -d --name ollama-gpu --gpus all \
  -v ollama-data:/root/.ollama \
  -p 127.0.0.1:11434:11434 \
  ollama/ollama
docker port ollama-gpu
curl -fsS http://127.0.0.1:11434/api/tags
```

- [ ] 端口映射的主机地址是 `127.0.0.1`。不要省略这个地址；本例不需要向局域网发布服务。
- [ ] 接口返回模型列表，初次使用可以为空。这只证明服务可达。
- [ ] 重建容器时继续挂载同一个命名卷，避免重复下载。卷不是备份，不要随容器一起清理。需要复现环境时，记录镜像摘要和模型标识，别只记默认标签。

## 4. 在生成回答时确认 GPU 负载

先选择一个许可合适、能在本机运行的本地文本模型。下方用历史示例 `llama2`，请按模型库实际标签替换。先在终端 A 下载，避免把下载等待当作推理耗时：

```bash
docker exec ollama-gpu ollama pull llama2
```

在主机终端 B 开始连续采样：

```bash
watch -n 1 nvidia-smi
```

回到终端 A，发一个需要持续输出的请求：

```bash
docker exec ollama-gpu ollama run llama2 '请分十段介绍四季变化，每段举一个具体例子。'
```

趁回答还在生成，在终端 C 查看模型分配：

```bash
docker exec ollama-gpu ollama ps
```

- [ ] 找到对应模型，查看 `PROCESSOR`。全 GPU、CPU/GPU 混合和全 CPU 表示不同的模型分配方式，**这里的百分比不是实时 GPU 利用率**。
- [ ] 对照生成前、生成中和结束后的显存、利用率与进程变化。若有其他 GPU 任务，不能把整张卡的负载都算给 Ollama。

显存占用高但利用率低，可能只是模型仍驻留。若采样没赶上生成过程，重复一次长请求。若一直显示全 CPU，检查 `docker logs ollama-gpu` 中的设备识别与加载信息，再核对可用显存、模型大小和上下文长度。混合分配时可尝试更小的模型或更短的上下文后复查。

## 5. 需要先恢复服务时，显式回退到 CPU

若 GPU 运行时不可用，带 `--gpus all` 的容器可能根本无法启动。此时不要指望自动回退。若上面的 GPU 容器仍在运行，先用 `docker stop ollama-gpu` 释放端口，再启动不申请 GPU 的容器：

```bash
docker run -d --name ollama-cpu \
  -v ollama-data:/root/.ollama \
  -p 127.0.0.1:11434:11434 \
  ollama/ollama
docker exec ollama-cpu ollama list
```

- [ ] 确认原有模型仍在。把生成和 `ollama ps` 命令中的容器名换成 `ollama-cpu`，重新检查回答和处理器分配。CPU 推理仍需要足够的系统内存。

恢复 GPU 路线时先停止 CPU 容器，再启动原 GPU 容器，避免两个实例同时使用同一端口和数据卷。

官方参考：[NVIDIA 示例工作负载](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/latest/sample-workload.html)、[Ollama Docker 部署](https://docs.ollama.com/docker)、[Docker 端口发布](https://docs.docker.com/engine/network/port-publishing/)。只想在桌面上试用模型，可读[Ollama 本地文本对话与图像理解](/posts/ollama/chat-and-vision/)。
