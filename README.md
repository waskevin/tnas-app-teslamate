# TeslaMate for TerraMaster TOS

TOS 应用仓库说明：TeslaMate 的容器化部署与应用中心打包准备。

## 应用简介

TeslaMate 是一个可在自有 NAS 上运行的容器应用。

- 上游项目：https://github.com/teslamate-org/teslamate
- Docker 镜像：teslamate/teslamate:4.4
- 项目仓库：https://github.com/waskevin/tnas-app-teslamate

## 双架构支持

本项目按双架构准备，目标平台为 linux/amd64（x86_64）和 linux/arm64（aarch64）。镜像版本固定为 4.4，不使用 latest。

## Docker Compose 运行示例

```bash
docker compose up -d
```

官方部署包含 TeslaMate、PostgreSQL、Grafana 和 Mosquitto；TeslaMate 监听 4000，TOS 映射为 10160。Grafana 保持在 Compose 内网。

## 配置与数据

- `teslamate_import`、`teslamate_db`、`teslamate_grafana`、`mosquitto_conf` 和 `mosquitto_data` named volumes 持久化数据。
- `ENCRYPTION_KEY` 和 `DATABASE_PASS` 可通过环境变量覆盖，示例值不应直接用于公网生产。
- 本仓库不包含密码、令牌或私钥。

## 合规与维护

- 来源：上游项目和 Docker Hub 镜像。
- 版本：固定版本标签；默认不使用 privileged 和 host network。
- 本仓库仅包含 TerraMaster 应用说明与打包准备文件，不代表已提交 TerraMaster 审核。

## 相关链接

- 上游：https://github.com/teslamate-org/teslamate
- 镜像：https://hub.docker.com/r/teslamate/teslamate
