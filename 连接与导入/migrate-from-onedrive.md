---
title: "从 OneDrive 迁移到 Dokki"
canonical: "https://dokki.one/pub/docs/migrate-from-onedrive"
source_url: "https://dokki.one/pub/docs/migrate-from-onedrive"
updated_at: "2026-12-08T07:27:19.605043+00:00"
generated_by: Dokki
---

# 从 OneDrive 迁移到 Dokki

把 OneDrive 里的文件和文件夹搬进 Dokki。文件保持原来的格式，可以在 Dokki 里打开、下载和搜索。 开始之前 连接 OneDrive 需要工作区管理员，并且要用能读取这些文件的 Microsoft 账号登录。 先连接，再导入。没有连接时，粘贴链接也能提交，但得到的只是一篇写着链接的占位文档。 文件夹结构不会保留，文件会平铺在你选的位置。 步骤 管理员打开 更多应用 → 迁移 ，在

Canonical source: [https://dokki.one/pub/docs/migrate-from-onedrive](https://dokki.one/pub/docs/migrate-from-onedrive)

把 OneDrive 里的文件和文件夹搬进 Dokki。文件保持原来的格式，可以在 Dokki 里打开、下载和搜索。

## 开始之前

- 连接 OneDrive 需要工作区管理员，并且要用能读取这些文件的 Microsoft 账号登录。
- 先连接，再导入。没有连接时，粘贴链接也能提交，但得到的只是一篇写着链接的占位文档。
- 文件夹结构不会保留，文件会平铺在你选的位置。

## 步骤

1. 管理员打开 **更多应用** → **迁移**，在 **连接** 区点 **新增连接**，选择 **OneDrive**，点 **连接**，用 Microsoft 账号登录授权。

![新增连接对话框：OneDrive](https://dokki.one/api/i/34d6203d-110d-45fc-b987-ac434e75c046/image/resource/34d6203d-110d-45fc-b987-ac434e75c046/21b6629e-9014-46ff-8e95-f2467d8ddc36.png)

_在 __**新增连接**__（英文界面为 __**Add a connection**__）中选择 __**OneDrive**__，点 __**连接 OneDrive**__（__**Connect OneDrive**__）登录授权。_

1. 在 OneDrive 里获取要迁移的文件或文件夹的共享链接。
1. 回到 **迁移** 页，点 **导入**。也可以在任意文件夹的新建菜单里选 **导入…**。
1. 在 **来源** 里选 **OneDrive**，确认旁边显示账号名，而不是 **未连接**。
1. 在 **导入什么** 里选一种范围：
  
  - 第一项（界面显示为 **指定的file**）：每行粘贴一个共享链接。
  - **<账号> 的全部内容**：导入你自己 OneDrive 里的全部文件，以及别人分享给你的文件。点 **导入** 后会再确认一次，选 **导入全部**。
1. 在 **存放位置** 选文件夹。在 **导入之后** 选 **只复制一次**（迁移选这个）或 **保持同步**。点 **导入**。
1. 窗口会显示 **正在导入** 和进度。关掉窗口也不会中断，点 **完成** 即可。

![OneDrive 导入对话框](https://dokki.one/api/i/34d6203d-110d-45fc-b987-ac434e75c046/image/resource/34d6203d-110d-45fc-b987-ac434e75c046/899ac41c-f431-4240-9d7f-64a54d868880.png)

_在 __**来源**__（英文界面为 __**Source**__）选 __**OneDrive**__，在 __**导入什么**__（__**What to bring in**__）的 __**指定的file**__（__**Specific files**__）中每行粘贴一个共享链接，并在 __**导入之后**__（__**After importing**__）选 __**只复制一次**__（__**Copy once**__）。_

> 提示：粘贴文件夹的共享链接时，Dokki 会导入里面所有层级的文件。第一次先用一个小文件夹试。

> 注意：一次最多提交 100 项。单个文件超过 50 MB 会导入失败，需要手动处理。

## 内容会变成什么

OneDrive 是文件存储，Dokki 也把它当文件处理：

- Word、Excel、PDF、图片等文件，按原格式保存。
- 文件夹不保留，里面的文件平铺在目标位置。
- Word、Excel 不会转成可编辑的 Dokki 文档。需要在 Dokki 里编辑的少数文件，导入后把内容复制到新文档。

共享链接和权限、版本历史不会带过来。导入后在 Dokki 里重新设置分享，没有分享的内容只有你自己能看到。

## 常见问题

**选“保持同步”会怎样？**

OneDrive 里的文件更新后，Dokki 的副本会跟着更新。同步只是单向的，Dokki 里的改动不会写回 OneDrive。迁移时选 **只复制一次** 即可。

**连接时提示需要管理员同意怎么办？**

这是 Microsoft 租户的设置。请 Microsoft 365 管理员为 Dokki 授予读取文件的权限，再连接一次。

**导入失败了怎么办？**

先确认你的 Microsoft 账号能直接打开这个文件。授权过期时重新连接。失败的项目会自动重试。大文件夹需要一些时间，请在窗口里看进度，不要重复提交。

**没有连接就粘贴了链接，得到一篇只有链接的文档怎么办？**

删掉这篇文档，让管理员连接 OneDrive 后重新导入。

适用版本：v1.114.0 · 最后核对：2026-12-08

---

Published from Dokki.
