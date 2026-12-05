# Codex Account Studio

Codex 账号管理、切换和本地 API 桌面工具。本仓库只提供 Windows 便携版下载、公告和更新记录。

## 下载与使用

1. 从 [最新 Release](https://github.com/tangyu0007/Codex-Account-Studio/releases/latest) 下载 `Codex-Account-Studio-portable.zip`。
2. 将 ZIP **完整解压**到单独文件夹，运行 `codex-account-studio.exe`。不要直接在压缩包预览窗口里启动。
3. 在应用中登录或导入账号；使用本地 API 时，从应用内操作“接入并重启 Codex”。

系统要求为 Windows 10/11 x64 和 Microsoft Edge WebView2 Runtime（系统通常已安装）。便携包已经内置账密+2FA 自动登录所需的 Python 3.11.9、Node.js 24.20.0 和固定版本依赖，普通用户无需另外安装 Python、Node.js 或执行 `pip install`。

## 功能与更新

- 管理多个 Codex 账号，查看额度并切换当前账号。
- 管理本地 API 账号池、连接状态、用量和会话。
- 显示当前版本与最新版本；有新版时可在应用内点击“更新”。

每次更新的具体内容见 [更新记录](CHANGELOG.md)，每个 GitHub Release 页面也显示该版本的变更。

应用更新会核对签名和 SHA-256，替换文件后重启。旧版文件保留在便携目录的 `.cas-backup-*` 文件夹中；更新失败时会尝试回滚。

账号池会在每次新请求前按可用额度选账号。如果某次请求已被上游以 `429` 限流，该次请求会停止并显示原因；不会把同一条请求自动重发到另一个账号。额度刷新后，后续新请求会按当时的账号池状态重新选号。

本仓库不存放开发项目源码。便携包内的第三方许可文件仍适用；EXE、Python 字节码、内置运行时和运行所需的 JavaScript 资源可能被逆向分析。

## 修改顶部推广

直接编辑仓库根目录的 `announcements.json`：

```json
{
  "schema": 1,
  "topBanner": {
    "enabled": true,
    "badge": "推广",
    "text": "这里填写广告文案",
    "ctaLabel": "了解更多",
    "ctaUrl": "https://example.com"
  }
}
```

只接受 HTTPS 链接。将 `enabled` 改为 `false` 可隐藏内容，顶部窄条仍保留。应用启动时及每六小时读取一次公告，广告修改不需要重新发版。

`latest.json` 和 `latest.json.sig` 是签名更新清单。更新版本时先上传 Release ZIP，再提交这两个文件；手工改清单而不重新签名会被客户端拒绝。
