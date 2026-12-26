---
title: "让 AI 同时操作 Dokki 和飞书"
canonical: "https://dokki.one/pub/docs/%E8%AE%A9-ai-%E5%90%8C%E6%97%B6%E6%93%8D%E4%BD%9C-dokki-%E5%92%8C%E9%A3%9E%E4%B9%A6"
source_url: "https://dokki.one/pub/docs/%E8%AE%A9-ai-%E5%90%8C%E6%97%B6%E6%93%8D%E4%BD%9C-dokki-%E5%92%8C%E9%A3%9E%E4%B9%A6"
updated_at: "2026-12-08T07:28:10.123945+00:00"
generated_by: Dokki
---

# 让 AI 同时操作 Dokki 和飞书

在 Claude Code 或 Codex 中同时连接 Dokki 和飞书。连接后，可以让 AI 读 Dokki 的文档，再到飞书建日程、发消息。飞书的内容不用先导入 Dokki。 下面以「DEMO Dokki Corp.」「产品研发」工作区「产品规划」文件夹中的「云帆协同 2.6 产品需求文档」为例。 开始之前 电脑上装好 Claude Code 或 Codex，以及 Node.js 16 或更

Canonical source: [https://dokki.one/pub/docs/%E8%AE%A9-ai-%E5%90%8C%E6%97%B6%E6%93%8D%E4%BD%9C-dokki-%E5%92%8C%E9%A3%9E%E4%B9%A6](https://dokki.one/pub/docs/%E8%AE%A9-ai-%E5%90%8C%E6%97%B6%E6%93%8D%E4%BD%9C-dokki-%E5%92%8C%E9%A3%9E%E4%B9%A6)

在 Claude Code 或 Codex 中同时连接 Dokki 和飞书。连接后，可以让 AI 读 Dokki 的文档，再到飞书建日程、发消息。飞书的内容不用先导入 Dokki。

下面以「DEMO Dokki Corp.」「产品研发」工作区「产品规划」文件夹中的「云帆协同 2.6 产品需求文档」为例。

## 开始之前

- 电脑上装好 Claude Code 或 Codex，以及 Node.js 16 或更高版本。
- 你的飞书账号能创建企业自建应用。不能创建时，向飞书管理员要一个现有应用的 App ID 和 App Secret。
- 飞书 CLI 是飞书官方的命令行工具，在你自己的电脑上运行。它以你授权的飞书身份操作飞书，Dokki 只负责 Dokki 这一侧。

> **提示：** 本文的飞书 CLI 部分按 `@larksuite/cli` 1.0.98 的安装程序写成，飞书那边的提示可能随版本变化，以终端里的提示为准。

## 第 1 步：把 Dokki 加到 AI 工具

**Claude Code**：在 Dokki 左侧主导航点击 **连接**，在 **外部 Agents** 的 **选一个 Agent 开始** 下点击 **Claude Code** 卡片，选择 **手动设置**，认证方式保持 **OAuth**。在终端中运行窗口里复制的命令，再打开 Claude Code：

```
claude mcp add --transport http dokki https://dokki.one/mcp/v2
```

浏览器没有自动打开授权页时，在 Claude Code 中运行 `/mcp`。在授权页勾选要开放的工作区，保留需要的权限，点击 **允许访问**。

**Codex**：点击 **Codex** 卡片，在窗口里选择 **Codex CLI**，在终端中运行复制的两行命令：

```
codex mcp add dokki --url https://dokki.one/mcp/v2
codex mcp login dokki
```

在弹出的浏览器里登录 Dokki，勾选允许 Codex 访问的工作区。

![外部 Agents 选择页面](https://dokki.one/api/i/b0375827-5b74-4749-a26d-4c290636464e/image/resource/b0375827-5b74-4749-a26d-4c290636464e/d92de2a8-6612-440e-9925-791481104fb7.jpg)

_在 __**连接**__（英文界面为 __**Connect**__）→ __**外部 Agents**__（__**External Agents**__）的 __**选一个 Agent 开始**__（__**Pick an agent**__）下选择 __**Claude Code**__ 或 __**Codex**__（已连接时会显示 __**Connected**__ 标记）。_

## 第 2 步：安装飞书 CLI

在终端中运行：

```
npx @larksuite/cli@latest install
```

安装程序先问你用中文还是英文，再依次完成四件事：安装 `lark-cli` 命令，给 AI 工具装上飞书技能，设置飞书应用，询问是否让 AI 以你的身份访问飞书。

## 第 3 步：设置飞书应用并授权

1. 设置应用时，新建一个应用，或沿用安装程序找到的已有应用。
1. 安装程序询问是否允许 AI 访问你个人的消息、文档、日历等数据，并以你的名义执行操作。要让 AI 读写你的日历、消息和文档，就选择同意。选择不同意时，之后可以运行 `lark-cli auth login` 再授权。
1. 运行 `lark-cli auth status`，确认已经登录，以及登录的是哪个身份。

要用管理员给的应用，运行 `lark-cli config init --app-id <App ID> --app-secret-stdin`，再按提示输入 App Secret。国际版 Lark 在命令后加 `--brand lark`，不加时默认是飞书。

> **注意：** App Secret 只在终端提示时输入。不要贴进对话、文档或代码仓库。

## 第 4 步：重启 AI 工具

重启 Claude Code 或 Codex，让它加载飞书技能。

## 第 5 步：让 AI 读 Dokki、写飞书

在 AI 工具中输入：

「在 Dokki 里读「云帆协同 2.6 产品需求文档」，在我的飞书日历上建一个明天下午 3 点的需求评审会。创建前先用 --dry-run 给我看。」

AI 会先从 Dokki 读取文档，再列出要创建的日程。确认无误后同意执行，然后到飞书日历查看这场会议。

> **提示：** 在飞书 CLI 里，调用接口的命令都能加 `--dry-run`，只预览请求、不执行。会改动飞书内容的命令，AI 每次要运行时，先看清楚再同意。

## 让 Dokki 的 Agent 通过你的 Mac 使用飞书

上面是你在 Claude Code 或 Codex 里直接使用。想让 Dokki 里你自己建的 Agent 也能用飞书，可以让它把活交给这台 Mac 上的 Claude Code，由 Claude Code 用飞书 CLI 完成。

1. 在同一台 Mac 上完成第 2～4 步，飞书里用的就是这台 Mac 上登录飞书 CLI 的那个身份。
1. 在这台 Mac 上装好 Dokki Desktop，登录同一个 Dokki 账号，把这台 Mac 接入。
1. 在 Dokki 的 **连接** → **电脑** 页，确认这台电脑显示 **在线** 且电脑开关已打开（显示 **Agent 可以使用**），再在 **AI 应用** 中打开 **Claude Code** 一行的开关。
1. 打开你要授权的 Agent，在 **工具** 选项卡的 **本机能力** 中，打开 **允许 {Agent 名称} 使用这台电脑**。

之后在这个 Agent 的对话里交代飞书相关的事，它会交给这台 Mac 上的 Claude Code 去做。

![电脑页启用 Claude Code 开关](https://dokki.one/api/i/b0375827-5b74-4749-a26d-4c290636464e/image/resource/b0375827-5b74-4749-a26d-4c290636464e/1958b952-6d20-4ae8-8be2-b6fb86ccc416.jpg)

_在 __**连接**__（__**Connect**__）→ __**电脑**__（英文界面为 __**Computers**__）页确认电脑显示 __**在线**__（__**Online · Agents can use it**__），并在 __**AI 应用**__（__**AI apps**__）中打开 __**Claude Code**__ 一行的开关。_

> **注意：** 只有你自己建的 Agent 能用你的电脑。飞书 CLI 的命令要联网，Claude Code 的提示里，删除、项目外、联网等操作一律要在这台 Mac 上确认，网页上不能放行。Mac 要开机联网，Dokki Desktop 要在运行。

配对 Mac、添加项目文件夹等完整步骤，见《让 Agent 使用你的 Mac》。

## 常见问题

### 终端提示找不到 lark-cli？

全局安装没有成功，或终端还没读到新命令。运行 `npm install -g @larksuite/cli`，再打开一个新的终端窗口。

### AI 不认识飞书命令？

飞书技能没有装上，或 AI 工具没有重启。运行 `npx skills add larksuite/cli -y -g`，再重启 AI 工具。

### 提示没有登录，或缺少权限？

先运行 `lark-cli auth status` 查看状态，再运行 `lark-cli auth login` 重新授权。缺少权限时，请飞书管理员在应用的权限管理中开通。

### 不能创建企业自建应用？

飞书管理员限制了创建应用。请管理员提供现有应用的 App ID 和 App Secret，再按第 3 步末尾的命令设置。

### 安装程序只完成了前两件事就结束了？

安装程序在非交互的终端里只会装命令和技能，并提示后面两步。在普通终端里运行 `lark-cli config init --new` 设置应用，再运行 `lark-cli auth login` 授权。

### 不装飞书 CLI，能在 Dokki 里看到飞书内容吗？

可以。把飞书文档导入 Dokki，或把飞书应用接入 Dokki，在飞书里直接让 Agent 干活。

适用版本：v1.114.0 · 最后核对：2026-12-08

---

Published from Dokki.
