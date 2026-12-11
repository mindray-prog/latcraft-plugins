# LatCraft 测试版 / Test build

在 AI 助手中创建、编辑和运行工坊项目。套件包含业务指导、连接程序和文件上传能力。
Create, edit and run LatCraft projects from your AI assistant. The plugin includes guidance, a shared client and local file upload.

![TL](plugins/latcraft/assets/icon.svg)

## 选择你的助手 / Choose your Agent

下载此仓库到本机，或用 Git 克隆。以下命令在仓库根目录运行；全部插件共用业务客户端和 Skill，安装清单按宿主分别提供。
Download or clone this repository. Run connection commands from its root; all plugins share the same business client and Skill.

| Agent | 安装 / Install | 一次连接 / Connect once |
| --- | --- | --- |
| WorkBuddy | 技能 → 套件 → 添加市场，选择仓库根目录，再安装 latcraft | node plugins/latcraft/bin/latcraft.mjs connect --client workbuddy |
| Codex | codex plugin marketplace add "<repository-path>"，然后在插件页安装 latcraft | node plugins/latcraft-codex/bin/latcraft.mjs connect --client codex |
| Cursor / Grok Build | Customize → Manage → Plugins → Add → From Local Repository；选择有效 Git 仓库根目录，安装 latcraft | node plugins/latcraft-cursor/bin/latcraft.mjs connect --client cursor |
| Claude Code | /plugin marketplace add <repository-path>，然后 /plugin install latcraft@latcraft | node plugins/latcraft-claude-code/bin/latcraft.mjs connect --client claude-code |
| Antigravity | 候选位于 plugins/latcraft-antigravity；App / IDE 安装入口待实机验收，不提供未验证的一键命令 | node plugins/latcraft-antigravity/bin/latcraft.mjs connect --client antigravity |
| DSH | 使用工坊文档提供的 DSH 原生插件包；原生工作空间随包安装 | 在 LatCraft 工作空间的连接设置选择登录或 Token；0.2.2 使用 Token，0.2.3 支持两种方式 |

连接命令会让你选择 OAuth 浏览器登录或 Agent Token。两种方式均保留完整业务能力；上传共用同一次连接。不要在聊天中发送凭据。
Choose OAuth browser sign-in or Agent Token in the connection prompt. Both retain the full business tools and share the connection with file upload. Keep credentials out of chat.

更新插件后完整退出并重开 WorkBuddy；其他客户端按其原生插件入口重新加载。卸载使用宿主自带的插件管理功能。
After a WorkBuddy plugin update, fully quit and reopen the app. Reload other clients through their native plugin manager; use the host's built-in uninstall action.

### 本候选的验收边界 / Acceptance status

WorkBuddy、Codex、DSH 0.2.3 已完成真实客服或绘本的创建/编辑、试跑、发布、正式运行与结果读取；DSH 0.2.2 已验证 Token、原生工作空间与原回执/图片交付。DSH 一次正式请求出现过未知传输错误，查原操作后恢复，原因待定位。Cursor 已创建并试跑，剩余业务因宿主模型/额度暂缓；Claude Code、Antigravity 实机验收延期。这不是六类客户端全部通过的声明。
WorkBuddy, Codex and DSH 0.2.3 have real business-flow evidence. DSH 0.2.2 has Token, native workspace and receipt/image delivery evidence. One DSH formal request encountered an unresolved transport error before recovery. Cursor's remaining flow is deferred for host model/quota availability; Claude Code and Antigravity device acceptance is deferred.

## WorkBuddy

需要 Node.js 22 或更新版本。Require Node.js 22 or later.

1. 在「专家·技能·连接器 → 技能 → 套件 → 添加市场」选择本目录，再安装 latcraft。
   Add this folder as a marketplace in Skills → Suites, then install latcraft.
2. 在本目录打开终端运行以下命令，选择浏览器登录或 Agent Token。浏览器登录无需复制 Token；Token 只在隐藏提示中输入。
   Run the command below in this folder and choose browser sign-in or Agent Token. Browser sign-in requires no copied Token; Token entry is masked.

```sh
node plugins/latcraft/bin/latcraft.mjs connect --client workbuddy
```

也可显式加 --auth oauth 打开浏览器，或 --auth token 使用 Token。授权分别按环境和客户端保存，取消时保留原连接。
You can add --auth oauth or --auth token. Each environment and Agent keeps its own connection; cancellation preserves the previous one.

3. 新建对话：用 LatCraft 创建一个客服智能体，先给我确认它的职责和知识来源。
   Start a new chat: Use LatCraft to create a support agent; first confirm its responsibilities and knowledge sources with me.

## 首次上传 / First upload

需要上传时，在自己的终端授权文件所在的文件夹。确认前会显示完整目录；连接时不要求配置目录。
When uploading for the first time, allow the folder in your own terminal. Review the full path before confirming.

```sh
node plugins/latcraft/bin/latcraft.mjs files allow "<folder>"
```

撤销目录权限使用 files revoke。不要在聊天中发送 Token。
Use files revoke to remove folder access. Never paste a Token into chat.

Environment: test. Version: 1.1.0-test.7.
本制品默认仅连接测试工坊。完整业务验收尚在进行，不能据此宣称正式可用。
This build defaults to the staging service; full business acceptance is still pending.
