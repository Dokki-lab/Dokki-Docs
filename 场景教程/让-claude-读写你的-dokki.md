---
title: "让 Claude 读写你的 Dokki"
canonical: "https://dokki.one/pub/docs/%E8%AE%A9-claude-%E8%AF%BB%E5%86%99%E4%BD%A0%E7%9A%84-dokki"
source_url: "https://dokki.one/pub/docs/%E8%AE%A9-claude-%E8%AF%BB%E5%86%99%E4%BD%A0%E7%9A%84-dokki"
updated_at: "2026-12-08T07:28:05.328113+00:00"
generated_by: Dokki
---

# 让 Claude 读写你的 Dokki

把 Dokki 添加到 Claude Desktop 或 Claude Code。连接后，让 Claude 读取文档，再把摘要存回 Dokki。 下面以「DEMO Dokki Corp.」的「产品研发」工作区「产品规划」文件夹中的「云帆协同 2.6 产品需求文档」为例。 开始之前 先在浏览器中登录 Dokki。连接时会打开 Dokki 授权页。 Claude 以你的身份使用 Dokki，能做的事不

Canonical source: [https://dokki.one/pub/docs/%E8%AE%A9-claude-%E8%AF%BB%E5%86%99%E4%BD%A0%E7%9A%84-dokki](https://dokki.one/pub/docs/%E8%AE%A9-claude-%E8%AF%BB%E5%86%99%E4%BD%A0%E7%9A%84-dokki)

把 Dokki 添加到 Claude Desktop 或 Claude Code。连接后，让 Claude 读取文档，再把摘要存回 Dokki。

下面以「DEMO Dokki Corp.」的「产品研发」工作区「产品规划」文件夹中的「云帆协同 2.6 产品需求文档」为例。

## 开始之前

- 先在浏览器中登录 Dokki。连接时会打开 Dokki 授权页。
- Claude 以你的身份使用 Dokki，能做的事不超过你本人的权限。
- 要把摘要存回 Dokki，你还需要在目标工作区新建内容的权限，并在授权页保留 **写入**。只能编辑某份文档时，不一定能新建摘要。

## 第 1 步：打开 Claude Code 的连接窗口

1. 在 Dokki 左侧主导航点击 **连接**，默认打开的是 **外部 Agents** 标签。
1. 在 **选一个 Agent 开始** 下，点击 **Claude Code** 卡片。Claude Desktop 也从这张卡片进入。
1. 在弹出的 **连接 Claude Code** 窗口中选择 **手动设置**。窗口里有 **Claude Code**（终端）和 **Claude Desktop** 两个标签，选你用的那个。

![连接页外部 Agents 卡片网格](https://dokki.one/api/i/3a74199e-51a1-4b8e-8b3a-91206d048987/image/resource/3a74199e-51a1-4b8e-8b3a-91206d048987/8c659941-448c-44a1-b0ae-95febf3c4bc4.jpg)

_在 __**连接**__（英文界面为 __**Connect**__）→ __**外部 Agents**__（__**External Agents**__）页的 __**选一个 Agent 开始**__（__**Pick an agent**__）下点击 __**Claude Code**__，右上角可 __**复制**__（__**Copy**__）服务地址，底部有 __**添加为团队成员**__（__**Add as a teammate**__）。_

![连接 Claude Code 手动设置窗口](https://dokki.one/api/i/3a74199e-51a1-4b8e-8b3a-91206d048987/image/resource/3a74199e-51a1-4b8e-8b3a-91206d048987/bc1fdbd4-afc7-48f3-a601-3ff0c4b3dab2.png)

_在 __**连接 Claude Code**__（英文界面为 __**Connect Claude Code**__）窗口中，可切换 __**让它自己配**__（__**Ask agent to set up**__）或 __**手动设置**__（__**Manual setup**__），再选择 __**Claude Code**__ 或 __**Claude Desktop**__ 并复制命令。_

> **提示：** 默认的 **让它自己配** 也能用：点击 **复制这段话**，把它发给 Claude Code，让它自己完成配置。下面按 **手动设置** 说明。

## 第 2 步：在 Claude 中添加 Dokki

**Claude Code**：认证方式保持 **OAuth**（推荐），在终端中运行窗口里复制的命令：

```
claude mcp add --transport http dokki https://dokki.one/mcp/v2
```

然后打开 Claude Code。浏览器没有自动打开授权页时，在 Claude Code 中运行 `/mcp`。

**Claude Desktop**：不需要编辑配置文件，也不需要运行终端命令。

1. 切换到 **Claude Desktop** 标签，复制 **MCP 端点** 地址。
1. 在 Claude Desktop 中打开 **Customize** → **Connectors**，点击 **+**，选择 **Add custom connector**。
1. 名称填写 Dokki，粘贴地址，点击 **Add**，再点击 **Connect**。

Claude 的菜单是英文，以 Claude 当前界面为准。

## 第 3 步：在授权页选择工作区

浏览器打开 Dokki 授权页后：

1. 在 **选择工作区** 中勾选你的组织，例如「DEMO Dokki Corp.」。只想开放其中几个工作区时，展开组织逐个勾选，例如只勾「产品研发」。
1. 需要收紧权限时，展开 **权限详情**。默认启用所有权限，关闭不想允许的项目：**读取** 查看内容，**写入** 在你已有权限的位置创建和编辑内容，**操作** 分享、发送消息和发布。要让 Claude 写回摘要，请保留 **写入**。
1. 点击 **允许访问**。页面会回到 Claude 完成连接。如果它没有接着完成连接，请回到 Claude 重新连接。

不想连接时点击 **拒绝**，不会授予任何访问权限。你关闭的权限，在这个连接中都会被拒绝。

> **注意：** 勾选整个组织后，Claude 也能访问这个组织以后新建的工作区。只想开放少数几个工作区时，请展开组织逐个勾选。

## 第 4 步：让 Claude 读一份文档

在 Claude 中新开一个对话，输入：

「在 Dokki 里找到「云帆协同 2.6 产品需求文档」，读完后告诉我这一版的三个重点功能。」

Claude 会在 Dokki 中搜索并读取这份文档，再回答你。Claude 可能会先请你允许使用 Dokki 的工具，按 Claude 的提示确认即可。

## 第 5 步：让 Claude 把摘要写回 Dokki

接着输入：

「把这份需求文档整理成一页摘要。在 Dokki「产品研发」工作区的「产品规划」文件夹中新建文档，标题为「2.6 需求摘要」。」

完成后，回到 Dokki 打开「产品规划」文件夹，就能看到「2.6 需求摘要」。

## 查看和撤销连接

在 **连接** → **外部 Agents** 页向下滚动到 **已连接与密钥** 区域，里面有 **已连接**、**API 密钥**、**活动记录** 三个标签。**已连接** 中每个 Agent 一行，状态是 **有效**、**近期未使用** 或 **已撤销**，点击 **撤销** 就收回这次授权。**活动记录** 列出 Agent 最近在 Dokki 里做了什么，它只是历史，不代表连接仍然有效。

![已连接与密钥中的已连接标签](https://dokki.one/api/i/3a74199e-51a1-4b8e-8b3a-91206d048987/image/resource/3a74199e-51a1-4b8e-8b3a-91206d048987/b69a92dd-bb48-4a12-af04-4d68101e1855.png)

_在 __**外部 Agents**__ 页底部的 __**已连接与密钥**__（英文界面为 __**Connections & keys**__）区域中，于 __**已连接**__（__**Connected**__）标签查看状态或点击 __**撤销**__（__**Revoke**__）收回授权。_

## 常见问题

### 授权后 Claude 没有连上怎么办？

回到 Claude 重新连接一次。Claude Code 里运行 `/mcp`，Claude Desktop 里在 **Connectors** 中点击 **Connect**。仍然失败时，确认浏览器里已登录 Dokki。

### Claude 能看到我没有权限的内容吗？

不能。Claude 以你的身份使用 Dokki，你打不开的内容它也打不开。授权页上关闭的权限，在这个连接中都会被拒绝。

### 想让 Claude 以自己的名字加入团队怎么办？

在 **外部 Agents** 页点击 **添加为团队成员**，同事就能在聊天里 @ 它、派活给它。

适用版本：v1.114.0 · 最后核对：2026-12-08

---

Published from Dokki.
