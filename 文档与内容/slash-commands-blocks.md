---
title: "插入内容块和斜杠命令"
canonical: "https://dokki.one/pub/docs/slash-commands-blocks"
source_url: "https://dokki.one/pub/docs/slash-commands-blocks"
updated_at: "2026-12-08T07:25:00.265135+00:00"
generated_by: Dokki
---

# 插入内容块和斜杠命令

在文档里输入 / ，从命令菜单里选一项，就能插入标题、列表、表格、图片、嵌入内容等块。这篇是菜单的完整清单，方便你按名字找到要用的那一项。 开始之前 你需要这份文档的 可编辑 权限，而且文档没有被锁定。 菜单里的名称和说明目前只有英文，没有中文版本。下面的表格列出了每一项的英文名称。 打开菜单并插入 把光标放在要插入的位置，输入 / 。 继续输入关键词，菜单会随着输入筛选。关键词用英文，例如输入

Canonical source: [https://dokki.one/pub/docs/slash-commands-blocks](https://dokki.one/pub/docs/slash-commands-blocks)

在文档里输入 `/`，从命令菜单里选一项，就能插入标题、列表、表格、图片、嵌入内容等块。这篇是菜单的完整清单，方便你按名字找到要用的那一项。

## 开始之前

- 你需要这份文档的 **可编辑** 权限，而且文档没有被锁定。
- 菜单里的名称和说明目前只有英文，没有中文版本。下面的表格列出了每一项的英文名称。

## 打开菜单并插入

1. 把光标放在要插入的位置，输入 `/`。
1. 继续输入关键词，菜单会随着输入筛选。关键词用英文，例如输入 `/table` 找到表格。
1. 用方向键选择，按 Enter 插入。
1. 不想插入时，按 Esc 关闭菜单。

![文档斜杠命令菜单](https://dokki.one/api/i/ff26a82a-bc0a-4183-b50f-055e5e4d72a1/image/resource/ff26a82a-bc0a-4183-b50f-055e5e4d72a1/148731ff-b0b0-453d-b933-d7e847b84200.png)

_输入 _`/`_ 后弹出命令菜单，依次显示 __**Send Feedback**__、__**Text**__、__**To-do List**__、__**Table**__、__**Heading 1**__ 等选项，继续输入英文关键词即可筛选。_

> **提示：** 光标在代码块里时，`/` 只是普通字符，不会弹出菜单。先离开代码块再输入。

## 菜单里有什么

菜单共有 21 项可以插入的内容，最上方还有一个 **Send Feedback**。

| 菜单项 | 插入的内容 | 也可以用这些词筛选 |
| --- | --- | --- |
| **Text** | 普通段落 | `p`、`paragraph` |
| **To-do List** | 待办列表，可以勾选 | `todo`、`task`、`list`、`check`、`checkbox` |
| **Table** | 表格，一开始是 3 行 3 列，第一行是表头 | `table` |
| **Heading 1** | 一级标题 | `title`、`big`、`large` |
| **Heading 2** | 二级标题 | `subtitle`、`medium` |
| **Heading 3** | 三级标题 | `subtitle`、`small` |
| **Bullet List** | 项目符号列表 | `unordered`、`point` |
| **Numbered List** | 编号列表 | `ordered` |
| **Quote** | 引用 | `blockquote` |
| **Code** | 代码块，可以选择语言 | `codeblock` |
| **Divider** | 分隔线 | `hr`、`rule`、`separator`、`line` |
| **Image** | 从电脑上选一张图片并上传 | `photo`、`picture`、`media` |
| **Youtube** | YouTube 视频，粘贴链接 | `video`、`youtube`、`embed` |
| **Twitter** | X 上的帖子，粘贴链接 | `twitter`、`embed` |
| **SVG** | 用 SVG 代码画的图形 | `svg`、`vector`、`graphic`、`icon` |
| **Figma** | Figma 设计文件、原型或 FigJam 白板 | `figma`、`design`、`prototype`、`figjam` |
| **GitHub** | GitHub 仓库、文件或目录 | `github`、`git`、`repo`、`gist` |
| **Google** | Google 文档、表格或幻灯片 | `google`、`docs`、`sheets`、`slides`、`drive` |
| **Embed** | 任意网址，显示为书签卡片 | `embed`、`link`、`bookmark`、`url`、`website` |
| **Dokki Content** | Dokki 里的文档、表格、表单、Artifact、文件或文件夹的实时预览 | `dokki`、`content`、`resource`、`document`、`artifact`、`file`、`folder`、`嵌入` |
| **Mind map** | 在文档旁边新建一张思维导图，并嵌入到当前位置 | `mindmap`、`mind map`、`思维导图` |

**Send Feedback** 不插入任何内容，它会在新标签页里打开 Dokki 的反馈页面。自托管的独立部署里没有这一项。

> **提示：** 分隔线也可以直接在空行输入 `---` 得到。

## 插入之后会发生什么

- **Table** 插入后，光标放进表格单元格，会出现表格专用的工具栏，里面有 **单元格颜色** 等操作。
- **Youtube**、**Twitter** 会弹出对话框，在 **链接地址** 里粘贴链接后点击 **插入**。**Twitter** 只接受 `x.com` 的链接，`twitter.com` 的链接会提示 **这不是 X 帖子的链接。**
- **Figma**、**GitHub**、**Google**、**Embed**、**SVG** 先插入一个空块，块里的输入框已经就绪：粘贴链接（SVG 则是代码）再确认。直接把 Figma、GitHub 或 Google 的链接粘贴进正文，也会自动变成对应的块。
- **Dokki Content** 先插入一个搜索框，输入至少两个字符搜索，选中结果即可。
- **Image** 会打开文件选择窗口。
- **Mind map** 会先新建一张思维导图，再嵌入到光标位置。创建失败时会提示 **无法创建思维导图，文档没有任何变动。**

各种嵌入块的细节、公式和图片的限制，见《嵌入内容和数学公式》。

## 菜单里没有的东西

菜单里没有 AI 提示项，也没有公式项，输入 `/ai` 或 `/math` 找不到任何结果。想用 AI，请选中文字后点击工具栏里的 **问 AI**。想输入公式，请见《嵌入内容和数学公式》。

## 常见问题

### 为什么输入 / 没有弹出菜单？

菜单只在你能编辑的位置出现。请确认你有 **可编辑** 权限，文档没有被锁定，光标也不在代码块里。只有评论权限时，不能插入内容。

### 为什么菜单是英文的？

菜单项的名称和说明目前只有英文版本，筛选也用英文关键词。只有 **Dokki Content** 和 **Mind map** 额外支持中文关键词。

### 菜单里的 Send Feedback 去哪了？

自托管的独立部署里不显示这一项。云端版本里它是菜单的第一项。

适用版本：v1.114.0 · 最后核对：2026-12-08

---

Published from Dokki.
