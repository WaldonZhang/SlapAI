# SlapAI

**忙碌间隙，拍一拍桌面上的小伙伴。**

一个在本机运行的桌面小角色。点击、拖动、切换互动工具，让它陪你等待 AI 工作。

[下载与版本](https://github.com/WaldonZhang/SlapAI/releases) · [开始使用](#开始使用) · [隐私与状态连接](#隐私与状态连接)

## 可以做什么

- **拍拍它**：点击互动、拖动改变位置，右键切换工具。
- **放在桌面**：Windows 首次设置可以创建桌面入口。
- **连接已有工具**：可尝试配置 Codex、Claude Code 和 Hermes 的本地状态 Hook；按宿主提示审核信任。
- **本地互动**：桌宠交互在本机运行，不读取聊天内容。

## 开始使用

### Windows x64

1. 在 Releases 下载 Windows 便携 ZIP 并完整解压。
2. 双击 `SlapAI-Start.exe`，点击 **一键设置并开始**。
3. 查看设置结果；如有信任提示，请在相应宿主中审核。

Windows 程序未签名，系统可能显示提示；需要本机已有 WebView2 Runtime。

### macOS Apple Silicon

现有 Mac `.app` 为 2026-12-24 历史体验版，与 Windows 新版功能不同；当前源码对应的新版 Mac 包尚未构建。签名和公证状态尚未确认。

## 隐私与状态连接

状态适配器仅处理允许的来源和状态枚举，不读取宿主聊天输入。配置写入不等于真实任务联动已确认；宿主可能需要手动信任或重启。WorkBuddy、豆包等未确认公开 Hook 接口的平台不会自动连接。

项目本身的代码许可证尚未指定，第三方组件遵循各自许可。

## English

SlapAI is a local desktop companion for short breaks between AI tasks. Windows includes a desktop entry and optional local host configuration. Host hooks may require manual trust. The Apple Silicon build is an older preview without the latest Windows onboarding changes.
