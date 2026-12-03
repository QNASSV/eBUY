# 本地部署

在仓库根目录启动 MySQL。确认 MySQL 就绪后，在 backend 目录启动 API。

```sh
docker compose -f deployments/docker-compose.yml up -d mysql
# 切换到 backend 目录
go run ./cmd/api
```

基础演示使用 MySQL，初次启动会初始化表、演示账号及 3 件商品。到 frontend 目录执行 npm ci 和 npm run dev 即可启动 Web。完整命令和账号见 [本地演示指南](../docs/deployment.md)。

Compose 还提供可选的 Nacos 和向量检索中间件。需要 Milvus 时再启动 milvus 及其依赖，镜像拉取问题见本地演示指南。
