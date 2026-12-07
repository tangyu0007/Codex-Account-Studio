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
- 显示当前版本与最新版本；启动时、运行中每 5 分钟及返回窗口时检查，有新版时可在应用内点击“更新”。

每次更新的具体内容见 [更新记录](CHANGELOG.md)，每个 GitHub Release 页面也显示该版本的变更。

应用更新会核对签名和 SHA-256，替换文件后重启。旧版文件保留在便携目录的 `.cas-backup-*` 文件夹中；更新失败时会尝试回滚。

账号池会按可用额度选账号。上游明确返回某个账号额度用尽或登录失效时，本地 API 会在响应尚未输出前尝试其他可用账号。模型容量不足时会做一次有限补试，并遵守上游要求的等待时间。已经开始输出的请求不会重放。

本仓库不存放开发项目源码。便携包内附简明使用说明和第三方许可文件。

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

版本文件由发布流程维护。修改广告文案和链接时，只需编辑 `announcements.json`。
