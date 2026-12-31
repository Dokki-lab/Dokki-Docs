---
title: "用 Microsoft Entra ID 同步员工和部门"
canonical: "https://dokki.one/pub/docs/%E7%94%A8-microsoft-entra-id-%E5%90%8C%E6%AD%A5%E5%91%98%E5%B7%A5%E5%92%8C%E9%83%A8%E9%97%A8"
source_url: "https://dokki.one/pub/docs/%E7%94%A8-microsoft-entra-id-%E5%90%8C%E6%AD%A5%E5%91%98%E5%B7%A5%E5%92%8C%E9%83%A8%E9%97%A8"
updated_at: "2026-12-26T17:44:01.914282+00:00"
generated_by: Dokki
---

# 用 Microsoft Entra ID 同步员工和部门

把 Microsoft Entra ID 接到 Dokki 后，员工名单、部门、职务和主管只需在 Entra 维护，Dokki 会自动跟上。员工在 Entra 被停用，Dokki 收到后几秒内就会挡住他的登录。 同步不会给任何人文件或工作区权限。需要按群组分配工作区权限时，另见《用 SCIM 同步成员和群组》。 开始之前 你是 Dokki 组织的所有者。所有者在 成员 页显示为 超级管理员 ，只有

Canonical source: [https://dokki.one/pub/docs/%E7%94%A8-microsoft-entra-id-%E5%90%8C%E6%AD%A5%E5%91%98%E5%B7%A5%E5%92%8C%E9%83%A8%E9%97%A8](https://dokki.one/pub/docs/%E7%94%A8-microsoft-entra-id-%E5%90%8C%E6%AD%A5%E5%91%98%E5%B7%A5%E5%92%8C%E9%83%A8%E9%97%A8)

把 Microsoft Entra ID 接到 Dokki 后，员工名单、部门、职务和主管只需在 Entra 维护，Dokki 会自动跟上。员工在 Entra 被停用，Dokki 收到后几秒内就会挡住他的登录。

同步不会给任何人文件或工作区权限。需要按群组分配工作区权限时，另见《用 SCIM 同步成员和群组》。

## 开始之前

- 你是 Dokki 组织的所有者。所有者在 **成员** 页显示为 **超级管理员**，只有他可以设置同步。
- 你在 Microsoft Entra ID 中至少有应用程序管理员（Application Administrator）角色。
- 公司登录已经接好，员工能用它进入 Dokki。必须是连接 Microsoft Entra ID 的 SAML 连接，并且已启用；OIDC 连接不能用。做法见《配置企业单点登录》。
- 员工邮箱的域名已在 Dokki 验证，并勾选在这条 SSO 连接上。其他域名的员工不会被加入。
- 私有化部署需要 0.1.0-rc.42 或更新版本。
- 微软的云端能连到你的 Dokki 网址。防火墙要放行 `/scim/v2/` 开头的路径，网站要支持 TLS 1.2，并使用受信任机构签发的证书。

> **提示：** 防火墙只能按 IP 放行时，使用微软公布的 [IP 范围](https://www.microsoft.com/download/details.aspx?id=56519)，选其中 `AzureActiveDirectory` 标签下的地址。

### 三个值要相同

Dokki 用名单里的 userName，去对应员工登录时送来的标识符。两边不一样，员工在名单上也登录不进来。下面三个值都用员工的邮箱，也就是 Entra 的 mail 字段：

| 哪个值 | Entra 的默认值 | 要改成 | 在 Entra 的哪里改 |
| --- | --- | --- | --- |
| 登录时送来的标识符 | `user.userprincipalname` | `user.mail` | 应用的 **单一登录（Single sign-on）** → **属性和声明（Attributes & Claims）** → **唯一用户标识符（Unique User Identifier）** |
| 同步的 userName | `userPrincipalName` | `mail` | 应用的 **预配（Provisioning）** → **属性映射（Attribute mapping）**，步骤见下文 |
| 员工的邮箱 | 空白或已填写 | 公司邮箱 | 用户资料的 **电子邮件（Email）** |

> **注意：** 已经有同事在用公司登录时，先确认登录送来的是不是邮箱。不是的话，先联系 Dokki 再改。Dokki 按这个值认人，中途换掉会对不上已有的账号。

## 在 Dokki 创建同步连接

1. 点击头像，在菜单中选择 **管理后台**，再点击 **登录与身份**。
2. 在 **同步公司名单（SCIM）** 中点击 **添加同步连接**。
3. 填写 **连接名称**，例如 Acme employees。
4. 在 **公司使用的账号系统** 中选择 Microsoft Entra ID，点击 **创建连接**。
5. 在连接卡片上点击 **生成密钥**，再点击 **复制密钥**。先把它存进公司的密码管理器。
6. 点击 **我已保存密钥**。
7. 点击 **启用**，状态从 **测试中** 变为 **已启用**。

> **注意：** 先启用，再到 Entra 推送。连接还在 **测试中** 时，Dokki 会拒收名单。启用后不会直接创建账号，收到的名单会先给你看。

密钥只显示一次，有效期 365 天。到期前点击 **更换密钥**，把新密钥填回 Entra，再作废旧的。

## 在 Entra 填写连接信息

1. 登录 [Microsoft Entra 管理中心](https://entra.microsoft.com)，进入 **Entra ID** → **企业应用（Enterprise apps）** → **所有应用程序（All applications）**。
2. 打开配置 Dokki 公司登录时创建的那个应用。
3. 在左侧点击 **预配（Provisioning）**，再点击 **新建配置（New configuration）**。
4. 按下表填写：

| Entra 中的设置 | 填写内容 |
| --- | --- |
| **租户 URL（Tenant URL）** | Dokki 连接卡片上的 **名单接收地址（租户 URL／Tenant URL）** |
| **机密令牌（Secret token）** | 刚才保存的 **密钥（Secret Token）** |

5. 点击 **测试连接（Test connection）**。结果显示在页面右上角的通知里，点击铃铛图标查看。
6. 测试成功后，点击 **创建（Create）**。没有点击就离开页面，填好的内容会清空。

![Entra 的连接设置](https://dokki.one/api/i/8cbb8bec-3ba0-41d5-a994-3cbf90e79084/files/b2db3add-2200-410f-bfba-6e82565ad81d/08c86037-fa33-43c4-a2fb-a95bf61221d7.png)

*创建后的连接页（Connectivity），图为英文界面。看右边三处：租户 URL（Tenant URL）、机密令牌（Secret token）和测试连接（Test connection）。*

### 设置属性映射

1. 在预配页面左侧点击 **属性映射（Attribute mapping）**，选择 **用户（Users）**。
2. 点击 userName 那一行的铅笔图标，把来源改成 `mail`。再对照下表，确认其他几项都在：

| Entra 的字段 | 送到 Dokki 的字段 | 要做什么 |
| --- | --- | --- |
| `mail` | `userName` | 默认是 `userPrincipalName`，改成 `mail` |
| `mailNickname` | `externalId` | 保持默认，每个人都要有值 |
| `mail` | `emails[type eq "work"].value` | 保持默认，每个人都要有值 |
| `department`（部门） | `…enterprise:2.0:User:department` | 保持默认 |
| `jobTitle`（职务） | `title` | 保持默认 |
| `manager`（主管） | `…enterprise:2.0:User:manager` | 保持默认 |
| 默认的表达式 | `active` | 保持默认，停用和恢复靠它 |

部门和主管的字段名很长，表中的 `…` 代表 `urn:ietf:params:scim:schemas:extension:`。Entra 的列表也会省略后半段，见下图。

3. 点击 **保存（Save）**，并在弹出的提示中确认。

![Entra 的属性映射](https://dokki.one/api/i/8cbb8bec-3ba0-41d5-a994-3cbf90e79084/files/b2db3add-2200-410f-bfba-6e82565ad81d/a7bb003d-6346-4435-82dd-a26e4d68711c.png)

*改好后的属性映射（Attribute mapping），图为英文界面。看第一行：userName 的来源是 mail，其余各行都是默认值。*

### 分配要同步的员工

1. 在预配页面左侧点击 **用户和组（Users and groups）**，再点击 **添加用户/组（Add user/group）**。
2. 选择要同步的员工，点击 **选择（Select）**，再点击 **分配（Assign）**。主管本人也要分配。
3. 在预配页面左侧点击 **范围筛选器（Scoping filters）**，确认 **按分配范围（Scope by assignment）** 是 **所选用户和组（Selected users and groups）**。

没有分配的员工不会同步。分配整个群组需要 Microsoft Entra ID P1 或 P2，而且只包含直接成员，不包含嵌套群组里的人。

## 先推送 1–3 个人

1. 在预配页面左侧点击 **按需预配（Provision on demand）**。
2. 搜索一位员工，点击 **预配（Provision）**。一次推送一位，通常 30 秒内完成。
3. 换下一位，重复上一步。有主管的员工，先推送主管，再推送他本人。

![按需预配的结果](https://dokki.one/api/i/8cbb8bec-3ba0-41d5-a994-3cbf90e79084/files/b2db3add-2200-410f-bfba-6e82565ad81d/e3d89dbc-7ef8-42b3-b470-728ac4756d36.png)

*按需预配（Provision on demand）的结果，图为英文界面。看四个步骤：都显示成功（Success），这位员工就推送好了。*

提示员工还没有分配给应用时，等几分钟再推送。Entra 的分配需要一点时间才生效。

## 在 Dokki 加入成员

1. 回到 Dokki 的连接卡片，核对 **已收到** 和 **会新增** 的人数。
2. 确认 **登录方式** 是员工要用的那条 SSO 连接。组织只有一条时会自动填入。
3. 点击 **先加入一位试登录**，在 **从名单挑一位** 中选择一位同事，点击 **加入这一位**。这时只创建他一个人的账号，占用 1 个席位。
4. 请他在 Dokki 登录页输入公司邮箱，点击 **使用企业 SSO 继续**，完成微软的登录。
5. 他登录成功后，点击 **加入其余的人**。

已经有人用这条 SSO 连接登录过，而且核对一致时，不用试登录，直接点击 **加入成员**。

试登录之前，先告诉这位同事：

- 微软第一次登录时可能要求改密码，并绑定手机验证。请先准备好手机。
- 微软登录页要填用户主体名称（User principal name）。它不一定等于邮箱，请先在 Entra 查好告诉他。
- 绑定手机花太久，这次登录会过期。回到 Dokki 登录页，再登录一次即可。

![同步连接卡片](https://dokki.one/api/i/8cbb8bec-3ba0-41d5-a994-3cbf90e79084/files/b2db3add-2200-410f-bfba-6e82565ad81d/d0b43bd0-fc62-4f41-82a3-3a58c4563a55.png)

*全部加入后的连接卡片，图为英文界面。中间是已收到（Received）、会新增（To be added）和已在组织中（Already members）的人数，下面是登录方式（Sign-in method）和两个开关：之后新来的人自动加入（Add new people automatically from now on），部门、职务、主管跟着 Entra 更新（Departments, positions and managers follow Entra）。*

全部加入后，**之后新来的人自动加入** 会打开。名单上有新的人时，席位足够就直接成为成员；不够就留在名单上。想每次自己确认，就把它关闭。

还没登录过的人，在 **成员** 页标示为 **尚未登录**。

## 让部门、职务、主管跟着 Entra

1. 在连接卡片上打开 **部门、职务、主管跟着 Entra 更新**。
2. 在确认框中，核对会创建几个部门、几个人会排进部门。已有的同名部门会直接接着用。
3. 数字没有问题时，点击 **开启**。

想看结果，打开 **组织架构** 的 **名单**。右上角显示上次同步的时间。

![组织架构名单](https://dokki.one/api/i/8cbb8bec-3ba0-41d5-a994-3cbf90e79084/files/b2db3add-2200-410f-bfba-6e82565ad81d/9a54c9b7-6c00-4b53-9ea6-17338d61f8d4.png)

*组织架构的名单（List），图为英文界面。前三位的部门（Department）、职务（Position）和直属主管（Manager）由 Entra 同步而来；没有从 Entra 同步的人显示未分配（Not assigned）。*

开启后，这些人的部门、职务和主管只能在 Entra 改。在 **组织架构** 中打开 **编辑任职**，**部门**、**职务** 和 **直属主管** 是灰色的，**职级** 仍然可以改。

![编辑任职](https://dokki.one/api/i/8cbb8bec-3ba0-41d5-a994-3cbf90e79084/files/b2db3add-2200-410f-bfba-6e82565ad81d/8fd84702-bde5-4d68-9078-dedebda2f792.png)

*编辑任职（Edit assignment），图为英文界面。部门（Department）、职务（Position）和直属主管（Manager）是灰色的，职级（Level）可以改。*

关闭这个开关后，组织架构停在当时的样子，这几项可以手动改。员工的加入和停用照旧。

## 开始定期预配

定期预配默认是暂停的。前面推送的几个人都正确后，再开始。

> **注意：** **之后新来的人自动加入** 打开时，新送来的人会直接成为成员，并占用席位。想先看完整名单，请先关闭它。

1. 在 Entra 中回到这个应用的 **预配（Provisioning）** → **概述（Overview）**。
2. 点击 **启动预配（Start provisioning）**。

![预配的概述页](https://dokki.one/api/i/8cbb8bec-3ba0-41d5-a994-3cbf90e79084/files/b2db3add-2200-410f-bfba-6e82565ad81d/db8c6a82-296e-46bc-a301-d2f66e65eaeb.png)

*启动后的概述页（Overview），图为英文界面。看上方一排按钮：启动预配（Start provisioning）变成灰色，旁边是暂停预配（Pause provisioning）和重启预配（Restart provisioning）。*

启动后不用再操作，等 Entra 送出下一轮变动即可。Entra 每 40 分钟一轮；第一轮要处理所有已分配的人，时间更长。

## 之后会自动发生什么

Entra 把变动送到 Dokki 后，停用在几秒内生效，部门、职务和主管通常在 5 分钟内更新。

| Entra 里的变动 | Dokki 里的结果 |
| --- | --- |
| 改了员工的部门或职务 | 自动更新，原来的任职留在历史里 |
| 一个部门的人都搬走了 | 这个部门自动封存。以后有人搬回来，会恢复原来的部门，不会多出一个同名部门 |
| 停用员工 | 他的成员身份停用，登录中的设备全部退出，不能再登录 |
| 恢复员工 | 他的成员身份恢复，可以再用公司登录。组织架构里最多 5 分钟显示 **未分配**，之后自动回到部门 |
| 名单里有组织所有者 | 永远不会接管。他的账号、角色和登录都不变 |

## 常见问题

### 推送被拒绝，名单一直是空的？

先看 Dokki 里的连接状态。还是 **测试中** 时，点击 **启用**，再推送一次。

已经启用却仍被拒绝时，检查这位员工的 `mail` 和 `mailNickname` 有没有值，`mail` 是不是完整的邮箱地址。

### 名单收到了，人却没有加入？

收到名单不等于加入，需要你点击 **加入成员**。已经点击过，仍有人没加入时，点击 **查看是哪几位、为什么**，或看 **需要处理**：

| 原因 | 怎么做 |
| --- | --- |
| 邮箱不在已验证的域名内 | 在 Entra 改正邮箱，或把他移出名单 |
| 现有账号还在用密码登录 | 先用 **迁移账户** 转到公司登录。他登录一次后，在 **尚未关联账号的人** 中点击 **确认是同一个人** |
| 席位不够 | 加购席位后，再点击 **加入成员** |

### 主管是空的？

主管本人也要分配给这个应用，并且先进入名单。用按需预配时，先推送主管，再推送下属。

定期预配已经开始，之后才分配主管时，要在 Entra 中 **重启预配（Restart provisioning）**，主管才会补上。Entra 里没有填写主管的员工，在 Dokki 里也是空的。

### 登录做到一半，提示已过期？

回到 Dokki 登录页，再登录一次即可。绑定手机验证花的时间太久就会这样，不影响账号。

### 试登录后，提示标识符对不上？

登录送来的值，和名单里的 userName 不一样。按“三个值要相同”检查 Entra 的两处设置，改好后请他再登录一次。只影响他一个人，其余的人还没有创建账号。

适用版本：私有化部署 0.1.0-rc.42 或更新版本 · 最后核对：2026-12-26

---

Published from Dokki.
