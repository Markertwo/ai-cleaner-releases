# AI 项目空间清理器 · AI Project Cleaner

一款 Windows 项目目录清理工具。它扫描项目目录，找出可能占用磁盘空间的缓存和构建产物，供你在删除前逐项复核。

**[下载最新版本](https://github.com/Markertwo/ai-cleaner-releases/releases/latest)** · [查看历史版本](https://github.com/Markertwo/ai-cleaner-releases/releases) · [报告问题](https://github.com/Markertwo/ai-cleaner-releases/issues/new?template=bug-report.yml)

## 下载和使用

1. 在发布页的 **Assets** 下载 `AIProjectCleaner.exe`，放到有写入权限的文件夹。程序适用于 Windows 10 / 11，独立窗口需要 Edge 或 Chrome。
2. 核对文件的 SHA-256 后运行程序，选择要检查的项目目录并扫描。
3. 查看识别出的目录，对标为「需确认」的条目逐项复核。确认内容可重新生成或已备份，再决定是否删除。

从 1.1.4 起可在应用内检查并下载更新。使用 1.1.3 或更早的版本时，请从发布页手动下载新版。

## 核对下载文件

在 EXE 所在目录打开 PowerShell 并运行以下命令。

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath '.\AIProjectCleaner.exe'
```

将输出的 `Hash` 与同一版本 `SHA256SUMS.txt` 中的值核对。若不一致，请从发布页重新下载。程序未签名，首次运行时 Windows 可能显示安全提示。核对 SHA-256 用于检查文件完整性，请保留系统防护。

## 反馈

在 [Issues](https://github.com/Markertwo/ai-cleaner-releases/issues) 搜索类似问题，或使用[问题反馈表](https://github.com/Markertwo/ai-cleaner-releases/issues/new?template=bug-report.yml)说明应用版本、操作步骤和出问题的目录类型。上传截图或日志前，请遮挡用户名、真实项目路径和密钥。

## English quick start

AI Project Cleaner scans project folders for caches and build outputs you can review before deleting. Download `AIProjectCleaner.exe` from the [latest release](https://github.com/Markertwo/ai-cleaner-releases/releases/latest) for Windows 10 or 11. The standalone window uses Edge or Chrome. Compare the download's SHA-256 with `SHA256SUMS.txt`, then run it and review the scan results. To report a problem, open an [issue](https://github.com/Markertwo/ai-cleaner-releases/issues).
