# 庭好 · 团队大脑（Android 手机版）

安卓 WebView 安装包，打开后加载线上工作台：<https://workbuddy.link/p/COvpPnrs1wZn04Yn23QmNl>

- 下载安装包：见本仓库 [Releases](../../releases) 中的 `Tinghao-TeamBrain-1.1.0-android.apk`
- 适用系统：Android 6.0 及以上
- 特性：
  - 桌面图标 + 启动页，打开即用
  - 支持文件上传、图片选择、CSV / 文件下载到「下载/庭好团队大脑」
  - 断网时显示离线提示页并可一键重试
  - 每 15 秒与云端自动同步（工作台自身能力）
- iPhone / iPad：无需安装包，用 Safari 打开线上链接 → 分享 → 「添加到主屏幕」即可。
- Windows / macOS 桌面版：另见桌面版仓库。

## 构建

推送到 `main` 分支后由 GitHub Actions 自动构建并更新 Release（`.github/workflows/build-android.yml`）。

签名密钥保存在仓库 Secrets：`ANDROID_KEYSTORE_BASE64`、`ANDROID_KEYSTORE_PASSWORD`、`ANDROID_KEY_ALIAS`、`ANDROID_KEY_PASSWORD`，不随源码提交。
