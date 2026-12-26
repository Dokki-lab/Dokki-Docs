---
title: "从 Google Drive 迁移到 Dokki"
canonical: "https://dokki.one/pub/docs/migrate-from-google-drive"
source_url: "https://dokki.one/pub/docs/migrate-from-google-drive"
updated_at: "2026-12-08T07:27:15.221964+00:00"
generated_by: Dokki
---

# 从 Google Drive 迁移到 Dokki

把 Google Drive 里选中的文件和文件夹搬进 Dokki，也可以一次导入你能读到的全部文件。Google 文档会变成 Dokki 文档，其他文件按文件保存。 开始之前 连接 Google Drive 需要工作区管理员。其他成员可以导入，但要管理员先连好。 Google Drive 必须先连接才能导入，没有连接时导入按钮不可用。 先想好放进哪个文件夹。Drive 的文件夹结构不会保留，所有

Canonical source: [https://dokki.one/pub/docs/migrate-from-google-drive](https://dokki.one/pub/docs/migrate-from-google-drive)

把 Google Drive 里选中的文件和文件夹搬进 Dokki，也可以一次导入你能读到的全部文件。Google 文档会变成 Dokki 文档，其他文件按文件保存。

## 开始之前

- 连接 Google Drive 需要工作区管理员。其他成员可以导入，但要管理员先连好。
- Google Drive 必须先连接才能导入，没有连接时导入按钮不可用。
- 先想好放进哪个文件夹。Drive 的文件夹结构不会保留，所有文件会平铺在你选的位置。

## 步骤

1. 管理员打开 **更多应用** → **迁移**，在 **连接** 区点 **新增连接**，选择 **Google Drive**，点 **连接**，用 Google 账号登录授权。

![新增连接对话框：Google Drive](https://dokki.one/api/i/7c4326c2-083f-42ce-bc38-46c8af19c144/image/resource/7c4326c2-083f-42ce-bc38-46c8af19c144/f71933d2-44dd-4489-b39f-7345bb18fb32.png)

_在 __**新增连接**__（英文界面为 __**Add a connection**__）中选择 __**Google Drive**__，点 __**连接 Google Drive**__（__**Connect Google Drive**__）登录授权。_

1. 回到 **迁移** 页，点 **导入**。也可以在任意文件夹的新建菜单里选 **导入…**。
1. 在 **来源** 里选 **Google Drive**。已连接时，它旁边会显示账号名。
1. 在 **导入什么** 里选一种范围：
  
  - 第一项（界面显示为 **指定的file**）：点 **从 Google Drive 选择**，在弹出的选择器里勾选文件或文件夹，可以多选。
  - **<账号> 的全部内容**：导入你能读到的全部文件，包括别人分享给你的。点 **导入** 后会再确认一次，选 **导入全部**。
1. 在 **存放位置** 选文件夹。在 **导入之后** 选 **只复制一次** 或 **保持同步**。
1. 点 **导入**。窗口会显示 **正在导入** 和进度。关掉窗口也不会中断，点 **完成** 即可。

> 提示：选中文件夹时，Dokki 会导入文件夹里所有层级的文件。第一次建议先选一个小文件夹试试。

> 注意：一次最多提交 100 项。单个文件超过 50 MB 会导入失败。

## 文件会变成什么

| Google Drive 里的内容 | 在 Dokki 里 |
| --- | --- |
| Google 文档 | Dokki 文档 |
| Google 表格 | CSV 文件 |
| Google 幻灯片 | PDF 文件 |
| Word、Excel、PDF、图片等其他文件 | 原样保存的文件 |
| 文件夹 | 不保留，里面的文件平铺在目标位置 |

> 注意：Google 表格不会变成 Dokki 表格，而是一份 CSV 文件。公式、单元格格式和多个工作表不会保留，CSV 里只有第一个工作表的数值。需要继续计算的，在 Dokki 里重建一张表格。

另外，评论和建议、分享设置、修订历史都不会带过来。导入后在 Dokki 里重新设置分享，没有分享的内容只有你自己能看到。

## 常见问题

**选“保持同步”和“只复制一次”有什么区别？**

迁移选 **只复制一次**，得到的是一份快照。选 **保持同步** 时，Drive 里文件更新后，Dokki 的副本会跟着更新。

**“导入全部”会导入回收站里的文件吗？**

不会。回收站里的文件会被排除，文件夹本身也不会单独导入。

**导入全部时提示要重新连接怎么办？**

较早建立的连接没有授予读取全部文件的权限。让管理员重新连接 Google Drive，授予只读访问后再导入。

**同一个文件导入两次会怎样？**

已经导入过的文件会被跳过，不会重复创建。

适用版本：v1.114.0 · 最后核对：2026-12-08

---

Published from Dokki.
