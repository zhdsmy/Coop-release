# Coop 🐤舍

简体中文 | [English](README.en.md)

非官方的 [NodeSeek](https://www.nodeseek.com) iPhone 客户端，直板 iPhone 和 iPhone Duo（折叠屏）都适配。免费，不含遥测，与 NodeSeek 官方无关。

**iOS 27 · alpha · 需自签**：[下载 IPA](https://github.com/zhdsmy/Coop-release/releases/latest) · [安装](#安装) · [漫画 · 第四期](comics/04/README.md) · [更新记录](https://github.com/zhdsmy/Coop-release/releases) · [反馈](#反馈)

![Coop：直板 iPhone 和 iPhone Duo](images/launch/hero.png)

## 安装

需要 iOS 27。还没有 TestFlight，要用你自己的证书签名后安装。

- **用签名工具订阅**：在 LCSign、SideStore 等支持 AltStore 源的工具里添加下面这个源，选 Coop 安装，以后在工具里更新。

  ```
  https://raw.githubusercontent.com/zhdsmy/Coop-release/main/Coop-source.json
  ```

- **手动安装**：从[最新的 Release](https://github.com/zhdsmy/Coop-release/releases/latest) 下载 `.ipa`，签名后安装。

从 1.1.8 或更早的版本升级前，先把没发出去的草稿另存一份：1.1.9 起草稿按账号保存，旧草稿还在本机，但不会自动填回编辑器。

这个仓库只放安装包、订阅源和说明，源代码不公开。

## 能做什么

- **看帖**：左右滑切板块，长按板块来管理；600 楼一键到底；点楼层引用就地预览，顺着往回看；边读边调字号和行距。
- **写**：回复、引用和发帖都能先预览，有格式按钮、表情和 NodeImage 传图；写一半的草稿按账号存在本机；帖子里的投票直接投。
- **消息和签到**：通知和私信都在「消息」里，点开停在那一楼；可以每天自动签到。
- **AI（可选，默认关）**：填自己的 DeepSeek 或兼容服务的 API Key，点小鸡总结帖子、追问、算剩余价值和溢价、比较首年费用、看测评图，也能问私信。可以调整回答风格，查看长对话整理出的笔记。AI 会出错，付款前自己核对。

另外还有自己导入的字体、几套 App 图标和界面图标、`coop://` 链接和检查更新。

## 直板 iPhone

![直板 iPhone：左右滑切板块、600 楼一键到底、写一半的回复下次接着写](images/launch/phone.png)

## iPhone Duo（折叠屏）

![iPhone Duo：书本、座椅、合上](images/launch/duo.png)

<details>
<summary>更多截图：合上后的外屏</summary>

<table>
<tr><td align="center" width="33%"><img src="images/features/list.png" alt="首页：左右滑动切换板块，长按板块来管理"><br><sub>首页：左右滑动切换板块，长按板块来管理</sub></td><td align="center" width="33%"><img src="images/features/thread.png" alt="帖子：表格、代码块和投票"><br><sub>帖子：表格、代码块和投票</sub></td><td align="center" width="33%"><img src="images/features/reply.png" alt="回复：引用某一楼，发之前先预览"><br><sub>回复：引用某一楼，发之前先预览</sub></td></tr>
<tr><td align="center" width="33%"><img src="images/features/compose.png" alt="发帖：格式按钮和 Coop 自己画的表情"><br><sub>发帖：格式按钮和 Coop 自己画的表情</sub></td><td align="center" width="33%"><img src="images/features/messages.png" alt="消息：回复和 @ 合在一起，未读一眼看到"><br><sub>消息：回复和 @ 合在一起，未读一眼看到</sub></td><td align="center" width="33%"><img src="images/features/search.png" alt="搜索：猜你想搜，只存在本机"><br><sub>搜索：猜你想搜，只存在本机</sub></td></tr>
<tr><td align="center" width="33%"><img src="images/features/me.png" alt="我的：签到、鸡腿和自己的主题、回复"><br><sub>我的：签到、鸡腿和自己的主题、回复</sub></td><td align="center" width="33%"><img src="images/features/icons.png" alt="App 图标：几组可换"><br><sub>App 图标：几组可换</sub></td><td align="center" width="33%"><img src="images/features/privacy.png" alt="联网：不含遥测，只发这几类请求"><br><sub>联网：不含遥测，只发这几类请求</sub></td></tr>
</table>

</details>

<img src="images/secret.png" width="49%" alt="一个问号和一只探头的小鸡">

还藏了点别的，留给你自己发现。

截图里的名字、头像和帖子都是演示数据。直板 iPhone 在模拟器上完整走查过，真机没有逐款测试。机身图片来自 Apple 的 [Apple Design Resources](https://developer.apple.com/design/resources/)，按 Apple 的许可只用来展示 Coop 的界面，请勿提取或另作他用。

## 漫画

**《我和传家宝的故事》**

一台年付 99 元的东京小鸡，我花 37.43 元收了。几个月后，有人愿意在余值上再加 297 元。换你，出吗？

- [第 01 期《再刷一页》](comics/01/README.md)
- [第 02 期《老哥，你是真有眼光》](comics/02/README.md)
- [第 03 期《我猜中了涨价，没猜中下半场》](comics/03/README.md)
- [第 04 期《临睡前，再看一眼》](comics/04/README.md)

## 隐私

- 登录在 NodeSeek 官网的登录页里完成，Coop 不读取、也不保存你的密码。
- 没有接入第三方统计或崩溃收集 SDK。
- Coop 只发这 11 类请求（App 里「关于 Coop」→「联网」有同样的清单）：
  - NodeSeek 官网：页面、接口和头像。
  - 帖子里的图片：从图片所在的网站加载，不带登录信息。
  - NodeImage：只在你连接它、上传图片时。
  - **AI 默认关闭。** 从 1.2.x 升级后，原来开着的 AI 会暂停，需要重新确认。点小鸡总结帖子时，Coop 从最新一页起补读尚未加载的回复，最多 5 页，把读到的内容发给你配置的服务商。私信只发当前会话已加载的消息。AI 需要时会收到缩小后的帖内图片，不含图片地址。
  - **对话和记忆。** 提问时可附上所选性格、这段对话的前文和补充资料。对话很长时，较早的部分会由服务商整理成笔记。开启 AI 后，自动记忆默认打开。AI 能记下你说过的长期情况，后续提问会带上允许发送的记忆。可在「设置 → AI → 我的记忆」里查看、删除或关闭。私信和临时对话不读写记忆。
  - **发送范围。** Coop 不会自动遮去内容里的个人信息。请勿发送密码、验证码或密钥。论坛登录凭据不会随请求附上。AI 服务商可能保留数据并收费。
  - AI 查帖时，Coop 用你的账号在 NodeSeek 搜索和读取公开帖。搜索词可能来自你的问题和记忆，不含私信。选读的内容会发给 AI 服务商。
  - 参考汇率：打开 AI 后，折算外币时匿名读取 Frankfurter 的每日牌价，或你填的接口，不发送帖子和金额，可以关掉。
  - 测评报告：打开「在 App 内查看测评」后，点了链接才从 NodeQuality 或 TcpQuality 加载，不带登录信息。
  - 下载字体：点了下载才发。苹果字体由系统提供，其他从 GitHub、jsDelivr 或 unpkg 下载。
  - 后台查新通知：默认关；打开后手机直接问官网，不经过别的服务器。
  - 检查更新：读 GitHub 上公开的发布源，不带账号信息，可以关掉。
  - 在网页中打开：官网页面自己加载的内容。
- AI 的 API Key 存在本机钥匙串，只发给你填的地址。Coop 在本机默认保留 7 天的对话记录，最多 200 轮，可关闭或清空。自动记忆单独管理。
- 浏览记录、草稿和「猜你想搜」用到的词都只存在本机。崩溃记录由 iOS 交给 Coop，也只存在本机；摇一摇反馈只生成文件，发不发、发给谁由你决定。

## 反馈

- 在 NodeSeek 的[发布帖](https://www.nodeseek.com/post-1122858-1)回帖，或者站内私信我。
- [GitHub Issues](https://github.com/zhdsmy/Coop-release/issues)：Issues 是公开的，别贴 Cookie 和密码。
- 给 Coop 反馈过问题或提过建议的，都是「永久体验官」：反馈优先回复，新功能先请你试。

觉得好用就点颗 ⭐。超过 **100 Stars** 就发 TestFlight 版，也会争取上架 App Store。

## 许可

用到的第三方软件的许可，见每个 Release 附带的 `NOTICE`。
