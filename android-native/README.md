# eBUY Android 买家端

使用 Java 原生客户端展示对话、商品卡片、商品详情和历史会话。

## 本地构建

准备 Android SDK 35 和 JDK。在本项目使用 JDK 21 验证了 debug 构建。

```sh
./gradlew assembleDebug
```

Windows 使用 gradlew.bat assembleDebug。产物位于 app/build/outputs/apk/debug/app-debug.apk。

通过 Android Studio 或 adb 安装到模拟器。调试版默认通过 http://10.0.2.2:8080/api/v1 访问宿主机 API。若端口或设备不同，可在调试版个人页修改服务地址。

- [后端启动与演示账号](../docs/deployment.md)
- [中文导购示例实拍](../docs/portfolio/buyer-keyboard-example.png)
