---
title: "同步飞书知识库到 Dokki"
canonical: "https://dokki.one/pub/docs/%E5%90%8C%E6%AD%A5%E9%A3%9E%E4%B9%A6%E7%9F%A5%E8%AF%86%E5%BA%93%E5%88%B0-dokki"
source_url: "https://dokki.one/pub/docs/%E5%90%8C%E6%AD%A5%E9%A3%9E%E4%B9%A6%E7%9F%A5%E8%AF%86%E5%BA%93%E5%88%B0-dokki"
updated_at: "2026-12-08T07:26:58.964634+00:00"
generated_by: Dokki
---

# 同步飞书知识库到 Dokki

把飞书或 Lark 的知识库同步到 Dokki。设置好以后，飞书里新增或修改的内容会自动同步过来。团队可以在 Dokki 里搜索这些内容，AI 助手和 Agent 也能读取。 本篇截图来自 Lark（飞书国际版）。 本篇内容 开始之前 第 1 步：在飞书创建应用 第 2 步：开通读取权限 第 3 步：添加机器人并发布版本 第 4 步：把应用加进知识库 第 5 步：在 Dokki 新增连接 第 6

Canonical source: [https://dokki.one/pub/docs/%E5%90%8C%E6%AD%A5%E9%A3%9E%E4%B9%A6%E7%9F%A5%E8%AF%86%E5%BA%93%E5%88%B0-dokki](https://dokki.one/pub/docs/%E5%90%8C%E6%AD%A5%E9%A3%9E%E4%B9%A6%E7%9F%A5%E8%AF%86%E5%BA%93%E5%88%B0-dokki)

把飞书或 Lark 的知识库同步到 Dokki。设置好以后，飞书里新增或修改的内容会自动同步过来。团队可以在 Dokki 里搜索这些内容，AI 助手和 Agent 也能读取。

本篇截图来自 Lark（飞书国际版）。

**本篇内容**

- 开始之前
- 第 1 步：在飞书创建应用
- 第 2 步：开通读取权限
- 第 3 步：添加机器人并发布版本
- 第 4 步：把应用加进知识库
- 第 5 步：在 Dokki 新增连接
- 第 6 步：导入知识库并保持同步
- 查看同步状态
- 会同步哪些内容
- 常见问题

## 开始之前

- 你需要是这个知识库的管理员，并且能在知识库所属的飞书组织里创建企业自建应用。
- 在 Dokki 新增连接需要工作区管理员。连接好以后，有新建内容权限的成员都可以发起导入。
- Dokki 只读取飞书的内容，不会修改飞书。

## 第 1 步：在飞书创建应用

1. 打开开发者后台：国内飞书为 open.feishu.cn，Lark 为 open.larksuite.com。如果你加入了多个组织，点击右上角头像，在 **切换账号** 中切到知识库所属的组织。
2. 在 **企业自建应用** 中点击 **创建企业自建应用**。

![开发者后台首页](https://dokki.one/api/i/dd1e1ff8-b6f2-41f0-b712-96743e6cc4d9/image/resource/dd1e1ff8-b6f2-41f0-b712-96743e6cc4d9/491e1ae6-fb17-4338-b955-3dd22b2e317e.png)

_在开发者后台的 **企业自建应用** 中点击 **创建企业自建应用**（英文界面为 **Custom Apps**、**Create Custom App**）。_

3. 填写 **应用名称** 和 **应用描述**，选择图标，点击 **创建**。

![创建企业自建应用对话框](https://dokki.one/api/i/dd1e1ff8-b6f2-41f0-b712-96743e6cc4d9/image/resource/dd1e1ff8-b6f2-41f0-b712-96743e6cc4d9/70759044-04bc-4323-878a-7fafe9425c63.png)

_在对话框中填写应用名称和应用描述，选择图标，点击 **创建**（英文界面为 **Create**）。应用名称会显示在知识库的成员列表里，建议取一个看得出用途的名称，例如“Dokki 同步”。_

> **注意：** 应用必须建在知识库所属的组织里。建在其他组织的应用，加不进这个知识库。

4. 进入应用后，在 **凭证与基础信息** 中找到 App ID 和 App Secret，第 5 步会用到。

![凭证与基础信息](https://dokki.one/api/i/dd1e1ff8-b6f2-41f0-b712-96743e6cc4d9/image/resource/dd1e1ff8-b6f2-41f0-b712-96743e6cc4d9/f267e6fb-fd95-445c-b542-e18176b33e4f.png)

_在 **凭证与基础信息**（英文界面为 **Credentials & Basic Info**）中，App ID 和 App Secret 旁边都有复制图标；App Secret 默认以星号显示。_

> **注意：** App Secret 只填入 Dokki 的连接表单。不要贴进文档、聊天或代码仓库。

## 第 2 步：开通读取权限

1. 在左侧点击 **权限管理**。
2. 点击 **批量导入/导出权限**（英文界面为 **Batch import/export scopes**）。应用已经有权限时，这个按钮收在 **批量处理**（**Batch Actions**）菜单里。

![权限管理页](https://dokki.one/api/i/dd1e1ff8-b6f2-41f0-b712-96743e6cc4d9/image/resource/dd1e1ff8-b6f2-41f0-b712-96743e6cc4d9/c1e29468-aaa0-432c-867e-a042bb1a5b67.png)

_在 **权限管理**（英文界面为 **Permissions & Scopes**）中点击 **批量导入/导出权限**。_

3. 把编辑框里的内容全部换成下面的权限列表，点击 **下一步，确认新增权限**（英文界面为 **Next, Review New Scopes**），再点击 **申请开通**。

```json
{
  "scopes": {
    "tenant": [
      "wiki:wiki:readonly",
      "drive:drive:readonly",
      "drive:drive.metadata:readonly",
      "docx:document:readonly",
      "docs:document:export",
      "bitable:app:readonly",
      "sheets:spreadsheet:readonly",
      "minutes:minutes.basic:read",
      "minutes:minutes.transcript:export",
      "contact:contact.base:readonly"
    ],
    "user": []
  }
}
```

![批量导入/导出权限对话框](https://dokki.one/api/i/dd1e1ff8-b6f2-41f0-b712-96743e6cc4d9/image/resource/dd1e1ff8-b6f2-41f0-b712-96743e6cc4d9/d0efa1d7-12e1-4e51-8160-280d29ff7d80.png)

_在 **批量导入/导出权限** 对话框的 **Import** 选项卡中，编辑框里是上面的权限列表，粘贴后点击 **下一步，确认新增权限**（英文界面为 **Next, Review New Scopes**）。_

这些都是只读权限，身份选“应用身份”。其中知识库、云空间文件夹、文件标题、文档内容、导出和多维表格这几项是必需的，少开会导致对应内容同步失败。妙记、电子表格内容和 @提及的姓名这三项用到才需要。

部分界面在确认新增权限后，还会多一步 **Next, Configure Data Access Scopes**（配置数据范围）：在右侧的面板里点击 **Add Scopes**，再继续申请开通。没有这一步时直接往下做即可。

在 Dokki 的连接表单里，**要开通的权限** 会列出这些权限名称，点击 **复制全部** 可以复制。保存连接后，表单会显示哪些已开通，哪些还没有（见第 5 步）。

> **提示：** 如果你们的飞书要求管理员审核权限变更，还需要创建版本并发布，审核通过后权限才会生效。

## 第 3 步：添加机器人并发布版本

添加机器人能力并发布版本后，就能在知识库里把应用加为成员。

1. 在左侧点击 **添加应用能力**，在 **机器人** 卡片上点击 **添加**。

![添加应用能力](https://dokki.one/api/i/dd1e1ff8-b6f2-41f0-b712-96743e6cc4d9/image/resource/dd1e1ff8-b6f2-41f0-b712-96743e6cc4d9/340afddd-d8d5-46a7-be6a-3f55dfd7441f.png)

_在 **添加应用能力**（英文界面为 **Add Features**）中，点击 **机器人**（**Bot**）卡片上的 **添加**（**Add**）。已经添加过的应用，卡片上显示“配置”。_

2. 在左侧点击 **版本管理与发布**，点击 **创建版本**（英文界面为 **Create Version**），填写版本号和更新说明后保存。随后会弹出确认提交发布申请的对话框（英文界面为 **Submit the release request?**），点击其中的提交按钮（**Submit for release**）。

![版本管理与发布](https://dokki.one/api/i/dd1e1ff8-b6f2-41f0-b712-96743e6cc4d9/image/resource/dd1e1ff8-b6f2-41f0-b712-96743e6cc4d9/37f9c331-bd44-421c-a999-109a006b40b0.png)

_在 **版本管理与发布**（英文界面为 **Version Management & Release**）中创建版本。发布后，版本状态显示“已发布”（英文界面为 **Released**），应用名称旁的标记变为 **Enabled**。_

如果你们的飞书要求管理员审核应用，等审核通过后再继续。页面提示当前版本不需要审批时（英文界面为 **No approval is required for the current version release request.**），提交后版本会直接上线。

## 第 4 步：把应用加进知识库

1. 打开要同步的知识库，点击左下角的齿轮图标（**设置**）。

![知识库设置入口](https://dokki.one/api/i/dd1e1ff8-b6f2-41f0-b712-96743e6cc4d9/image/resource/dd1e1ff8-b6f2-41f0-b712-96743e6cc4d9/2124f1ef-8ae0-49ef-8ecf-8e4c4bb9c5ca.png)

_知识库侧边栏左下角的齿轮图标是 **设置**（英文界面为 **Settings**）。_

2. 打开 **成员设置**（英文界面为 **Members** 选项卡），在 **角色与权限**（**Roles and permissions**）中选择 **可阅读的成员**（英文界面中是 **Viewer** 选项卡），点击 **添加成员**（**+ Add Member**）。

![知识库成员设置](https://dokki.one/api/i/dd1e1ff8-b6f2-41f0-b712-96743e6cc4d9/image/resource/dd1e1ff8-b6f2-41f0-b712-96743e6cc4d9/dc854578-4497-4b23-83a1-9e1a46c32389.png)

_在 **成员设置** 的 **角色与权限** 中选中 **可阅读的成员**，点击 **添加成员**；英文界面的角色选项卡依次是 **Admin**、**Editor**、**Viewer**。_

3. 搜索第 1 步填写的应用名称，勾选这个应用，点击 **下一步**。

![添加成员对话框](https://dokki.one/api/i/dd1e1ff8-b6f2-41f0-b712-96743e6cc4d9/image/resource/dd1e1ff8-b6f2-41f0-b712-96743e6cc4d9/60aab6de-ec18-4d0b-af75-d98df8c86000.png)

_在添加成员对话框中搜索应用名称，勾选结果里带应用图标的那一项，点击 **下一步**（英文界面为 **Next**）。_

4. 不需要通知时，取消勾选 **发送通知**，点击 **确认**。勾选时按钮显示为 **发送**。

![确认添加对话框](https://dokki.one/api/i/dd1e1ff8-b6f2-41f0-b712-96743e6cc4d9/image/resource/dd1e1ff8-b6f2-41f0-b712-96743e6cc4d9/27dd5966-443e-467f-8d1b-c336fe1cd547.png)

_不需要通知时，取消勾选 **发送通知**，点击 **确认**（英文界面为 **Send a notification**、**Confirm**）。_

5. 应用出现在 **可阅读的成员** 列表中，并标为 App，这一步就完成了。

![可阅读的成员列表](https://dokki.one/api/i/dd1e1ff8-b6f2-41f0-b712-96743e6cc4d9/image/resource/dd1e1ff8-b6f2-41f0-b712-96743e6cc4d9/013a4aba-a637-4df9-80cd-885c407e69eb.png)

_应用出现在 **可阅读的成员** 中，名称下方标为 App。_

> **提示：** Dokki 只读取内容，给 **可阅读的成员** 就够了。

> **注意：** 把应用从知识库成员中移除后，同步会失败。

## 第 5 步：在 Dokki 新增连接

1. 在左侧导航点击 **更多应用**，选择 **迁移**。如果你已把 **迁移** 拖到导航栏上，直接点它。
2. 在 **连接** 中点击 **新增连接**。

![迁移页的连接](https://dokki.one/api/i/dd1e1ff8-b6f2-41f0-b712-96743e6cc4d9/image/resource/dd1e1ff8-b6f2-41f0-b712-96743e6cc4d9/2b42f8e0-7487-439a-ac7f-03125c1d9faf.png)

_在 **迁移**（英文界面为 **Migration**）页的 **连接**（**Connections**）中点击 **新增连接**（**Add connection**）。还没有任何连接时，按钮显示在 **还没有连接** 的提示下面。_

3. 选择 **Feishu / Lark**。这个来源的表单会在同一个对话框里展开，不会另开一步。

![新增连接对话框](https://dokki.one/api/i/dd1e1ff8-b6f2-41f0-b712-96743e6cc4d9/image/resource/dd1e1ff8-b6f2-41f0-b712-96743e6cc4d9/4223b66a-a1c8-464f-b0c9-74bbd3741483.png)

_在 **新增连接**（英文界面为 **Add a connection**）中选择 **Feishu / Lark**，表单在下方展开。_

4. 填写 App ID 和 App Secret。国内飞书在 **区域** 中填写 `feishu`；Lark 留空即可。**区域** 是可选的文本框，不是下拉选择。**Feishu / Lark API 令牌** 不用填写。
5. 可以在 **该连接的名称** 中填一个好认的名称，然后往下滚动对话框，点击 **保存连接**。

![Feishu / Lark 连接表单](https://dokki.one/api/i/dd1e1ff8-b6f2-41f0-b712-96743e6cc4d9/image/resource/dd1e1ff8-b6f2-41f0-b712-96743e6cc4d9/5eb06cc5-b526-4bd6-a6cc-b98967812348.png)

_连接表单依次是 **Feishu / Lark API 令牌**、App ID、App Secret、**区域**、**要开通的权限** 和 **该连接的名称**，最下面是 **保存连接**（英文界面为 **Region**、**Permissions to enable**、**Name for this connection**、**Save connection**）。对话框内容较长，需要往下滚动才能看到 **保存连接**。_

保存时，Dokki 会先向飞书或 Lark 验证 App ID 和 App Secret，验证不过就不会保存：

- 提示“飞书 / Lark 未接受 App ID 或 App Secret。请到开发者后台检查这两项。”：到开发者后台核对这两项。
- 提示“这组凭证属于飞书（中国）。请将 Region 设为 feishu。”或“这组凭证属于 Lark。请将 Region 设为 larksuite。”：区域填错了，按提示修改。

保存后，对话框不会关闭，**要开通的权限** 的每一项右边会出现勾（已开通）或问号（没有开通），下方显示 **检查时间** 和 **重新检查**。这里只检查权限有没有开通，不检查内容有没有分享给应用。

![保存后的权限检查](https://dokki.one/api/i/dd1e1ff8-b6f2-41f0-b712-96743e6cc4d9/image/resource/dd1e1ff8-b6f2-41f0-b712-96743e6cc4d9/29d92b60-2b98-461d-83a7-bea531c194a0.png)

_保存连接后，**要开通的权限** 旁边显示检查结果（英文界面为 **Checked at**、**Check again**）。必需的权限打勾；没有开通的可选权限显示问号。_

## 第 6 步：导入知识库并保持同步

1. 在飞书打开第 4 步的知识库 **设置** 页面，复制浏览器地址栏中的链接。链接格式是 `https://<你的飞书域名>/wiki/settings/<知识库 ID>`。
2. 回到 Dokki 的 **迁移** 页面，点击 **导入**。
3. 在 **来源** 中选择 Feishu / Lark。
4. 在 **导入什么** 中选择 **指定的…**，粘贴链接。
5. 在 **存放位置** 中选择要放入的文件夹，默认是 **工作区最上层**。
6. 在 **导入之后** 中选择 **保持同步**，点击 **导入**。

![导入对话框](https://dokki.one/api/i/dd1e1ff8-b6f2-41f0-b712-96743e6cc4d9/image/resource/dd1e1ff8-b6f2-41f0-b712-96743e6cc4d9/4b1821ad-00e9-47e2-aeaa-bdbfaf95ea0b.png)

_对话框标题是 **导入到 …**（图中为 **导入到** 加工作区名称）。依次选择 **来源**、**导入什么**（**指定的…**，英文界面为 **Specific items**）、**存放位置** 和 **导入之后**（**保持同步**，英文界面为 **Keep in sync**），再点击 **导入**（**Import**）。这个对话框较长，图中已缩小。_

可以粘贴的链接：

| 链接 | 会导入 |
| --- | --- |
| `…/wiki/settings/<知识库 ID>` 或 `…/wiki/space/<知识库 ID>` | 整个知识库 |
| `…/wiki/<页面 token>` | 这个页面和它下面的子页面 |

导入开始后会显示 **正在导入** 窗口。关闭窗口后，导入会在后台继续。

## 查看同步状态

**迁移** 页面的 **同步中** 列出所有保持同步的导入，显示已同步的项目数，以及上次和下次同步的时间。默认约每 15 分钟检查一次。

![同步中](https://dokki.one/api/i/dd1e1ff8-b6f2-41f0-b712-96743e6cc4d9/image/resource/dd1e1ff8-b6f2-41f0-b712-96743e6cc4d9/1e9778e0-ff62-4686-b57e-4d66b0a9ebf0.png)

_在 **同步中**（英文界面为 **Syncing**）里，每条保持同步的导入会显示已同步的项目数、上次和下次同步的时间，行末是 ⋯ 按钮。_

点击 ⋯ 可以：

- **立即同步**：不等下一次检查，马上同步。
- **在 Feishu / Lark 打开**、**打开 Dokki 文件夹**。
- **停止同步**：这条导入移到 **一次性导入**，已导入的文档保留，之后不再更新。随时可以点击 **改为保持同步** 恢复。

![更多操作菜单](https://dokki.one/api/i/dd1e1ff8-b6f2-41f0-b712-96743e6cc4d9/image/resource/dd1e1ff8-b6f2-41f0-b712-96743e6cc4d9/8bc96811-24db-4d4e-9351-27d78b4d605e.png)

_点击 ⋯ 展开的菜单有 **立即同步**、**在 Feishu / Lark 打开**、**打开 Dokki 文件夹**，分隔线下面是 **停止同步**（英文界面为 **Sync now**、**Stop syncing**）。_

点击导入的名称进入详情页，可以按 **全部**、**需要处理**、**暂不支持**、**已停止** 查看每一项的状态和原因。

![导入详情页](https://dokki.one/api/i/dd1e1ff8-b6f2-41f0-b712-96743e6cc4d9/image/resource/dd1e1ff8-b6f2-41f0-b712-96743e6cc4d9/d70439c4-8d01-41df-b36f-10341d90657d.png)

_导入详情页的右上角有 **立即同步** 和 ⋯ 按钮，下面按 **全部**、**需要处理**、**暂不支持**、**已停止** 分组列出每一项（英文界面为 **Sync now**、**All**、**Needs attention**、**Not supported yet**、**Stopped**）。_

> **注意：** 保持同步的文档以飞书为准。飞书里的内容更新后，会覆盖你在 Dokki 中做的修改。要在 Dokki 里单独编辑，请先 **停止同步**。

## 会同步哪些内容

- 文档的标题、正文、列表、表格、代码、链接和图片。
- 单独的电子表格导入为 xlsx 文件，幻灯片导入为 pdf 文件。
- 飞书多维表格同步成 Dokki 数据表；文档中嵌入的多维表格也会变成数据表，每篇最多 10 个。
- 嵌入的电子表格超过 200 行或 30 列，以及画板、思维笔记等其他嵌入块，会显示为“未同步”的提示。
- 思维笔记暂不支持；评论不会导入。
- 妙记可以导入，需要开通妙记相关权限。

## 常见问题

### 同步失败，提示“Feishu / Lark 拒绝了请求：这个账号没有相应权限”？

应用还不是这个知识库的成员，或者已经被移除。按第 4 步把应用加为 **可阅读的成员**，再点击 **立即同步**。如果加了仍然失败，请确认应用是在知识库所属的组织里创建的。

### 提示“Feishu / Lark 应用缺少读取这个内容所需的权限”？

应用少开了第 2 步中的某项权限，提示里会写明需要哪项。到开发者后台的 **权限管理** 中，以应用身份开通这项权限。如果需要审核，还要创建版本并发布，管理员审核通过后才会生效。然后点击 **立即同步**，并确认 App ID 与这个连接使用的一致。

### 在知识库的“添加成员”里搜不到应用？

先确认第 3 步已经添加机器人并发布了版本。仍然搜不到时，可以在飞书新建一个群，把应用的机器人加进群，再把这个群加为知识库的 **可阅读的成员**，效果相同。

### 提示“Feishu / Lark 连接已失效。”？

App Secret 可能被重置过。工作区管理员在 **迁移** → **连接** 中点击 **更换凭证**，填入新的 App Secret。使用这个连接的同步会改用新的凭证。

### 思维笔记显示“暂不支持”？

Dokki 暂时不能导入思维笔记。知识库里的其他内容不受影响，会照常同步。

![暂不支持的原因](https://dokki.one/api/i/dd1e1ff8-b6f2-41f0-b712-96743e6cc4d9/image/resource/dd1e1ff8-b6f2-41f0-b712-96743e6cc4d9/696b30b8-e3c2-4f82-aff6-2a1cc2077e2c.png)

_在 **暂不支持** 选项卡中，每一项会用橙色文字写明原因。图中是一篇思维笔记，英文界面里原因为 “Dokki cannot import mindnote items from Feishu / Lark.”，点击 **查看服务商原始信息**（英文界面为 **Show provider message**）可以看到飞书返回的原始错误。_

### 在飞书删除了页面，Dokki 里的副本会怎样？

副本会保留，显示在详情页的 **已停止** 中，之后不再同步。

适用版本：v1.114.0 · 最后核对：2026-12-08

---

Published from Dokki.
