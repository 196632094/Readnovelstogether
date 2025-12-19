# 一起看小说 (Novel Together)

基于 Kotlin/Jetpack Compose (Android) 和 Node.js (Server) 的协同小说阅读应用。支持书架管理、实时聊天、好友系统以及独特的多人同步阅读功能。

## ✨ 主要功能

*   **📚 书架管理**：添加书籍、记录阅读进度、本地缓存。
*   **📖 沉浸阅读**：自定义字体大小、行高、背景色；支持翻页动画。
*   **🤝 好友系统**：搜索用户、添加好友、实时聊天。
*   **🔗 协同阅读**：
    *   创建阅读房间，邀请好友加入。
    *   **实时同步进度**：房主翻页，成员自动同步。
    *   **布局同步**：同步字体大小和分页，确保不同设备看到的内容一致。

## 🛠 技术栈

### Android 客户端 (Frontend)
*   **语言**：Kotlin
*   **UI 框架**：Jetpack Compose (Material Design 3)
*   **网络**：Ktor Client (OkHttp engine), Socket.io Client
*   **图片加载**：Coil
*   **架构**：MVVM (简化版)

### 服务端 (Backend)
*   **语言**：TypeScript
*   **运行时**：Node.js
*   **Web 框架**：Express
*   **实时通信**：Socket.io
*   **数据库**：LowDB (基于 JSON 文件的轻量级数据库，无需安装 MySQL/Mongo)

---

## 🚀 部署教程

### 1. 服务端部署 (Server)

#### 环境要求
*   Node.js >= 18.0.0
*   npm 或 yarn

#### 部署步骤

1.  **上传代码**：将 `server/` 目录上传至服务器。
2.  **安装依赖**：
    ```bash
    cd server
    npm install
    ```
3.  **构建项目**：
    ```bash
    npm run build
    ```
4.  **启动服务**：
    ```bash
    npm start
    ```
    *默认运行在 3000 端口。*

5.  **(可选) 使用 PM2 后台运行**：
    ```bash
    npm install -g pm2
    pm2 start dist/index.js --name "novel-server"
    pm2 save
    ```

#### 数据备份
*   所有数据（用户、书籍、聊天记录）存储在 `server/data.json` 文件中。
*   **重要**：请定期备份 `data.json` 文件。
*   上传的头像图片存储在 `server/uploads/` 目录。

---

### 2. 客户端打包 (Android App)

#### 环境要求
*   Android Studio Ladybug 或更新版本
*   JDK 17+

#### 配置 API 地址

在打包 APK 之前，你需要将 App 指向你的服务器地址。

1.  打开文件：`app/src/main/java/com/xxla/xiaoshuo/MainActivity.kt`
2.  找到约第 140 行的配置：
    ```kotlin
    // 修改为你的服务器 IP 或域名（注意：不要用 localhost，真机无法访问）
    // 如果在局域网测试，请使用电脑的局域网 IP (例如 192.168.1.100:3000)
    // 如果已部署到服务器，请使用服务器地址 (例如 https://api.example.com)
    
    const val baseUrl = "http://192.168.1.x:3000" // 你的服务器地址
    const val baseUrlR = "http://192.168.1.x:3000" // 通常与 baseUrl 相同
    ```

#### 构建 APK

**方法 A：使用命令行**
Windows:
```powershell
./gradlew assembleDebug
```
生成的 APK 位于：`app/build/outputs/apk/debug/app-universal-debug.apk`

**方法 B：使用 Android Studio**
1.  点击菜单栏 `Build` -> `Build Bundle(s) / APK(s)` -> `Build APK(s)`。
2.  构建完成后右下角会提示 `locate`，点击即可找到 APK 文件。

---

## 📂 项目结构

```
.
├── app/                 # Android 客户端源码
│   ├── src/main/java/   # Kotlin 源代码
│   └── build.gradle.kts # App 构建配置
├── server/              # Node.js 服务端源码
│   ├── src/             # TypeScript 源代码
│   ├── dist/            # 编译后的 JS 文件
│   └── data.json        # 数据库文件 (自动生成)
└── README.md            # 项目说明文档
```

## ⚠️ 注意事项

1.  **网络连接**：
    *   确保手机和服务器在同一网络下（局域网部署时）。
    *   如果部署在云服务器，请在安全组/防火墙中放行 **3000** 端口。
2.  **图片上传**：
    *   确保 `server/uploads` 目录具有写入权限。
