<img src="plugins/latcraft/assets/icon.svg" width="64" height="64" alt="LatCraft TL">

# LatCraft

**在你常用的 AI 助手中，创建和使用自己的智能体与工作流。**

从一句话需求到试跑、发布，再到完整的图文成果。LatCraft 插件把工坊项目、知识资料和执行工具带到你的助手中，支持 OAuth 登录或 Agent Token。

Create and run your LatCraft agents and workflows from your AI assistant.

[使用手册](https://docs-test.tokenlat.com/agent-access/connect.html) · [English guide](https://docs-test.tokenlat.com/en/agent-access/connect.html) · [开始第一个任务](https://docs-test.tokenlat.com/agent-access/use.html)

> **测试候选 1.1.0-beta.3** · 默认连接测试工坊；不连接生产环境。

## 安装

需要 **Node.js 22+**，安装无需 npm 账户。一条命令选择客户端，安装后继续登录：

```sh
npx @tokenlat/latcraft-client@beta install
```

浏览器登录会打开授权页；选择 Agent Token 时，在终端隐藏输入框粘贴一次。已有连接会保留，不用手动复制目录或进入 node_modules。

<details>
<summary><strong>DeepSeek Harness · DSH</strong></summary>

在 **插件 → 添加插件** 填写 `@tokenlat/dsh-latcraft@beta`，安装并启用。DSH 保留工作空间、项目引用及后台观察，无需通用客户端。

- **0.2.3**：浏览器登录；或在 **包含的组件 → 配置 LatCraft** 选择 Agent Token 并保存，再到连接设置填写。
- **0.2.2-rc.5**：使用 Agent Token。

[完整教程](https://docs-test.tokenlat.com/agent-access/dsh.html)

</details>

<details>
<summary><strong>WorkBuddy</strong></summary>

```sh
npx @tokenlat/latcraft-client@beta install --client workbuddy
```

按终端提示，在 WorkBuddy 套件中添加显示的市场目录并安装 latcraft，再回到终端继续连接。已有市场仅在来源与显示目录一致时刷新；旧来源需在宿主中移除后添加新目录。更新后完整退出并重新打开 WorkBuddy。

[完整教程](https://docs-test.tokenlat.com/agent-access/workbuddy.html)

</details>

<details>
<summary><strong>Codex</strong></summary>

```sh
npx @tokenlat/latcraft-client@beta install --client codex
```

自动调用官方 Codex CLI 注册市场并安装，请确保终端能运行 codex。完成后重新加载插件或开始新对话。禁用和卸载使用宿主插件管理。

[完整教程](https://docs-test.tokenlat.com/agent-access/codex.html)

</details>

<details>
<summary><strong>Cursor</strong></summary>

```sh
npx @tokenlat/latcraft-client@beta install --client cursor
```

自动安装到官方本地插件目录。完成后重启或执行 Developer: Reload Window；已有同名市场副本时先用宿主移除，避免重复加载。

[完整教程](https://docs-test.tokenlat.com/agent-access/cursor.html)

</details>

<details>
<summary><strong>Claude Code</strong></summary>

```sh
npx @tokenlat/latcraft-client@beta install --client claude-code
```

自动调用官方 Claude CLI 安装，请确保终端能运行 claude。完成后重新加载插件或开始新会话。

[完整教程](https://docs-test.tokenlat.com/agent-access/claude-code.html)

</details>

<details>
<summary><strong>Antigravity</strong></summary>

```sh
npx @tokenlat/latcraft-client@beta install --client antigravity
```

选择 App / IDE 或 CLI。App / IDE 使用官方全局目录，CLI 调用 agy plugin install；CLI 需能运行 agy。

[完整教程](https://docs-test.tokenlat.com/agent-access/antigravity.html)

</details>

## 单独登录或更换连接

安装时已连接，无需重复执行。需要时，下面任选一种：

```sh
npx @tokenlat/latcraft-client@beta login
```

```sh
npx @tokenlat/latcraft-client@beta login --token
```

命令沿用上次安装选择的客户端；切换时加 `--client codex` 等参数。OAuth 不要求创建 Token 或填写 Client ID。Agent Token 在工坊 **账户设置 → Agent Token** 创建或复制，只在提示后粘贴，不放进命令或聊天。DSH 使用原生插件连接入口。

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

Environment: **test** · Shared client: **1.1.0-beta.3**. DSH native package version is shown on its download page.

[Apache-2.0](LICENSE)
