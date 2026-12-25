# SideAI for Mac

**One shortcut to open a Mac sidebar. Switch between GPT, Gemini, DeepSeek and Kimi while you write.** [Try the browser demo](https://sideai-for-mac.resourcefulhutch8.chatgpt.site/?lang=en) · [English guide](#english)

按 **Control + Option + 空格**，从 Mac 屏幕左侧呼出 SideAI。点顶部的 AI 名字切换连接，按 **Esc** 收起侧栏。每个连接分别保留会话和草稿。

[试试切换 AI](https://sideai-for-mac.resourcefulhutch8.chatgpt.site) · [下载 Mac 开发版 ZIP](https://github.com/Ikarospoipoi/SideAI/releases/download/v0.11.0-preview.1/SideAI-0.11.0-workbench-20261119-macOS-arm64.zip) · [GitHub Release](https://github.com/Ikarospoipoi/SideAI/releases/tag/v0.11.0-preview.1) · [20 秒搜索演示](https://sideai-for-mac.resourcefulhutch8.chatgpt.site/#watch) · [示例会话](https://sideai-for-mac.resourcefulhutch8.chatgpt.site/everyday/conversations.json) · [iPhone 遥控端](#iphone)

**免费开发预览 · Apple Silicon · macOS 14+ · 中文界面**。此版本未经 Apple 公证，macOS 可能阻止打开。[安装与校验](releases/README.md)

![Mac 左侧呼出 SideAI，在 GPT、Gemini、DeepSeek 和 Kimi 之间切换。图示为四个示例连接。](demo/switch-zh.png)

### 同一句邮件，换个 AI 再问

1. 点击「添加 AI」，用自己的账号或 API 密钥分别接入服务。[连接指南](docs/SideAI_v0.8_连接指南.md)
2. 把 “Do you have an updated timeline?” 贴给 GPT，问「能委婉一点吗？」点顶部的 AI 名字切到 Gemini，再贴原句，请它换个口语些的说法。
3. 切回 GPT，之前没发的草稿还在。每次只向当前选择的服务发送消息，额度和费用取决于服务商。跨会话记忆默认开启，可能随消息附上相关摘录。[检查记忆设置](docs/CROSS_CONVERSATION_MEMORY.md)

### 用三段示例找回一条回复

SideAI 0.11.0（构建 12）沿用 2026 年 11 月 19 日的 Mac 开发快照，只有本地临时签名。请保留系统安全设置。可以先看下方原生界面截图。

<details>
<summary>看看搜 timeline 的结果</summary>

![在工作台搜 timeline，找到邮件里的那句英文](demo/result.png)

这是原生工作台组件，预填了搜索词。三条记录均为虚构示例。

</details>

1. 下载 [Mac ZIP](https://github.com/Ikarospoipoi/SideAI/releases/download/v0.11.0-preview.1/SideAI-0.11.0-workbench-20261119-macOS-arm64.zip) 和 [conversations.json](https://sideai-for-mac.resourcefulhutch8.chatgpt.site/everyday/conversations.json)。解压并将 SideAI.app 拖入「应用程序」。
2. 启动 SideAI，按 **Control + Option + 空格**。也可以点击菜单栏图标。点齿轮 → **会话** → **导入 ChatGPT conversations.json**，选择示例文件。
3. 回到侧栏，点 **打开工作台** → **全文搜索**。取消勾选「仅当前项目」，输入 `timeline`。点「跟进上周的邮件（示例）」，就能看到 “Do you have an updated timeline?”
4. 想试另两条？搜「行李」或「封面」。工作台的全文搜索会查本地标题与正文，普通会话列表的搜索框只查标题。

导入和搜索示例无需模型账号。导入后，三条只读记录会保存在本机。搜索只查已有文本，不能自动取到其他应用的全部历史。若导入自己的档案，请使用符合格式的 JSON 会话数组，单个文件不超过 100 MB，最多 20,000 条会话。导入选中分支的文本，不含原附件文件。

### 搜索以后，还能做什么？

- **继续讨论**。导入的 ChatGPT 记录只读。配置 API 后，点「通过默认 API 连接继续此会话」创建副本。发送新消息时，相关上下文将提交给该服务商，模型服务可能收费。
- **按项目工作**。在工作台里保存项目目录、常用提示词和历史参考范围。再次打开项目时先生成草稿，由你决定何时发送。
- **收起侧栏**。正在运行的 Agent 任务会继续。需要操作确认时，回到侧栏检查请求。退出应用前请先处理运行中的任务。

**数据边界**　搜索本身在本机进行。跨会话记忆默认开启，之后发送消息时可能随附相关历史摘录和笔记。请在导入私人记录前检查「设置 → 跨会话记忆」。[记忆机制](docs/CROSS_CONVERSATION_MEMORY.md) · [连接指南](docs/SideAI_v0.8_连接指南.md)

### 你试到了哪一步？

在 [GitHub Issues](https://github.com/Ikarospoipoi/SideAI/issues/new/choose) 说一下最后完成的一步和最费劲的地方就够了。反馈公开可见，请不要上传聊天、API Key、公司日志或配置文件。

<a id="iphone"></a>
### iPhone 遥控端

[下载 iPhone Xcode 工程](https://github.com/Ikarospoipoi/SideAI/releases/download/v0.11.0-preview.1/SideAI-iPhone-0.11.0-Xcode.zip) · [安装与配对](docs/IOS_REMOTE.md)

iOS 17 及以上。在 iPhone 上查看任务、发指令或处理审批，Mac 需要保持唤醒并运行 SideAI。请用 Mac 解压并打开 `ios/SideAI.xcodeproj`，选自己的 Team 后安装到手机。免费 Personal Team 描述文件七天后过期，需要重新构建安装。请保护好配对码。当前提供源码，尚未开放 App Store 或 TestFlight 安装。

<a id="english"></a>
## English

**Press Control + Option + Space** to open SideAI on the left of your Mac screen. Click the AI name at the top to switch providers. Press **Esc** to return to your email.

![SideAI for Mac with four sample connections and an email draft](demo/switch-en.png)

Choose **添加 AI** (Add AI) to connect your own accounts or API keys. Paste a sentence into GPT and ask for a softer tone. Switch to Gemini and paste the same sentence to ask for a shorter version. Each connection keeps its own drafts and conversations. A message goes to the selected provider only. Provider limits and fees may apply. Cross-chat memory is on by default and can add relevant excerpts to your message.

[Try switching providers in your browser](https://sideai-for-mac.resourcefulhutch8.chatgpt.site/?lang=en#switch-demo). The web demo uses sample drafts and makes no model calls.

**The app interface is in Chinese.** The free development preview runs on Apple Silicon with macOS 14 or later. It is ad hoc signed and has not been notarized by Apple. macOS may block it. Keep system protections enabled.

### Search your saved chats

1. [Interactive search demo](https://sideai-for-mac.resourcefulhutch8.chatgpt.site/?lang=en#demo) · Get the [Mac ZIP](https://github.com/Ikarospoipoi/SideAI/releases/download/v0.11.0-preview.1/SideAI-0.11.0-workbench-20261119-macOS-arm64.zip) and fictional [conversations.json](https://sideai-for-mac.resourcefulhutch8.chatgpt.site/everyday/conversations.json). Unzip the app, move it to Applications and launch it.
2. Press **Control + Option + Space**. Open the gear → **会话** → **导入 ChatGPT conversations.json** and choose the sample. The three read-only chats are stored on your Mac.
3. Open **工作台 → 全文搜索**, leave **仅当前项目** unchecked and type `timeline`. Open the match to read the follow-up email. The sample import and search require no model account.

Search works on local text. To continue an imported chat, set up an API connection and make a copy. Sending a message shares context with your provider and may incur charges. Cross-chat memory is on by default and may include excerpts from other chats. Check **设置 → 跨会话记忆** before importing private material.

[Report a problem](https://github.com/Ikarospoipoi/SideAI/issues/new/choose). Please omit personal data, credentials, logs and chat exports.

The [iPhone companion](https://github.com/Ikarospoipoi/SideAI/releases/download/v0.11.0-preview.1/SideAI-iPhone-0.11.0-Xcode.zip) requires iOS 17+, a Mac running SideAI, and local signing in Xcode. This is a source project. [Setup](docs/IOS_REMOTE.md)

### 技术资料与其他平台

[工作台](docs/PRODUCTIVITY.md) · [Mac 构建、连接、权限与已知限制](MAC-GUIDE.md) · [Windows 源码](windows/README.md) · [iPhone 遥控安装指南](docs/IOS_REMOTE.md)

[版本说明](releases/0.11.0-preview.1.md) · [文件校验值](releases/SHA256SUMS.txt) · [离线试搜页](https://github.com/Ikarospoipoi/SideAI/raw/refs/heads/main/demo/index.html)（下载 HTML 后在浏览器打开）
