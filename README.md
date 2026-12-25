# SlapAI

**一个可以点击、拖动的桌面小伙伴，陪你等待 AI 工作。**

Windows 用户可以选择下面任意一种方式开始。桌宠互动不需要登录、API 密钥或联网；首次下载需要网络。

> 当前是 Windows x64 体验版。程序未签名，需要 Windows 已安装 WebView2 Runtime。macOS 下载是较早的 Apple Silicon 历史版，不含当前 Windows 的一键设置功能。

## 方式一：下载一个包，让 AI 帮你安装

1. [点击下载 Windows 便携包](https://github.com/WaldonZhang/SlapAI/releases/download/v0.1.0/SlapAI-Windows-x64-Portable-0.1.0.zip)。
2. 打开能操作本机文件和桌面的 AI 工具，例如 Codex 桌面版，把下面这段话发给它：

   > 请帮我安装 SlapAI。我已下载 `SlapAI-Windows-x64-Portable-0.1.0.zip`。请找到并完整解压该文件，启动其中的 `SlapAI-Start.exe`，在设置页协助我完成「一键设置并开始」。请保留现有配置和备份；如果宿主要求审核信任，请让我自己确认。完成后告诉我桌面入口的位置和设置结果，不读取我的聊天内容。

3. 按 AI 的提示确认操作。如果 AI 不能操作桌面，就在解压后的文件夹中双击 `SlapAI-Start.exe`，再点击 **一键设置并开始**。

## 方式二：复制一行命令

在 Windows 开始菜单搜索并打开 **PowerShell**，复制下面整行，粘贴后按回车：

```powershell
$ErrorActionPreference='Stop'; $z=Join-Path $env:TEMP ('SlapAI-'+[guid]::NewGuid().ToString()+'.zip'); $d=Join-Path $env:LOCALAPPDATA ('SlapAI-Download-'+[guid]::NewGuid().ToString()); Invoke-WebRequest 'https://github.com/WaldonZhang/SlapAI/releases/download/v0.1.0/SlapAI-Windows-x64-Portable-0.1.0.zip' -OutFile $z; if((Get-FileHash -LiteralPath $z -Algorithm SHA256).Hash -ne 'F0B7DDEF769C344B752B5D4789B6A2513649AF316F866C3A9359EC6A68B40323'){throw '下载文件校验失败，已停止启动'}; Expand-Archive -LiteralPath $z -DestinationPath $d; Remove-Item -LiteralPath $z; Start-Process -FilePath (Join-Path $d 'SlapAI-Start.exe') -WorkingDirectory $d
```

命令会从 GitHub 下载 Windows 包、核对 SHA-256、解压到当前用户目录并打开启动器。**出现设置页面后，仍需点击「一键设置并开始」**；宿主要求信任时也需要本人审核。此命令为新提供的安装入口，尚未进行端到端实测。

## 打开以后

1. 在设置页点击 **一键设置并开始**。它会尝试创建桌面入口，并为本机检测到的 Codex、Claude Code 和 Hermes 配置可用的本地 Hook；原配置会保留并在修改前备份。
2. 查看页面上的结果。如宿主要求审核 Hook，请按宿主提示自行确认。配置成功不代表真实任务状态联动已验证；没有连接时仍可直接互动。
3. 点击角色拍拍它，拖动可以移动位置，右键切换互动工具。以后可通过桌面入口打开，退出请使用托盘菜单。

**没有看到设置页？** 可能是以前设置过。在托盘菜单中选择「一键设置」重新打开；旧版正在运行时，启动器会尝试正常退出旧版再启动。

## 其他下载与问题

- [所有下载、历史 Mac 版和校验文件](https://github.com/WaldonZhang/SlapAI/releases/tag/v0.1.0)。GitHub 自动生成的 Source code 不含完整源码，请使用发布附件 `SlapAI-Source-0.1.0-MIT.zip`。
- [隐私说明](PRIVACY.md) · [贡献指南](CONTRIBUTING.md) · [安全问题](SECURITY.md) · [更新记录](CHANGELOG.md)
- 要移除 SlapAI，请先从托盘退出，再检查并移除 SlapAI 写入的宿主 Hook，保留其他配置；目前没有经过验收的一键彻底卸载流程。
- WorkBuddy、豆包等尚未确认公开 Hook 接口，不会自动连接。浏览器扩展与桌面角色的状态暂不同步。

## 许可

项目自身代码按 [MIT 许可证](LICENSE) 发布；第三方依赖按各自许可证分发，详见 [第三方许可附件](https://github.com/WaldonZhang/SlapAI/releases/download/v0.1.0/SlapAI-Third-Party-Licenses-0.1.0.zip)。Mac 依赖许可范围尚待核对。
