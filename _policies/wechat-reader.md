---
title: Reeead Privacy Policy
extension_name: Reeead
layout: policy
permalink: /wechat-reader/
last_updated: 2026-12-21
---

# Reeead Privacy Policy | 隐私政策

## English

Reeead is a browser extension for reading and annotating web articles. This policy explains what Reeead stores, what it sends to other services, and how you can control those features. It describes Reeead version 1.2.0.

### Reading and local storage

Reeead reads articles in the browser to display the outline, track your reading position, and let you highlight text and take notes. Your highlights, notes, favorites, reading history, reading position, and settings are stored locally in your browser. Saved credentials and export settings are also stored locally and used for the services you configure, as described below. Reading and annotating do not require a Reeead or AI account.

### AI summaries and highlights

When you request an AI summary, or open an article with AI highlights enabled, Reeead sends the article title and the text needed for the feature to your configured model service. That service is TokenDance (tokendance.space) if you use its sign-in, the provider whose key you configured, or a custom endpoint you set. The request uses your API key for authentication. The receiving service processes the request under its own terms and privacy policy.

If you choose TokenDance sign-in, Reeead opens the TokenDance sign-in page and exchanges a one-time authorization code for an API key. Reeead stores the key locally and uses it with TokenDance for AI requests, model listings, and balance checks. Signing out removes the saved key from Reeead; it does not revoke the key at the provider.

### Saving and exporting articles

Reeead only uses the destinations you enable and configure. Saving happens when you choose a destination or, if you separately turn on automatic saving when favoriting, when you favorite an article.

- **Obsidian:** Reeead passes a Markdown note with the selected export content to the Obsidian app on your device. Any vault sync is controlled by your Obsidian setup.
- **Feishu / Lark cloud documents:** Reeead uses the app credentials you provide to create a document in your configured folder. It uploads the selected Markdown, which can include article text, highlights, and notes, depending on your export settings.
- **Feishu / Lark group bot:** Reeead sends a message card to the webhook you configured. It includes the article title and source link and may include highlights, notes, or a short excerpt. People in the destination group may be able to see the card. Feishu/Lark’s terms and your organization’s settings govern what happens to content after delivery.

You can also download Markdown files and supported article videos to your device.

### Your choices

You can turn off AI highlights or export destinations in Settings and delete individual highlights and notes in Reeead. Removing the extension clears its local extension data; it does not remove exported copies or data already processed by an external service. We do not sell user data or use it for advertising, credit decisions, or lending.

For privacy questions, contact Reeead through the Support section of the [Chrome Web Store listing](https://chromewebstore.google.com/detail/reeead-ai-summarizer-high/bmckmacocbhmilhppiijfmjefdpiocfe). Do not include API keys, credentials, or private article text in a public support post.

## 简体中文

Reeead 是一款用于阅读和标注网页文章的浏览器扩展。本政策说明 Reeead 会保存哪些数据、何时向其他服务发送内容，以及你如何控制这些功能。本政策适用于 Reeead 1.2.0。

### 阅读与本地存储

Reeead 在浏览器中读取文章，用于显示目录、记录阅读位置，以及支持划线和记笔记。划线、笔记、收藏、阅读历史、阅读位置和设置保存在浏览器本地。凭证和导出设置也保存在本地，仅用于下文所述的已配置服务。阅读和标注不需要 Reeead 或 AI 账号。

### AI 摘要和重点高亮

当你生成 AI 摘要，或在开启 AI 重点高亮后打开文章时，Reeead 会将文章标题及功能所需的正文发送给你配置的模型服务。接收方是登录后使用的 TokenDance（tokendance.space）、你配置了密钥的服务商，或你设置的自定义接口。请求会使用你的 API Key 进行身份验证。接收方按其自身的条款和隐私政策处理请求。

如果你选择登录 TokenDance，Reeead 会打开 TokenDance 的登录页，并用一次性授权码换取 API Key。这把密钥保存在浏览器本地，用于向 TokenDance 发起 AI 请求、获取模型列表和查询余额。退出登录会删除 Reeead 中保存的密钥，但不会撤销服务商处的密钥。

### 保存和导出文章

Reeead 只使用你开启并配置的导出目标。你可以手动选择保存目标，也可以单独开启「收藏时自动保存」，让收藏操作触发保存。

- **Obsidian：** Reeead 把所选导出内容整理成 Markdown 笔记，交给你设备上的 Obsidian 应用。笔记库是否同步由你的 Obsidian 设置决定。
- **飞书 / Lark 云文档：** Reeead 使用你提供的应用凭证，在你配置的文件夹中创建云文档，并上传所选的 Markdown 内容。根据导出设置，内容可能包括文章正文、划线和笔记。
- **飞书 / Lark 群机器人：** Reeead 向你配置的 Webhook 发送消息卡片，其中包含文章标题和来源链接，也可能包含划线、笔记或简短摘录。目标群组的成员可能看到卡片。内容送达后，如何处理取决于飞书 / Lark 的条款和你所在组织的设置。

你也可以将 Markdown 文件和扩展支持下载的文章视频保存到设备。

### 你的选择

你可以在设置中关闭 AI 重点高亮或停用导出目标，也可以在 Reeead 中删除单条划线和笔记。卸载扩展会清除扩展的本地数据，但不会删除已经导出的副本或外部服务已处理的数据。我们不出售用户数据，也不将其用于广告、信用评估或借贷。

如有隐私相关问题，请通过 [Chrome 应用商店中的 Reeead 页面](https://chromewebstore.google.com/detail/reeead-ai-summarizer-high/bmckmacocbhmilhppiijfmjefdpiocfe)的支持区联系。请勿在公开留言中填写 API Key、凭证或非公开文章内容。
