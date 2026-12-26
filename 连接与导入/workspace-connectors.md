---
title: "让内部服务用密钥连接 Dokki"
canonical: "https://dokki.one/pub/docs/workspace-connectors"
source_url: "https://dokki.one/pub/docs/workspace-connectors"
updated_at: "2026-12-08T07:26:49.466116+00:00"
generated_by: Dokki
---

# 让内部服务用密钥连接 Dokki

把公司的服务器、脚本或内部系统接到 Dokki，通过 MCP 读写文档和表格。在工作区创建一个访问凭证，放进请求头即可，不需要有人在浏览器中登录。 本篇内容 开始之前 选择用哪种密钥 第 1 步：准备集成专用账号 第 2 步：创建工作区访问凭证 第 3 步：在服务中配置地址和请求头 第 4 步：发一个请求，确认连通 更换和撤销凭证 常见问题 开始之前 本篇适用于服务之间的连接。在 Claude、C

Canonical source: [https://dokki.one/pub/docs/workspace-connectors](https://dokki.one/pub/docs/workspace-connectors)

把公司的服务器、脚本或内部系统接到 Dokki，通过 MCP 读写文档和表格。在工作区创建一个访问凭证，放进请求头即可，不需要有人在浏览器中登录。

**本篇内容**

- 开始之前
- 选择用哪种密钥
- 第 1 步：准备集成专用账号
- 第 2 步：创建工作区访问凭证
- 第 3 步：在服务中配置地址和请求头
- 第 4 步：发一个请求，确认连通
- 更换和撤销凭证
- 常见问题

## 开始之前

- 本篇适用于服务之间的连接。在 Claude、ChatGPT 等外部 Agent 中使用 Dokki，请改用 OAuth 登录。
- 只有工作区的 **管理员** 可以创建工作区访问凭证。
- 服务要能访问 `https://dokki.one`，并能在请求中添加请求头。

> **注意：** 开启强制 SSO 的组织不能用密钥做服务集成。创建对话框里，这样的组织下的工作区会显示 **访问凭证已关闭：此组织要求使用 SSO。** 需要服务集成时，组织请保持非强制 SSO。

## 选择用哪种密钥

Dokki 有两种可以写进服务配置的密钥。服务只读写一个工作区时，用工作区访问凭证。

|  | 工作区访问凭证 | API 密钥 |
| --- | --- | --- |
| 开头 | `dkc_` | `dk_` |
| 在哪里创建 | **连接** → **外部 Agents** → **API 密钥** 标签 → **工作区访问凭证** | **连接** → **外部 Agents** → **API 密钥** 标签 |
| 谁能创建 | 工作区的 **管理员** | 每位成员都能为自己创建 |
| 能访问哪里 | 只有创建时选的那个工作区；还可以只开放其中勾选的文件夹和文档 | 整个组织，或创建时勾选的几个工作区（之后可编辑） |
| 以谁的身份操作 | 创建者 | 创建者 |
| 能做什么 | 查找、阅读、创建、编辑和分享内容，发消息。不能管理 Agent，也不能使用个人连接的应用 | 和创建者相同。可以在 **权限** 中选择角色收紧 |
| 谁能查看和撤销 | 这个工作区的所有 **管理员** | 只有创建者本人 |

服务要跨多个工作区时，改用 API 密钥，并在 **权限** 中选择一个角色；只开放某几个工作区时，在 **可使用的工作区** 中选 **指定工作区**。两种密钥在服务中的配置方式相同，下面以工作区访问凭证为例。

> **注意：** 选了 **指定工作区** 的密钥，目前只能查找、阅读、新建和编辑这些工作区里的内容。分享、发布、发消息、管理 Agent 和成员等操作会被拒绝；需要这些操作时，请选 **整个组织**。

## 第 1 步：准备集成专用账号

工作区访问凭证以创建者的身份操作。服务做的修改会记在创建者名下；创建者的权限变了，服务能做的事也跟着变。建议为集成单独准备一个账号，不要用同事的个人账号。

1. 用公司的公共邮箱注册一个 Dokki 账号，例如 dokki-sync@example.com。
1. 邀请这个账号加入组织，再把它加入服务要用的工作区。
1. 把它在这个工作区的角色设为 **管理员**。
1. 用这个账号登录 Dokki，继续下一步。

> **提示：** 也可以由现有的管理员直接创建凭证。这时凭证以这位管理员的身份操作，对方离开工作区或权限变化时，服务也会受影响。

## 第 2 步：创建工作区访问凭证

1. 在左侧主导航点击 **连接**，打开 **外部 Agents**，切换到 **API 密钥** 标签。
1. 向下滚动到 **工作区访问凭证**。这一块只有工作区管理员才看得到。
1. 点击 **新建访问凭证**。
1. 在 **工作区** 中选择服务要用的工作区。
1. **服务** 保持 **Documents**，在 **名称** 中填写用途，例如「CRM 同步服务」。
1. 选择 **范围**：**整个工作区**，或 **只开放勾选的文件夹和文档**。选后者时，至少勾选一个文件夹或文档；勾选的项目连同下面的所有内容一起开放，包括子页面、文件和之后新增的。
1. 点击 **创建**。

![新建访问凭证对话框](https://dokki.one/api/i/813cdafd-8369-491d-a6c8-8f13e8b900b7/image/resource/813cdafd-8369-491d-a6c8-8f13e8b900b7/39c960a6-14ec-4d3e-8eaa-4e72f9d8a404.png)

_点击 __**新建访问凭证**__（英文界面为 __**New access key**__）后，选择 __**工作区**__、__**服务**__（__**Server**__）、填写 __**名称**__，并选择 __**范围**__（__**Scope**__）。_

创建后会打开 **保存访问凭证** 对话框。凭证只显示这一次，关闭后无法再查看。默认的 **凭证** 标签里分开给出了三样东西：

- **令牌**：以 `dkc_` 开头，就是凭证本身。
- **MCP 地址**：不含凭证的服务地址。
- **请求头**：`Authorization: Bearer` 加上令牌，和 `Accept` 请求头。

1. 分别点击右侧的复制图标，复制 **令牌**。
1. 把令牌存进公司的密钥管理工具。
1. 点击 **完成**。

![保存访问凭证对话框](https://dokki.one/api/i/813cdafd-8369-491d-a6c8-8f13e8b900b7/image/resource/813cdafd-8369-491d-a6c8-8f13e8b900b7/25ffae06-f483-47b7-97d0-a1450b902554.png)

_在 __**保存访问凭证**__（英文界面为 __**Save your access key**__）的 __**凭证**__ 标签里，__**令牌**__、__**MCP 地址**__ 和 __**请求头**__ 旁边都有复制图标。凭证只显示一次，复制后存进密钥管理工具。_

> **注意：** 对话框里的 **含凭证的地址** 标签，是把凭证放在网址里的写法，看到地址的人都能使用凭证，容易被记进代理和服务器的日志。只在客户端无法设置请求头时才用，服务集成请按下一步，把凭证放进请求头。

对话框里的 **Claude**、**Cursor**、**Codex CLI**、**Codex App（插件）** 标签，是给这些工具用的配置，服务集成用不到。

## 第 3 步：在服务中配置地址和请求头

| 项目 | 填写 |
| --- | --- |
| 地址 | `https://dokki.one/mcp/v2` |
| 传输方式 | Streamable HTTP，用 POST 发送 JSON-RPC 请求 |
| 请求头 | `Authorization: Bearer dkc_xxxxxxxx` |
| 请求头 | `Content-Type: application/json` |
| 请求头 | `Accept: application/json, text/event-stream` |

- `Bearer` 要一字不差（B 大写，其余小写），后面空一格，再接凭证。
- 不支持 `X-API-Key` 请求头。
- 每个请求都要带上 `Authorization`。
- 地址后面不用加 `workspace_id` 等参数，凭证本身已经绑定了工作区。

使用 MCP 官方 SDK 时，选择 Streamable HTTP 传输，把 `Authorization` 加进请求头。以 TypeScript 为例：

```ts
import { Client } from "@modelcontextprotocol/sdk/client/index.js"
import { StreamableHTTPClientTransport } from "@modelcontextprotocol/sdk/client/streamableHttp.js"

const transport = new StreamableHTTPClientTransport(new URL("https://dokki.one/mcp/v2"), {
  requestInit: { headers: { Authorization: `Bearer ${process.env.DOKKI_ACCESS_KEY}` } },
})
const client = new Client({ name: "crm-sync", version: "1.0.0" })
await client.connect(transport)
const { tools } = await client.listTools()
```

凭证请从环境变量或密钥管理工具读取，不要写在代码里。

## 第 4 步：发一个请求，确认连通

先把凭证放进环境变量 `DOKKI_ACCESS_KEY`，再在服务所在的机器上运行：

```bash
curl -sS https://dokki.one/mcp/v2 \
  -H "Authorization: Bearer $DOKKI_ACCESS_KEY" \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list"}'
```

返回的 JSON 中，`result.tools` 列出了 `find`、`read`、`create`、`edit` 等工具，就表示连通了。回到 **工作区访问凭证** 列表，这个凭证的 **上次使用** 也会更新。

之后用 `tools/call` 调用工具，每个工具的用法写在 `tools/list` 返回的说明中。例如列出工作区第一层的内容：

```bash
curl -sS https://dokki.one/mcp/v2 \
  -H "Authorization: Bearer $DOKKI_ACCESS_KEY" \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -d '{"jsonrpc":"2.0","id":2,"method":"tools/call","params":{"name":"find","arguments":{"action":"resources","args":{"depth":1}}}}'
```

## 更换和撤销凭证

- 凭证在列表里显示为 **活跃**、**已过期** 或 **已撤销**。在界面中创建的凭证没有到期时间，撤销之前一直有效。
- 更换凭证：先新建一个凭证并更新服务配置，确认服务正常后，再撤销旧凭证。凭证丢失时也这样处理。
- 撤销：在列表中找到凭证，点击 **撤销**，在确认框中再次点击 **撤销**。凭证立即停止工作，此操作无法撤销。
- 已撤销的凭证默认不显示，点击 **显示已撤销的访问凭证** 可以查看。
- 创建者离开工作区或权限变化后，凭证不会自动撤销，服务能做的事取决于创建者剩下的权限。请撤销它，再由其他管理员重新创建。
- 不同的服务、机器、测试和正式环境，各建一个凭证。这样一个凭证泄露时，只需撤销它，其他服务不受影响。

> **注意：** 拿到凭证的人可以用创建者的身份读写这个工作区。不要把凭证贴进文档、聊天或代码仓库。

## 常见问题

### 可以把凭证放在 X-API-Key 请求头里吗？

不可以。Dokki 只读取 `Authorization: Bearer <凭证>`（客户端无法设置请求头时，也可以用网址里的 `api_key` 参数）。只用 `X-API-Key` 时，请求会被当成没有凭证，返回 401。网关或代理只能转发固定请求头时，请把它配置成 `Authorization`。

### Bearer 的大小写有关系吗？

有关系。格式必须是 `Bearer`（B 大写，其余小写）加一个空格，再接凭证。写成 `bearer`、漏写 `Bearer` 或多一个空格，都会被当成没有凭证，返回 401。

### 返回 401 怎么办？

401 表示 Dokki 没有接受这个凭证。看响应中 `error.message` 的内容，对照下表处理：

| `error.message` | 原因和处理 |
| --- | --- |
| `Unauthorized` | 没有读到凭证。检查请求头名称是 `Authorization`，格式是 `Bearer dkc_…` |
| `Invalid or expired workspace access key` | 凭证有误，或已被撤销、已过期。在 **工作区访问凭证** 列表中查看状态，必要时新建一个 |
| `This connector is not authorized for the Documents MCP server` | 凭证的 **服务** 不是 **Documents**。新建一个 **Documents** 凭证 |
| `URL workspace_id does not match the connector token` | 地址中带了其他工作区的参数。把地址改回 `https://dokki.one/mcp/v2` |

### 返回 406 怎么办？

请求头缺少 `Accept: application/json, text/event-stream`。两种类型都要写上，只写 `application/json` 也会返回 406。

### 返回 200，但结果中有 `"isError": true`？

认证已经通过，是工具执行时出了问题，结果中的文字会说明原因。常见的情况是访问了其他工作区的内容（提示 `WORKSPACE_SCOPE` 或找不到），或者创建者在这个工作区没有足够的权限。

### 选了 Publish 或 Memory 的凭证，用哪个地址？

**Publish** 用于发布站点，地址是 `https://dokki.one/api/publish-mcp`。**Memory** 用于长期记忆，地址是 `https://dokki.one/api/mem-mcp`。凭证只能连接创建时选的服务，连错地址会返回 401。读写文档和表格请选 **Documents**。

适用版本：v1.114.0 · 最后核对：2026-12-08

---

Published from Dokki.
