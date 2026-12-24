# Voice Remote Releases · Voice Remote 官方发布页

**English** | **中文**

Voice Remote turns your phone into a voice remote for your Windows PC. This repository hosts the official Windows installers only.

Voice Remote 把手机变成电脑的语音遥控器。本仓库只托管官方 Windows 安装包。

## Download · 下载

- **Latest stable for Windows (x64) · 最新 Windows 稳定版**:
  https://github.com/zeronannan/voiceremote-releases/releases/latest/download/VoiceRemote-Setup.exe
- All releases and checksums · 所有版本与校验信息:
  https://github.com/zeronannan/voiceremote-releases/releases
- Official website · 官方网站:
  https://www.getvoiceremote.com/

## Release notes · 更新说明

Every stable release includes release notes in **both Chinese and English**, covering what changed, file size, and SHA-256.

每个正式版本的发布说明同时提供 **中文与 English**，包含更新内容、文件大小与 SHA-256 校验值。

## Release procedure · 发版流程（maintainers 维护者）

1. Publish a release with tag `vX.Y.Z`; drafts and prereleases are ignored by `releases/latest`. 创建并发布 `vX.Y.Z` 标签的正式 Release，草稿与预发布不会被 `releases/latest` 选中。
2. Attach `VoiceRemote-Setup-X.Y.Z.exe` and the fixed-name copy `VoiceRemote-Setup.exe`; the website always links to the fixed name under `releases/latest`. 同时上传带版本号的安装包和固定文件名的 `VoiceRemote-Setup.exe`，官网下载按钮始终指向 `releases/latest` 下的固定文件名。
3. Write bilingual release notes (Chinese and English) with file size and SHA-256. 发布说明必须中英双语，并写明文件大小与 SHA-256。
4. Only the latest stable release is kept public; remove superseded releases and tags after verifying the new one. 只保留最新正式版；确认新版 latest 与下载正常后清理被取代的旧 Release 与标签。
