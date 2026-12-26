---
title: "从 SharePoint 迁移到 Dokki"
canonical: "https://dokki.one/pub/docs/migrate-from-sharepoint"
source_url: "https://dokki.one/pub/docs/migrate-from-sharepoint"
updated_at: "2026-12-08T07:27:17.461658+00:00"
generated_by: Dokki
---

# 从 SharePoint 迁移到 Dokki

把 SharePoint 站点里的文档库文件和站点页面搬进 Dokki。文件按文件保存，站点页面变成可编辑的文档。 开始之前 连接 SharePoint 需要工作区管理员，并且要用能读取这些站点的 Microsoft 账号登录。 先连接，再导入。没有连接时，粘贴链接也能提交，但得到的只是一篇写着链接的占位文档。 文档库的文件夹结构不会保留，文件会平铺在你选的位置。 步骤 管理员打开 更多应用 →

Canonical source: [https://dokki.one/pub/docs/migrate-from-sharepoint](https://dokki.one/pub/docs/migrate-from-sharepoint)

把 SharePoint 站点里的文档库文件和站点页面搬进 Dokki。文件按文件保存，站点页面变成可编辑的文档。

## 开始之前

- 连接 SharePoint 需要工作区管理员，并且要用能读取这些站点的 Microsoft 账号登录。
- 先连接，再导入。没有连接时，粘贴链接也能提交，但得到的只是一篇写着链接的占位文档。
- 文档库的文件夹结构不会保留，文件会平铺在你选的位置。

## 步骤

1. 管理员打开 **更多应用** → **迁移**，在 **连接** 区点 **新增连接**，选择 **SharePoint**，点 **连接**，用 Microsoft 账号登录授权。

![新增连接对话框：SharePoint](https://dokki.one/api/i/a28cc07d-c3ba-444a-b4cb-401bc5c1d96e/image/resource/a28cc07d-c3ba-444a-b4cb-401bc5c1d96e/26afd984-06af-493b-8acf-347a2c3d1c6b.png)

_在 __**新增连接**__（英文界面为 __**Add a connection**__）中选择 __**SharePoint**__，点 __**连接 SharePoint**__（__**Connect SharePoint**__）登录授权。_

1. 回到 **迁移** 页，点 **导入**。也可以在任意文件夹的新建菜单里选 **导入…**。
1. 在 **来源** 里选 **SharePoint**，确认旁边显示账号名，而不是 **未连接**。
1. 在 **导入什么** 里选一种范围：
  
  - 第一项（界面显示为 **指定的item**）：每行粘贴一个文件或文件夹的链接。
  - **<账号> 的全部内容**：导入这个账号能读到的所有站点里的全部文件，以及所有站点页面。点 **导入** 后会再确认一次，选 **导入全部**。
1. 在 **存放位置** 选文件夹。在 **导入之后** 选 **只复制一次**（迁移选这个）或 **保持同步**。
1. 点 **导入**。窗口会显示 **正在导入** 和进度。关掉窗口也不会中断，点 **完成** 即可。

![SharePoint 导入对话框](https://dokki.one/api/i/a28cc07d-c3ba-444a-b4cb-401bc5c1d96e/image/resource/a28cc07d-c3ba-444a-b4cb-401bc5c1d96e/898e1cbf-5267-4e93-99d2-24ddd24780d2.png)

_在 __**来源**__（英文界面为 __**Source**__）选 __**SharePoint**__，在 __**导入什么**__（__**What to bring in**__）的 __**指定的item**__（__**Specific items**__）中每行粘贴一个文件或文件夹链接，并在 __**导入之后**__（__**After importing**__）选 __**只复制一次**__（__**Copy once**__）。_

> 提示：粘贴文件夹链接时，Dokki 会导入里面所有层级的文件。第一次先用一个小文件夹试。

> 注意：一次最多提交 100 项。单个文件超过 50 MB 会导入失败。

## 内容会变成什么

| SharePoint 里的内容 | 在 Dokki 里 |
| --- | --- |
| 文档库里的文件 | 原样保存的文件，Word、Excel 仍是原格式 |
| 文件夹 | 不保留，里面的文件平铺在目标位置 |
| 站点页面 | 可编辑的文档，通过 **全部内容** 导入 |
| 页面上的文字块 | 按阅读顺序合成一篇连续的文档 |
| 新闻、列表视图、嵌入仪表盘等实时内容 | 通常不会有内容，请改为放链接，或在 Dokki 里重建 |
| SharePoint 列表 | 不导入。先导出成 CSV 再导入文件 |

评论、页面历史和权限也不会带过来。导入后在 Dokki 里重新设置分享，没有分享的内容只有你自己能看到。

> 注意：Word、Excel 文件不会转成 Dokki 文档。想在 Dokki 里编辑的少数文件，导入后把内容复制到新文档。

## 常见问题

**粘贴一个站点页面的链接，能得到文档吗？**

站点页面的可靠导入方式是 **全部内容**。粘贴单个页面链接的结果，请先用一个页面试，再决定是否批量处理。

**连接时提示需要管理员同意怎么办？**

这是 Microsoft 租户的设置。请 Microsoft 365 管理员为 Dokki 授予读取文件和站点的权限，再连接一次。

**导入失败了怎么办？**

先确认你的 Microsoft 账号能直接打开这个站点，站点权限是最常见的原因。再重新连接并重新导入。失败的项目会自动重试。

**没有连接就粘贴了链接，得到一篇只有链接的文档怎么办？**

删掉这篇文档，让管理员连接 SharePoint 后重新导入。

适用版本：v1.114.0 · 最后核对：2026-12-08

---

Published from Dokki.
