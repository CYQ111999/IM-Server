# IM-Server

基于 Go 的即时通讯（IM）服务端二次开发学习项目。核心架构来自 [OpenIM Server](https://github.com/openimsdk/open-im-server) v3.8，保留上游 Apache-2.0 许可证与归属；本仓库在此基础上做模块剥离、注释中文化与中文文档重构。

> 定位：学习与面试讲述用项目，非独立从零实现的商业系统。

## 技术架构

- **接入层**：`openim-api`（Gin REST 网关）、`openim-msggateway`（WebSocket 长连接）。
- **业务层**：`auth` / `user` / `friend` / `group` / `msg` / `conversation` 等 gRPC 服务。
- **消息链路**：`msg-rpc` → Kafka → `msgtransfer` 分发；在线走 Redis + WebSocket 下发，离线落 MongoDB。
- **基础设施**：gRPC + Protobuf、Kafka、Redis（含本地缓存）、MongoDB、etcd、MinIO（可选）。
- **工程化**：Mage 构建、Docker Compose 一键启动、YAML 配置、Zap 日志。

## 文档

完整架构图、目录说明、配置说明、开发指南与模块文档见：

- [项目完整 README](open-im-server-main/README.md)
- [中文开发文档](open-im-server-main/docs)

## 快速开始（摘要）

```bash
docker compose --env-file .env up -d
mage build
mage start
```

Web 演示端：`http://localhost:11001`；管理后台：`http://localhost:11002`。完整前提与注意事项以[项目完整 README](open-im-server-main/README.md)为准。

## 许可证

基于 Apache-2.0 许可的 OpenIM Server 二次开发，保留原始 `LICENSE` 文件。
