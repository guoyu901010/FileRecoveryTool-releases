# FileRecoveryTool

Windows 桌面只读数据恢复工具（**深色工程取证控制台**）的公开发布仓库。本仓库仅存放安装包、便携包与 SHA-256 校验文件，源码位于独立私有仓库。

- **下载最新版本**：[Latest Release](https://github.com/guoyu901010/FileRecoveryTool-releases/releases/latest)
- **项目主页**：[guoyu901010.github.io](https://guoyu901010.github.io/#product-file-recovery)
- **系统要求**：Windows 10 / 11（64 位 win-x64），已内置 .NET 8 运行时，无需额外安装 SDK/运行库。

## 核心能力（v1.1.0）
- **只读磁盘访问**：仅以只读方式扫描物理盘、卷或镜像，绝不向源盘写入数据。
- **双模式扫描**：
  - 快速扫描：支持 NTFS、FAT32、xFAT 元数据重建（含 $ATTRIBUTE_LIST 合并、稀疏段处理与按盘真实 SSD · TRIM 探测）。
  - 深度扫描：内置 **39 条规则 / 32 种格式**（含 JPEG / PNG（IHDR 防误报）/ PDF / ZIP / DOCX / XLSX / PPTX / ODT / ODS / ODP / EPUB / **DOC / XLS / PPT（OLE2）** / SQLite / FLAC / OGG（CRC-32）/ MKV / PSD / MP4 / MOV / HEIC / HEIF / AVIF / WebP / WAV / AVI / 7Z / RAR / MP3），支持双缓冲 I/O 预取与断点续扫。
- **结果筛选与导出**：关键词实时搜索（琥珀色命中高亮）、类型/来源/可恢复性/大小/删除时间筛选、UTF-8 BOM CSV 导出（防公式注入）与 JSON 快照免重扫加载。
- **预览与校验恢复**：支持图片缩放预览、文本预览与任意偏移 HEX 跳转；恢复支持**保留原目录结构**、字节级进度/速率/ETA 与取消恢复、增量 SHA-256 写后校验及一键**定位文件**。

## 安装与校验
- **安装版**：下载 FileRecoveryTool-<版本>-win-x64.msi 双击按向导安装（per-user 安装，支持覆盖升级与设置保留）。
- **便携版**：下载 FileRecoveryTool-<版本>-win-x64-portable.zip 解压即可运行 FileRecovery.App.exe。
- **SHA-256 校验**（PowerShell）：
  ``powershell
  Get-FileHash .\FileRecoveryTool-1.1.0-win-x64.msi -Algorithm SHA256
  Get-Content .\SHA256SUMS.txt
  ``

> **安全提示**：
> 1. 请勿将恢复结果保存回待恢复的源分区；启用 **TRIM** 的 SSD 删除文件后数据块可能已被主控清空而无法恢复。
> 2. 当前安装包尚未接入 CA Authenticode 代码签名，Windows SmartScreen 可能弹出提示，请务必核对 SHA-256 校验值后再运行。