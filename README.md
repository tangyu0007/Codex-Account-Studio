# Codex Account Studio 下载

Windows 便携版请从 [Releases](https://github.com/tangyu0007/Codex-Account-Studio/releases/latest) 下载 `Codex-Account-Studio-portable.zip`，完整解压后运行 `codex-account-studio.exe`。

应用侧栏会显示当前版本与最新版本。有新版时点击“更新”，应用会下载、校验、替换并重启。旧版文件保留在便携目录的 `.cas-backup-*` 文件夹中，更新失败时会尝试回滚。

此仓库只用于分发安装包、版本清单和公告，不存放开发项目源码。便携包内的第三方许可文件仍适用。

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
