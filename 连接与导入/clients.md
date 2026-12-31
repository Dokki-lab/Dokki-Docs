---
title: "让 Claude、ChatGPT 连接 Dokki"
canonical: "https://dokki.one/pub/docs/clients"
source_url: "https://dokki.one/pub/docs/clients"
updated_at: "2026-12-08T07:26:46.96549+00:00"
generated_by: Dokki
---

# 让 Claude、ChatGPT 连接 Dokki

把 Dokki 添加到 Claude、ChatGPT、Codex 或 Cursor 等外部 Agent。之后就能在这些工具中查找、阅读和编辑 Dokki 文档与表格。 本篇内容 开始之前 选一个 Agent，打开连接窗口 在 Claude Code 或 Claude Desktop 中添加 在 Codex CLI 或 Codex App 中添加 在 Cursor 中添加 在 ChatGPT 中添加

Canonical source: [https://dokki.one/pub/docs/clients](https://dokki.one/pub/docs/clients)

把 Dokki 添加到 Claude、ChatGPT、Codex 或 Cursor 等外部 Agent。之后就能在这些工具中查找、阅读和编辑 Dokki 文档与表格。

**本篇内容**

- 开始之前
- 选一个 Agent，打开连接窗口
- 在 Claude Code 或 Claude Desktop 中添加
- 在 Codex CLI 或 Codex App 中添加
- 在 Cursor 中添加
- 在 ChatGPT 中添加
- 在其他支持 MCP 的平台中添加
- 在授权页选择工作区和权限
- 查看和撤销已连接的 Agent
- 用 API 密钥连接
- 常见问题

## 开始之前

- 外部 Agent 以你的身份使用 Dokki，能做的事不超过你本人的权限，所做的修改也记在你名下。
- 连接时会打开 Dokki 授权页，由你决定它能访问哪些工作区。请先在浏览器中登录 Dokki。
- Dokki 的 MCP 服务器地址是 `https://dokki.one/mcp/v2`。连接页顶部的 **服务地址** 旁有 **复制** 按钮，连接窗口里也会显示这个地址。
- 给外部 Agent 开放 Dokki，不会替它连接你的 Gmail、GitHub 等其他账号。

> **提示：** 想让外部 Agent 以自己的名字加入团队，让同事在聊天里 @ 它、派活给它，请点页面上的 **添加为团队成员**。

## 选一个 Agent，打开连接窗口

1. 在左侧主导航点击 **连接**，打开 **外部 Agents** 标签。
2. 在 **选一个 Agent 开始** 下，点击你在用的工具。目前有 Codex、Claude Code、OpenCode、Cursor、WorkBuddy、Grok Bot、Hermes、Antigravity、豆包工作，以及 **其他 MCP 客户端**。
3. 在弹出的 **连接 Codex** 这样的窗口中，选择连接方式：
   - **让它自己配**（默认）：点击 **复制这段话**，把它发给这个 Agent，Agent 会自己完成配置。再按提示在浏览器里登录 Dokki，选好开放的工作区。配好后开一个新对话即可使用。
   - **手动设置**：按窗口里的步骤自己配置，下面分工具说明。
4. 在 **手动设置** 里，认证方式默认是 **OAuth**（推荐），登录时可以自由选择开放哪些组织和工作区。不方便在浏览器里登录时，改选 **API Key**，见下方「用 API 密钥连接」。

![外部 Agents 标签](https://dokki.one/api/i/178b1619-4b03-4089-8819-60f7da505911/image/resource/178b1619-4b03-4089-8819-60f7da505911/fe167ae4-0678-4baa-a30f-a11b6321a908.png)

_在 **连接** 的 **外部 Agents** 标签中，顶部是 **选一个 Agent 开始** 和带 **复制** 按钮的服务地址，下面是 Agent 卡片，底部有 **添加为团队成员** 的提示条（英文界面为 **External Agents**、**Pick an agent**、**Add as a teammate**）。_

![连接 Claude Code](https://dokki.one/api/i/178b1619-4b03-4089-8819-60f7da505911/image/resource/178b1619-4b03-4089-8819-60f7da505911/0f788fd8-4ada-4233-8a89-9858595aebd3.png)

_点开 Claude Code 卡片后的 **连接 Claude Code** 窗口，停在 **手动设置**：可以切换 **Claude Code** 和 **Claude Desktop**，认证方式选 **OAuth**（推荐）或 **API Key**，下面是要在终端运行的命令（英文界面为 **Connect Claude Code**、**Manual setup**）。窗口默认打开的是 **让它自己配**（**Ask agent to set up**）。_

已经连上的 Agent，卡片上会显示 **已连接**。

## 在 Claude Code 或 Claude Desktop 中添加

点击 **Claude Code** 卡片，窗口里有两个标签。

**Claude Code**（终端）：

1. 选 **手动设置**，选择 **Claude Code**，认证方式保持 **OAuth**。
2. 在终端里运行复制的命令：`claude mcp add --transport http dokki https://dokki.one/mcp/v2`。
3. 打开 Claude Code。浏览器没有自动打开时，在 Claude Code 中输入 `/mcp`。
4. 浏览器打开 Dokki 授权页后，选择工作区，点击 **允许访问**。

**Claude Desktop**：不需要编辑配置文件，也不需要运行终端命令。

1. 切换到 **Claude Desktop** 标签。
2. 在 Claude Desktop 中打开 **Customize** → **Connectors**，点击 **+**，选择 **Add custom connector**。Claude Desktop 的菜单是英文，照原文显示。
3. 名称填写 Dokki，粘贴窗口里的 **MCP 端点** 地址。
4. 点击 **Add**，再点击 **Connect**，在浏览器里完成登录和授权。

## 在 Codex CLI 或 Codex App 中添加

点击 **Codex** 卡片，窗口里有 **Codex CLI** 和 **Codex App** 两个标签。

**Codex CLI**：在终端里运行复制的两行命令：

```
codex mcp add dokki --url https://dokki.one/mcp/v2
codex mcp login dokki
```

在弹出的浏览器里登录，勾选允许 Codex 访问的工作区。配置一次，这台电脑上的 Codex 终端、桌面端和 IDE 插件都能用。

**Codex App**：

1. 在 Codex 中打开 **Settings** → **MCP servers**。
2. 点击 **Add server**，选择 **Streamable HTTP**。
3. 名称填写 Dokki，粘贴窗口里的 URL。
4. 保存后点击 **Restart**，再点击 **Authenticate**，完成 OAuth。

## 在 Cursor 中添加

点击 **Cursor** 卡片，窗口里会给出要添加的配置。

1. 把窗口里的配置添加到 `~/.cursor/mcp.json` 文件。
2. 保存后重启 Cursor。
3. 看到登录提示时，在浏览器中授权。

## 在 ChatGPT 中添加

窗口里没有 ChatGPT 的专门步骤，选择 **其他 MCP 客户端**，使用同一个 MCP 服务器地址即可。

1. 在 ChatGPT 的设置中新建一个名为 Dokki 的自定义连接器。如果 ChatGPT 要求，先开启开发者模式。
2. 地址填写 `https://dokki.one/mcp/v2`。
3. 在 Dokki 授权页选择工作区，点击 **允许访问**。

ChatGPT 中的菜单名称以 ChatGPT 当前界面为准。

> **注意：** 需要使用能添加自定义连接器的 ChatGPT 套餐。Business 和 Enterprise 版可能需要 ChatGPT 的管理员先允许。

## 在其他支持 MCP 的平台中添加

OpenCode、WorkBuddy、Grok Bot、Hermes、Antigravity、豆包工作各有自己的卡片和步骤，点开照着做即可。企业 AI 平台的管理后台和其他支持 MCP 的 AI 工具，都可以用同一个地址添加 Dokki，对应 **其他 MCP 客户端** 卡片。各平台的字段名称不同，按下表对应填写：

| 项目 | 填写 |
| --- | --- |
| 服务器地址 | `https://dokki.one/mcp/v2` |
| 传输方式 | Streamable HTTP |
| 认证方式 | 优先选择 MCP OAuth（有的平台写作 MCP OAuth 2.1） |
| 网络 | 平台要能从公网访问 `https://dokki.one` |

选择 MCP OAuth 时，不需要填写 Client ID 和 Client Secret，平台会自动找到授权地址并完成注册。每位成员第一次使用时，会各自打开 Dokki 授权页，选择工作区后点击 **允许访问**。之后每个人以自己的身份使用 Dokki，权限各自计算。

平台只支持 API Key 时，填写以 `dk_` 开头的 API 密钥，创建方法见下方「用 API 密钥连接」。密钥要放在 `Authorization: Bearer dk_xxxxxxxx` 请求头中。

> **注意：** 管理员在平台中填写一个 API 密钥供全员使用时，所有成员都以密钥创建者的身份操作 Dokki。大家看到的内容和能做的修改都相同，修改也都记在创建者名下。需要每个人按自己的权限使用时，请选择 MCP OAuth。

## 在授权页选择工作区和权限

外部 Agent 第一次连接时，浏览器会打开 Dokki 授权页。还没登录时，页面会先跳转到登录页。

1. 在 **选择工作区** 中勾选要开放的范围：
   - **个人**：个人空间里的工作区。
   - 组织名称：这个组织中 **所有当前和未来的工作区；可以创建新工作区**。
   - 展开个人或组织，只勾选其中几个工作区：只包括勾选的这几个，以后新建的工作区不包括在内。
2. 需要收紧权限时，展开 **权限详情**。默认启用所有权限，关闭不想允许的项目：
   - **读取**：查看所选工作区及其内容。
   - **写入**：在你已有权限的位置创建和编辑内容。
   - **操作**：分享、发送消息、发布及使用已连接的操作。
3. 点击 **允许访问**。页面会回到 Agent，完成连接。如果它没有接着完成连接，请回到 Agent 重新连接。

不想连接时，点击 **拒绝**，不会授予任何访问权限。你关闭的权限，在这个连接中都会被拒绝。

**权限详情** 中还有可选的 **角色**，可选 **只读**（只看、只搜索，不改任何东西）、**执行助理**、**管理助理**。选择角色后，由角色决定这个连接能做什么，下方的读取、写入、操作开关不再使用。组织管理员可能为外部 Agent 设置了最高权限，这时授权页会写明上限，连接不会超过它。

> **注意：** 勾选组织后，Agent 也能访问这个组织以后新建的工作区，还可以创建新工作区。只想开放少数几个工作区时，请展开组织逐个勾选。

## 查看和撤销已连接的 Agent

打开 **连接** → **外部 Agents**，在 **已连接与密钥** 下有三个标签：**已连接**、**API 密钥**、**活动记录**。

**已连接** 里是正以你的身份使用 Dokki 的外部 Agent。每一行显示名称、可访问的范围（例如「个人 · 1 个组织」）和状态：**有效**、**近期未使用** 或 **已撤销**。

1. 找到要停用的 Agent，点击 **撤销**。
2. 在确认框中再次点击 **撤销**。

撤销后，这个 Agent 立即失去访问权限。之后需要时，可以重新连接。

**活动记录** 列出外部 Agent 最近在你的工作区里读过或改过什么。这里是历史记录，不代表这个 Agent 现在仍然连着或仍被授权。

![已连接的 Agent](https://dokki.one/api/i/178b1619-4b03-4089-8819-60f7da505911/image/resource/178b1619-4b03-4089-8819-60f7da505911/cb7c6f0e-5bd0-4073-b2ef-9e3e7b7905ea.png)

_在 **已连接与密钥**（英文界面为 **Connections & keys**）的 **已连接** 标签中，每个外部 Agent 一行，状态为 **有效**，右边是 **撤销**（**Revoke**）。_

## 用 API 密钥连接

在服务器、脚本等无法打开浏览器的地方，可以用 API 密钥代替 OAuth。

**在连接窗口中生成**：在手动设置里把认证方式改为 **API Key**，点击 **生成密钥**。密钥会直接填入下方的命令。请在关闭窗口前复制命令，这个密钥不会再次显示。这里生成的密钥可使用整个组织；要限定工作区，生成后到 API 密钥列表里点 **编辑范围**。

**在 API 密钥列表中创建**：

1. 打开 **连接** → **外部 Agents**，切换到 **API 密钥** 标签。
2. 点击 **创建密钥**，填写 **名称**，例如 Claude Desktop。
3. 确认 **所属空间**，这是密钥所属的个人账户或组织。
4. 在 **可使用的工作区** 中选择范围：
   - **指定工作区**（默认）：只能进你勾选的工作区，已勾好你当前所在的工作区。可以多选，按上下层展开，也可以搜索。之后新建的工作区不会自动加入。
   - **整个组织**：你在这个组织进得去的所有工作区，包含之后新建的。

![创建 API 密钥时选择可使用的工作区](https://dokki.one/api/i/178b1619-4b03-4089-8819-60f7da505911/image/resource/178b1619-4b03-4089-8819-60f7da505911/a7bddb80-a107-4917-b915-5e4ab392200d.png)

_在 **创建 API 密钥** 窗口中，**可使用的工作区** 默认选 **指定工作区**，已勾好当前所在的工作区；在左边勾选或搜索，右边列出已选的工作区（英文界面为 **Create API key**、**Workspaces it can use**、**Chosen workspaces**、**Whole organization**）。_

5. 在 **权限** 中选择一个角色，点击创建：
   - **不限角色**：你能做的它都能做，包括管理成员、密钥和账单。
   - **只读**：只看、只搜索，不改任何东西。
   - **执行助理**：日常读写都能做，删除、分享、管 Agent 等操作不能做。
   - **管理助理**：还能分享发布、管 Agent 和工作区设置，但不能删除。
6. 复制密钥并妥善保存。此密钥只会显示一次。

> **提示：** 除非确实需要全部权限，否则请选择一个角色。只用来查资料时，选 **只读** 即可。

密钥只能在创建时所在的个人账户或组织中使用。每个组织的密钥各自独立。选了 **指定工作区** 的密钥只能进勾选的工作区，之后新建的工作区不会自动加入。要改范围，在列表的 **可使用的工作区** 一栏点 **编辑范围**：密钥不用换，保存后下一次调用就按新范围。在列表中点击 **撤销** 并确认后，密钥立即停止工作，此操作无法撤销。

![API 密钥列表的可使用的工作区一栏](https://dokki.one/api/i/178b1619-4b03-4089-8819-60f7da505911/image/resource/178b1619-4b03-4089-8819-60f7da505911/c3cf07fe-6a4e-4cdc-b51f-4c1981ee511b.png)

_列表的 **可使用的工作区** 一栏显示 **N 个工作区** 或 **整个组织**。勾选的工作区有的已不能用（你已不在这个工作区、已归档、已删除或已移到其他组织）时，会多一个 **N 个无法使用** 的提示；点开 **N 个工作区** 能看到每个工作区的状态（英文界面为 **Workspaces it can use**、**3 workspaces**、**1 unavailable**、**Edit scope**）。_

![编辑可使用的工作区](https://dokki.one/api/i/178b1619-4b03-4089-8819-60f7da505911/image/resource/178b1619-4b03-4089-8819-60f7da505911/ea6079b6-e1fb-4415-bf70-bd723ffc7f94.png)

_点 **编辑范围** 打开 **编辑可使用的工作区**，已不能用的工作区会标出原因，可以取消勾选或改勾其他工作区（英文界面为 **Edit usable workspaces**、**Archived**）。_

从 **指定工作区** 改成 **整个组织** 时，保存前会再确认一次。

![改成整个组织前的确认](https://dokki.one/api/i/178b1619-4b03-4089-8819-60f7da505911/image/resource/178b1619-4b03-4089-8819-60f7da505911/c7824522-77aa-4194-8fbb-858cd92639cf.png)

_确认窗口提醒：改成整个组织后，这把密钥能进你在这个组织的所有工作区，包含之后新建的（英文界面为 **Change to whole organization?**）。_

> **注意：** 选了 **指定工作区** 的密钥，目前只能查找、阅读、新建和编辑这些工作区里的内容。分享、发布、发消息、管理 Agent 和成员等操作会被拒绝；需要这些操作时，请选 **整个组织**。

> **注意：** 拿到 API 密钥的人可以用你的身份访问 Dokki。不要把密钥贴进文档、聊天或代码仓库。

> **提示：** Dokki 也提供命令行工具。先安装 Node.js 20 或更高版本。运行 `npm install -g @dokki-lab/cli` 安装，再运行 `dokki auth login`，按浏览器提示完成授权。

## 常见问题

### 左侧主导航里没有「连接」怎么办？

通常是组织关闭了这项功能，或者你在当前组织中是访客。请联系组织管理员确认。

### 外部 Agent 能做我做不到的事吗？

不能。外部 Agent 以你的身份操作，只能访问你在授权页勾选的范围，并且不超过你本人的权限。你在 Dokki 中失去某份文档的权限后，它也会随之失去。

### 授权时选错了工作区，怎么改？

先在 **已连接** 中撤销这个 Agent，再回到 Agent 里重新连接 Dokki。授权页会再次打开，这时重新勾选工作区即可。

### 状态显示「近期未使用」还需要处理吗？

这表示这个 Agent 的授权最近没有被使用。不再使用的 Agent，建议直接点击 **撤销**。

适用版本：v1.114.0 · 最后核对：2026-12-08

---

Published from Dokki.
