# eBUY 本地演示

## 启动顺序

1. 准备 Docker Compose、Go 1.24 或兼容版本、支持 Vite 7 的 Node.js 和 npm。在仓库根目录执行 README 中的 Compose 命令，等待 MySQL 就绪。
2. 在 backend 目录执行 `go run ./cmd/api`。浏览器访问 `http://127.0.0.1:8080/api/v1/health`，预期返回 `{"status":"ok"}`。
3. 在 frontend 目录执行 `npm ci` 和 `npm run dev`，打开 `http://127.0.0.1:5173`。后台通过 Vite 代理访问 API。
4. 用 Android Studio 打开 android-native，配置 SDK 35，创建并启动 Android 虚拟设备，然后运行 app 的 debug 版本。模拟器通过 `http://10.0.2.2:8080/api/v1` 连接本机。拼音输入和语音转写取决于虚拟设备安装的输入法及识别服务。

仓库内的 Compose 文件列出了六个中间件及镜像版本。本地验证中，MinIO 的指定镜像无法直接拉取，使用了 MinIO 上游相同发布标签 `RELEASE.2025-04-22T22-12-26Z` 的本地构建。这里提供源码，未分发模拟器、模型密钥或运行数据库。

## 本地演示账号

| 角色 | 入口 | 用户名 | 演示密码 |
| --- | --- | --- | --- |
| 买家 | Android | user | user123456 |
| 商家 | Web | merchant | merchant123456 |
| 管理员 | Web | admin | admin123456 |

## 体验路线

先用管理员账号检查初始商品，再用买家账号提出带预算和用途的问题。使用自有模型密钥调用真实对话时，可在管理员“调试观测”查看该次请求的决策记录。比较商品信息更新前后的推荐时，保留相同问题、模型与配置，并分别开启新会话。
