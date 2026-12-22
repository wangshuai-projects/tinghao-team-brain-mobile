# 庭好 · 团队大脑（Android 手机版）

安卓安装包，打开后加载线上工作台：<https://workbuddy.link/p/COvpPnrs1wZn04Yn23QmNl>

## 下载安装

- 安装包：[Tinghao-TeamBrain-1.1.0-android.apk](https://github.com/wangshuai-projects/tinghao-team-brain-mobile/releases/download/v1.1.0-android/Tinghao-TeamBrain-1.1.0-android.apk)（约 0.23 MB）
- 发布页：<https://github.com/wangshuai-projects/tinghao-team-brain-mobile/releases/latest>
- 适用系统：Android 6.0 及以上（minSdk 23）
- 首次打开用 WorkBuddy 账号登录；首次使用需绑定花名册姓名，并由管理员确认角色。

## 功能

- 桌面图标（自适应图标）+ 启动页，打开即用
- 工作台全部能力与线上版同步（在线实时模式，每 15 秒自动同步）
- 支持文件上传 / 选择图片（系统文件选择器）
- 支持 CSV / 文档等 blob 下载保存到「下载/庭好团队大脑」
- 断网时显示离线提示页，可一键重试
- 返回键：优先回退网页；连续按两次退出

## 其他渠道

- iPhone / iPad：用 Safari 打开线上链接 → 分享 → 「添加到主屏幕」
- Windows / macOS：使用桌面版安装包
- 所有渠道共用同一份云端数据

## 构建与签名

使用 Gradle 8.9 + Android SDK 35（compileSdk 35 / targetSdk 34）构建 `assembleRelease`。
签名密钥保存在仓库 Secrets（`ANDROID_KEYSTORE_BASE64`、`ANDROID_KEYSTORE_PASSWORD`、`ANDROID_KEY_ALIAS`、`ANDROID_KEY_PASSWORD`），不随源码提交。
`.github/workflows/build-android.yml` 可在具备 `workflow` 权限的令牌下推送到 GitHub Actions 自动构建发布。
