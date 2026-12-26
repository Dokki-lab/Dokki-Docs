---
title: "为工作区配置 Jira"
canonical: "https://dokki.one/pub/docs/%E4%B8%BA%E5%B7%A5%E4%BD%9C%E5%8C%BA%E9%85%8D%E7%BD%AE-jira"
source_url: "https://dokki.one/pub/docs/%E4%B8%BA%E5%B7%A5%E4%BD%9C%E5%8C%BA%E9%85%8D%E7%BD%AE-jira"
updated_at: "2026-12-08T07:26:39.932748+00:00"
generated_by: Dokki
---

# 为工作区配置 Jira

管理员为工作区配置一次 Jira 后，成员在文档里粘贴 Jira issue 链接，就能直接看到这个 issue 的标题、状态和负责人，不用切到 Jira。 开始之前 你需要是这个工作区的管理员。只有管理员能在左侧栏看到工作区的 设置 图标。 只支持 Jira Cloud，也就是网址形如 https://your-company.atlassian.net 的 Jira。公司自己部署的 Jira（

Canonical source: [https://dokki.one/pub/docs/%E4%B8%BA%E5%B7%A5%E4%BD%9C%E5%8C%BA%E9%85%8D%E7%BD%AE-jira](https://dokki.one/pub/docs/%E4%B8%BA%E5%B7%A5%E4%BD%9C%E5%8C%BA%E9%85%8D%E7%BD%AE-jira)

管理员为工作区配置一次 Jira 后，成员在文档里粘贴 Jira issue 链接，就能直接看到这个 issue 的标题、状态和负责人，不用切到 Jira。

## 开始之前

- 你需要是这个工作区的管理员。只有管理员能在左侧栏看到工作区的 **设置** 图标。
- 只支持 Jira Cloud，也就是网址形如 `https://your-company.atlassian.net` 的 Jira。公司自己部署的 Jira（Server 或 Data Center）无法连接。
- 准备一个用来读取 issue 的 Jira 账号。

> **注意：** 配置后，这个工作区里看得到文档的人，都会看到这个账号看得到的 issue 摘要。建议用只读、只开放所需项目的账号。

## 配置 Jira

1. 在左侧栏工作区名称旁点击 **设置** 图标，再点击 **集成**。
1. 在 Jira 一行点击 **配置**。
1. 在 **账号** 中选择一个已连接的 Jira 账号。还没有账号时，点击 **连接 Jira**，在弹出的窗口中登录 Atlassian 并授权，新账号会自动选中。
1. 填写 **名称** 和 **这个凭证授权了什么？**（可选），例如「Jira · 产品团队」和「只读 OPS 和 ENG 项目的 issue」。
1. 点击 **保存**。

![在“集成”中找到 Jira，点击“配置”。](https://dokki.one/api/i/dc8a02d8-c9e3-4e8f-86ad-390ef090fe5f/image/resource/dc8a02d8-c9e3-4e8f-86ad-390ef090fe5f/fefbc28e-382d-4d59-8f25-1fc1a3c2fb8d.png)

_在“集成”中找到 Jira，点击“配置”（英文界面为 Set up）。_

![还没有连接 Jira 账号时，点击“连接 Jira”。](https://dokki.one/api/i/dc8a02d8-c9e3-4e8f-86ad-390ef090fe5f/image/resource/dc8a02d8-c9e3-4e8f-86ad-390ef090fe5f/8bbacb36-cbe8-43d2-903b-4e0533b50517.png)

_还没有连接 Jira 账号时，点击“连接 Jira”（英文界面为 Connect Jira）。_

配置完成后，Jira 一行显示 **已启用**，下方写着这个账号能读取的站点，例如「读取 your-company.atlassian.net」。

> **提示：** 连接时会打开 Atlassian 的授权窗口。如果浏览器拦截了弹出窗口，请先允许。

## 在文档里查看 issue

1. 在 Jira 中复制 issue 链接，例如 `https://your-company.atlassian.net/browse/OPS-128`。
1. 粘贴到文档中。

链接会变成一张卡片，显示 issue 编号、标题、状态、优先级、负责人和更新时间。点击卡片右侧的刷新图标可以重新读取，点击打开图标会在 Jira 中打开这个 issue。

## 更换或移除账号

- **更换账号**：在 Jira 一行点击 **更换账号**，选择另一个账号，再点击 **保存**。
- **移除**：点击 **移除**，在确认框中再点击 **移除**。工作区不再使用这个账号，账号本身仍然保持连接。移除后，文档里的 Jira 卡片不再显示实时信息。

## 常见问题

### 卡片显示「工作区管理员把一个 Jira 账号共享给这个工作区后，这里就会显示实时信息。」

工作区还没有配置 Jira。请管理员按上面的步骤配置。管理员看到的卡片上有 **前往工作区集成设置**，点击可直接打开设置页。

![工作区还没配置 Jira 时，管理员可以从卡片直接打开集成设置。](https://dokki.one/api/i/dc8a02d8-c9e3-4e8f-86ad-390ef090fe5f/image/resource/dc8a02d8-c9e3-4e8f-86ad-390ef090fe5f/c189caf3-02c7-4f6f-b281-0ad35861f65c.png)

_工作区还没配置 Jira 时，管理员可以从卡片直接打开集成设置（英文界面为 Open workspace integrations）。_

### 卡片显示「Jira 集成需要有效连接」怎么办？

借给工作区的账号已断开或授权过期，**集成** 中 Jira 一行会显示 **需要重新连接**。管理员点击 **更换账号**，重新连接后保存。

### 卡片显示「该链接指向……而本工作区的 Jira 连接读取的是……」怎么办？

链接所在的 Jira 站点，不在这个账号的授权范围内。管理员换一个能访问该站点的账号，点击 **更换账号** 重新配置。

### 卡片显示「已连接的 Jira 账号看不到这个 Issue。」怎么办？

这个账号在 Jira 中没有查看该 issue 的权限。在 Jira 中给它对应项目的查看权限，或换一个能看到的账号。

---

适用版本：v1.114.0 · 最后核对：2026-12-08

---

Published from Dokki.
