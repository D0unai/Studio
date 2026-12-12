# D0unai Studio

在 Windows 上整理照片、编辑相册和保存草稿。日常更新在工作室里完成。

**[下载 Windows x64 桌面版 R2](https://github.com/D0unai/Studio/releases/download/v2.2.1/D0unai-Studio-Windows-2.2.0-r2.zip)**　·　[最新版本与校验值](https://github.com/D0unai/Studio/releases/latest)

## 第一次打开

1. 完整解压下载的 ZIP，保留同目录的 `D0unai Studio.exe.config`、`app` 文件夹和 DLL。打开 `D0unai Studio.exe`。
2. 打开左下角「软件更新」，选择「检查更新 → 下载并更新」。确认后，程序会自动校验、备份本机资料并重新打开。
3. 进入「更新记录」可以查看版本、时间和来源。使用 2.2.0 桌面程序时，断网也可以点「安装随附更新」升级到 2.2.1。

## 从旧版升级

- **已有 2.1 桌面版**　保存草稿并退出，将完整的新版 ZIP 解压到原程序目录，替换同名文件，继续使用原快捷方式和 Windows 账户。只安装更新包无法为旧窗口添加 GitHub 下载功能。
- **已有 2.2 桌面版**　直接在程序里检查更新。首次发布的 Windows 包若无法连接 GitHub，请先退出并完整解压 R2，覆盖原程序目录。也可以把从 [Releases](https://github.com/D0unai/Studio/releases) 下载的 `.d0update` 文件拖入工作室。
- **需要切回上一版**　在「软件更新」中选择「回退」。回退保留当前资料。「本机资料 → 恢复」会用备份替换当前资料，请先导出重要内容。

更新不会自动上传照片或草稿。请妥善保管原片，导出的资料包未加密。

## 运行环境

Windows x64、.NET Framework 4.8 和 Microsoft Edge WebView2。桌面程序未使用 Windows 发行者证书签名。请核对发行页中的 SHA-256。

此仓库用于发布桌面程序、客户端更新包和说明。GitHub 自动生成的 Source code 压缩包只包含仓库说明，运行程序请下载文件名带 Windows 的 ZIP。
