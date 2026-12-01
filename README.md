# SecTimeAgent V2

本仓库保存已经选定的 **v2 引擎源码**。执行环境继续使用现有旧 Worker `cairn-worker:competition`，Worker 镜像、文件快照及离线包不在本次上传范围内。

## 固定基线

| 项目 | 版本 |
| --- | --- |
| v2 源码提交 | `b813070b62ac32d737752c6e281c57e2a49f8a28` |
| 现有 Worker 标签 | `cairn-worker:competition` |
| 现有 Worker Image ID | `sha256:03f9a7b198f6599a0c3d10a4996e4b88ca38a5de39c6afd0daf32e73972fb7d9` |
| 能源示例提示词组 | `default` |
| 示例单项目 Worker 上限 | `2` |

`cairn/`、`container/`、Dockerfile 和示例配置均从上述提交逐字导出，文件哈希见 [源码清单](docs/v2-source-manifest.json)。后续 energy 提示词、scripted 路径覆盖旋钮及 lowrisk Worker 候选没有合入本版。仓库采用独立初始提交，旧项目 Git 历史不随源码导入。

`container/` 是 v2 自带的构建定义与规则文件，不包含旧 Worker 镜像内容。从 `container/Dockerfile` 重新构建不能保证得到上述旧 Worker 的工具链或 Image ID。

## 部署到 Linux

需要 Docker Compose、已缓存的旧 Worker，以及获准的模型网关和赛事 API。构建应用镜像需要提前准备构建依赖。正式运行从本地镜像启动，不自动拉取镜像或同步依赖。

```bash
cp dispatch.energy.example.yaml dispatch.energy.yaml
cp bridge.example.yaml bridge.yaml
sudo mkdir -p /opt/cairn-race/data/attachments /opt/cairn-race/data/server

# 先确认复用的是选定的旧 Worker。
docker image inspect cairn-worker:competition --format '{{.Id}}'
# 预期：sha256:03f9a7b198f6599a0c3d10a4996e4b88ca38a5de39c6afd0daf32e73972fb7d9

docker build -t cairn-app:energy .
docker tag cairn-worker:competition cairn-worker:baseline
# 只向旧 Worker 叠加 v2 的四处赛事规则文件，不重新安装工具链。
docker build --pull=false -f container/Dockerfile.energy -t cairn-worker:energy container
docker image inspect cairn-worker:energy --format '{{.Id}}'
```

启动前完成以下配置：

1. 在 `dispatch.energy.yaml` 填写模型网关、模型 ID 和密钥；将叠加后的实际 Image ID 写入 `container.expected_image_id`。这个 ID 与旧 Worker 基线 ID 不同。
2. 在 `bridge.yaml` 填写赛事 API 基址与起止时间。保留 Bridge、Dispatcher 与 Docker 宿主机一致的附件绝对路径。
3. 将赛事 `AGENT_TOKEN` 安全注入启动环境，仅供 Bridge 使用。

```bash
docker compose -f docker-compose.energy.yaml up -d --no-build
```

能源 Compose 已在 Server 设置 `CAIRN_DISABLE_HINTS=1`；单独运行 Server 时也要显式设置。Bridge 负责选题、15/20/30 分钟预算、实例生命周期、Flag 提交核验、超时归档与恢复。完整配置和回退说明见 [最小闭环说明](competition/energy-2026/minimal-loop.md)。其中指向原工作区 `output/` 的历史验收报告不包含在本仓库。

这份源码备份不表示已经接入正式赛事平台。部署后应使用实际镜像与网关完成调试题验收。

## 开发与测试

```bash
cd cairn
uv sync --frozen --group dev
uv run pytest tests -q
```

部分本地进程测试依赖 Linux/POSIX；外部 Race Mock 测试需要另行指定 `CAIRN_RACE_MOCK_SOURCE`。

## 来源与许可证

基于 [Cairn](https://github.com/oritera/Cairn) 开发。保留原有 [GNU AGPLv3 许可证](LICENSE)、作者信息与 [上游说明](README.upstream.md)。
