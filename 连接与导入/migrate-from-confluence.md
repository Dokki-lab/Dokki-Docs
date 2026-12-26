---
title: "从 Confluence 迁移到 Dokki"
canonical: "https://dokki.one/pub/docs/migrate-from-confluence"
source_url: "https://dokki.one/pub/docs/migrate-from-confluence"
updated_at: "2026-12-08T07:27:10.636348+00:00"
generated_by: Dokki
---

# 从 Confluence 迁移到 Dokki

把 Confluence 的页面、博客文章和整个空间搬进 Dokki。页面层级、页面之间的链接、附件、标签和评论会一起带过来。 开始之前 连接来源需要工作区管理员。其他成员可以导入，但要管理员先连好。 Dokki 能访问你的 Confluence 站点时，走“连接”。访问不到时（比如内网自建站点），改用本文最后的“上传导出文件”。 想好要放进哪个文件夹。迁移页里可以直接选。 通过连接迁移 管理员打

Canonical source: [https://dokki.one/pub/docs/migrate-from-confluence](https://dokki.one/pub/docs/migrate-from-confluence)

把 Confluence 的页面、博客文章和整个空间搬进 Dokki。页面层级、页面之间的链接、附件、标签和评论会一起带过来。

## 开始之前

- 连接来源需要工作区管理员。其他成员可以导入，但要管理员先连好。
- Dokki 能访问你的 Confluence 站点时，走“连接”。访问不到时（比如内网自建站点），改用本文最后的“上传导出文件”。
- 想好要放进哪个文件夹。迁移页里可以直接选。

## 通过连接迁移

1. 管理员打开 **更多应用** → **迁移**，在 **连接** 区点 **新增连接**，选择 **Confluence**。
1. 点 **连接**，用 Atlassian 账号登录授权。也可以点 **改用令牌**，填写 **站点地址**、**账号邮箱** 和 **Confluence API 令牌**，再点 **保存连接**。

![新增连接对话框：Confluence](https://dokki.one/api/i/2bc6e9de-b0c9-45fe-bcd5-001d68bf5fdc/image/resource/2bc6e9de-b0c9-45fe-bcd5-001d68bf5fdc/465bec7c-c2e0-4795-86f2-952a3a7905a1.png)

_在 __**新增连接**__（英文界面为 __**Add a connection**__）中选择 __**Confluence**__，默认用 __**连接 Confluence**__（__**Connect Confluence**__）登录授权；需要用令牌时点下方的 __**改用令牌**__（__**Use a token instead**__）。_

1. 回到 **迁移** 页，点 **导入**。
1. 在 **来源** 里选 **Confluence**。
1. 在 **导入什么** 里选一种范围：
  
  - 第一项（界面显示为 **指定的page**）：每行粘贴一个页面链接、空间链接或内容 ID。
  - **<账号> 的全部内容**：导入这个连接能读到的全部内容。点 **导入** 后会再确认一次，选 **导入全部**。

> **注意：** 一次最多提交 100 项。超过的话分批提交，或直接选整个空间链接。

1. 在 **存放位置** 选一个文件夹。在 **导入之后** 选 **只复制一次**（迁移选这个）或 **保持同步**。
1. 点 **导入**。窗口会显示 **正在导入** 和进度。关掉窗口也不会中断，点 **完成** 即可。

![Confluence 导入对话框](https://dokki.one/api/i/2bc6e9de-b0c9-45fe-bcd5-001d68bf5fdc/image/resource/2bc6e9de-b0c9-45fe-bcd5-001d68bf5fdc/fd8ff3b4-6c0f-4f00-acdb-1fb84e485dca.png)

_在导入对话框（英文界面为 __**Import into General**__）中依次设置 __**来源**__（__**Source**__）、__**导入什么**__（__**What to bring in**__）、__**存放位置**__（__**Destination**__）和 __**导入之后**__（__**After importing**__），并选 __**只复制一次**__（__**Copy once**__）或 __**保持同步**__（__**Keep in sync**__）。_

> 提示：先用一个小空间或几个页面试一遍，确认效果再导入全部。已导入过的页面会被跳过，不会重复创建。

## 无法连接时：上传导出文件

1. 在 Confluence 的空间设置里导出空间，格式选 **XML**，并勾选包含附件。
1. 在 Dokki 的 **迁移** 页的 **连接** 区找到 **Confluence 导出文件**，点 **上传导出文件**，选择下载到的 `.zip`。
1. 页面会随转换逐步出现。完成后，文件夹里还会多一篇名为 **导入记录 — 空间标识 — 日期** 的文档，列出没能完整迁移的内容。

![Confluence 导出文件上传入口](https://dokki.one/api/i/2bc6e9de-b0c9-45fe-bcd5-001d68bf5fdc/image/resource/2bc6e9de-b0c9-45fe-bcd5-001d68bf5fdc/7c625c1a-d0e4-490d-93ce-9ffd198bd663.png)

_在 __**连接**__（英文界面为 __**Connections**__）区的 __**Confluence 导出文件**__（英文界面为 __**Confluence export**__）一行点 __**上传导出文件**__（英文界面为 __**Upload export**__），选择不超过 500 MB（英文提示为 up to 500 MB）的 _`.zip`_。_

> 注意：必须导出 XML。HTML 导出里的宏已经变成静态页面，Dokki 会直接拒绝。`.zip` 不能超过 500 MB，超过就按空间分批导出。

## 内容会变成什么

| Confluence 里的内容 | 在 Dokki 里 |
| --- | --- |
| 标题、列表、表格、代码块 | 保持原样，合并单元格也保留 |
| 页面之间的链接 | 改指向 Dokki 里的副本 |
| 附件、页面里的图片 | 作为文件导入，图片在页面里显示 |
| Draw.io 图 | 嵌入 `.drawio` 附件，页面内直接显示 |
| 提示框、面板 | 带标签的引用块 |
| 状态宏 | 方括号文字，颜色不保留 |
| Jira 单个工单 | 一个指向工单的链接，状态等实时字段不保留 |
| 目录、子页面列表等实时查询 | 目录不保留，其余留下标记，写明原来是什么宏 |
| 文字颜色、高亮 | 换成 Dokki 色板里最接近的颜色 |

> 注意：单个附件超过 50 MB 会导入失败，其余内容不受影响。

## 常见问题

**迁完后 Confluence 里的内容还在吗？**

还在。Dokki 只申请读取权限，不会改动或删除 Confluence 上的页面。

**页面里的链接会失效吗？**

不会。指向其他已导入页面的链接会改指向 Dokki 里的副本。指向没有一起导入的页面的链接，没有 Dokki 副本可指。

**评论、标签和 @提及会带过来吗？**

会。评论保留原作者，标签变成标签。@提及显示成姓名。较早建立的连接没有读取评论、标签和用户姓名的权限，@提及会显示成账号 ID，重新连接一次即可。

**导入失败了怎么办？**

失败的项目会自动重试。持续失败时，先确认连接的账号能打开这些页面，再重新连接并重新导入。

适用版本：v1.114.0 · 最后核对：2026-12-08

---

Published from Dokki.
