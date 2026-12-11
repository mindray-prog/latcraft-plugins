<img src="plugins/latcraft/assets/icon.svg" width="64" height="64" alt="LatCraft TL">

# LatCraft

**在你常用的 AI 助手中，创建和使用自己的智能体与工作流。**

从一句话需求到试跑、发布，再到完整的图文成果。LatCraft 插件把工坊项目、知识资料和执行工具带到你的助手中，支持 OAuth 登录或 Agent Token。

Create and run your LatCraft agents and workflows from your AI assistant.

[使用手册](https://docs-test.tokenlat.com/agent-access/connect.html) · [English guide](https://docs-test.tokenlat.com/en/agent-access/connect.html) · [开始第一个任务](https://docs-test.tokenlat.com/agent-access/use.html)

> **测试候选 1.1.0-beta.2** · 默认连接测试工坊；不连接生产环境。

## 安装

展开你使用的客户端，查看安装指令。通用插件需要 **Node.js 22+**，安装无需 npm 账户。DSH 使用下方原生插件。

先通过 npm 下载完整插件：

```sh
npm install --prefix ./latcraft-npm --no-save --package-lock=false @tokenlat/latcraft-client@1.1.0-beta.2
cd latcraft-npm/node_modules/@tokenlat/latcraft-client
```

请保留这个目录，再按下方客户端步骤安装并连接。

<details>
<summary><strong>DeepSeek Harness · DSH</strong></summary>

在 **插件 → 添加插件** 中填写 [DSH 安装页](https://docs-test.tokenlat.com/agent-access/dsh/install.html) 提供的带版本 npm 包名，安装并启用 LatCraft。桌面端无需额外安装 Node.js；工作空间、项目引用和运行回执随原生插件提供。

测试包：`@tokenlat/dsh-latcraft@1.1.0-beta.2`。Web 端在运行 DSH 的设备执行：

```sh
dsh plugin --profile web add @tokenlat/dsh-latcraft@1.1.0-beta.2
```


- **DSH 0.2.3**：默认浏览器 OAuth。切换 Token：**包含的组件 → 配置 LatCraft → Agent Token → 保存**，再打开侧栏完成连接。
- **DSH 0.2.2-rc.5**：使用 Agent Token；无需升级宿主才能接入。

[连接步骤](https://docs-test.tokenlat.com/agent-access/dsh/connect.html)

</details>

<details>
<summary><strong>WorkBuddy</strong></summary>

打开 **专家·技能·连接器 → 技能 → 套件 → 添加市场**，选择 npm 包目录，安装 **latcraft**。

在 npm 包目录的终端连接：

```sh
node plugins/latcraft/bin/latcraft.mjs connect --client workbuddy
```

选择浏览器登录或 Agent Token。更新插件后，请完整退出并重新打开 WorkBuddy。

[完整教程](https://docs-test.tokenlat.com/agent-access/workbuddy.html)

</details>

<details>
<summary><strong>Codex</strong></summary>

在 npm 包目录运行：

```sh
codex plugin marketplace add .
codex plugin add latcraft@latcraft
node plugins/latcraft-codex/bin/latcraft.mjs connect --client codex
```

选择浏览器登录或 Agent Token，再重新加载插件或开始新对话。卸载使用 Codex 自带的插件管理；Windows 上先关闭使用插件的对话。

[完整教程](https://docs-test.tokenlat.com/agent-access/codex.html)

</details>

<details>
<summary><strong>Cursor</strong></summary>

将 npm 包内的 `plugins/latcraft-cursor` 文件夹复制为 `~/.cursor/plugins/local/latcraft`（Windows：`%USERPROFILE%\.cursor\plugins\local\latcraft`），重启客户端或执行 **Developer: Reload Window**，在 **Customize** 确认 LatCraft 的 Skill 和 MCP 已加载。已有同名市场插件时，先用宿主插件管理移除旧副本，避免重复加载。

```sh
node plugins/latcraft-cursor/bin/latcraft.mjs connect --client cursor
```

选择浏览器登录或 Agent Token。

[完整教程](https://docs-test.tokenlat.com/agent-access/cursor.html)

</details>

<details>
<summary><strong>Claude Code</strong></summary>

在 Claude Code 中添加市场并安装；将路径替换为 npm 包的绝对路径：

```text
/plugin marketplace add <npm-package-path>
/plugin install latcraft@latcraft
```

然后在 npm 包目录的终端连接，选择浏览器登录或 Agent Token：

```sh
node plugins/latcraft-claude-code/bin/latcraft.mjs connect --client claude-code
```

[完整教程](https://docs-test.tokenlat.com/agent-access/claude-code.html)

</details>

<details>
<summary><strong>Antigravity</strong></summary>

**App / 独立 IDE**：将 `plugins/latcraft-antigravity` 复制为项目的 `.agents/plugins/latcraft`，或全局目录 `~/.gemini/config/plugins/latcraft`。

**CLI**：在 npm 包目录运行：

```sh
agy plugin install ./plugins/latcraft-antigravity
```

两种产品形态均在 npm 包目录运行连接命令，选择浏览器登录或 Agent Token：

```sh
node plugins/latcraft-antigravity/bin/latcraft.mjs connect --client antigravity
```

[完整教程](https://docs-test.tokenlat.com/agent-access/antigravity.html)

</details>

## 选择登录方式

- **浏览器登录（OAuth）**：在 TokenLat 页面登录并授权。不需要创建 Token 或填写 Client ID；授权有效时由客户端自动续期。
- **Agent Token**：在工坊 **账户设置 → Agent Token** 创建，再粘贴到插件表单或终端隐藏输入框。不要发送到 AI 聊天。

通用客户端的连接命令可添加 `--auth oauth` 或 `--auth token`。业务和文件上传共用一次连接，同一枚 Agent Token 也可用于多个客户端。模型 API Key 仍用于模型调用和计费，插件安装无需另建 PAT。

## 开始使用

> 用 LatCraft 创建一个客服智能体。先确认职责和知识来源，保存配置后试跑；发布前给我确认。

也可以使用已有项目：

> 用我的绘本项目，为 6 岁孩子制作一个关于小羊独自上学的故事，返回完整正文、原图和项目链接。

首次上传本机文件时，按[客户端教程](https://docs-test.tokenlat.com/agent-access/connect.html)授权文件所在文件夹。任务中断后查询原执行号，不重新提交已受理的运行。

## npm 与这个仓库

npm 是插件的下载入口，包含客户端清单、Skill、连接程序和 TL 图标。下载后按上方客户端步骤完成原生安装。这个公开仓库保留安装说明和分发文件，使用插件无需克隆仓库。

日常测试使用 tgz，公开 npm 安装验收使用 **beta 版本**；正式版本仅在生产发布获批后提供。

## 测试范围

DSH、WorkBuddy、Codex 已有真实业务验收记录；各版本与未结项见[客户端教程](https://docs-test.tokenlat.com/agent-access/connect.html)。Cursor、Claude Code、Antigravity 的完整实机验收延期，提供安装方式不等于宣称全部实机通过。

Environment: **test** · Shared client: **1.1.0-beta.2**. DSH native package version is shown on its download page.

[Apache-2.0](LICENSE)
