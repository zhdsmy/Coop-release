# Coop 🐤舍

简体中文 | [English](README.en.md)

非官方的 [NodeSeek](https://www.nodeseek.com) iPhone 客户端，特别为 iPhone Duo（折叠屏）适配。其他 iPhone 也能用，但没有严格测试。与 NodeSeek 官方无关。

![展开：内屏左边列表、右边帖子](images/duo-flat.png)

> 现在是 1.0.0 alpha：主要功能都能用，但还在测试，可能会遇到问题。

这个仓库只放发布文件，源代码不公开。

## 功能

- **特别为 iPhone Duo 适配**：内屏左边列表、右边帖子，合上后在外屏接着看；半开横着拿是书本，列表和帖子各占一半；竖着立起来是座椅，帖子在上、列表在下。
- **板块和列表**：在列表上左右滑动切换板块，长按板块来管理；离开一阵再回来，列表自己更新到最新。
- **帖子和回复**：回复、引用某一楼、发出去之前先预览，写了一半的草稿存在本机；帖子里的投票可以直接投，发帖和回复时也能发起投票。
- **发帖**：Coop 自己的编辑页，有格式按钮、表情、NodeImage 图片上传和预览。
- **消息**：通知和私信都在「消息」里，点开停在那一楼；开着 Coop 时，新消息从顶部弹出横幅，也可以打开后台查新通知。
- **搜索**：搜帖子和用户；「猜你想搜」按你看过的帖子猜你想搜什么，只存在本机。
- **签到**：在「我的」里签到，也可以设成每天自动签到。
- **表情和图标**：一套 Coop 自己画的表情，不少会动；App 图标有简约、字符、漫画三组，界面图标有五种风格。
- **coop:// 链接**：把官网地址开头的 `https` 换成 `coop`，在 Safari、备忘录或快捷指令里打开，直接进 Coop。
- **检查更新**：有新版本时提醒你。

## 截图

<p>
<img src="images/duo-book.png" width="49%" alt="书本：半开横着拿，列表和帖子各占一半">
<img src="images/duo-chair.png" width="49%" alt="座椅：半开竖着立起来，帖子在上、列表在下">
</p>

左边是书本：半开横着拿，列表和帖子各占一半。右边是座椅：半开竖着立起来，帖子在上、列表在下。

<p>
<img src="images/duo-closed.png" width="49%" alt="合上：在外屏接着看列表和帖子">
<img src="images/secret.png" width="49%" alt="一个问号和一只探头的小鸡">
</p>

左边是合上：在外屏接着看列表和帖子。右边嘛，还藏了点别的，留给你自己发现。

### 各页

合上后在外屏上截的。

<table>
<tr><td align="center" width="33%"><img src="images/features/list.png" alt="首页：左右滑动切换板块，长按板块来管理"><br><sub>首页：左右滑动切换板块，长按板块来管理</sub></td><td align="center" width="33%"><img src="images/features/thread.png" alt="帖子：表格、代码块和投票"><br><sub>帖子：表格、代码块和投票</sub></td><td align="center" width="33%"><img src="images/features/reply.png" alt="回复：引用某一楼，发之前先预览"><br><sub>回复：引用某一楼，发之前先预览</sub></td></tr>
<tr><td align="center" width="33%"><img src="images/features/compose.png" alt="发帖：格式按钮和 Coop 自己画的表情"><br><sub>发帖：格式按钮和 Coop 自己画的表情</sub></td><td align="center" width="33%"><img src="images/features/messages.png" alt="消息：回复和 @ 合在一起，未读一眼看到"><br><sub>消息：回复和 @ 合在一起，未读一眼看到</sub></td><td align="center" width="33%"><img src="images/features/search.png" alt="搜索：猜你想搜，只存在本机"><br><sub>搜索：猜你想搜，只存在本机</sub></td></tr>
<tr><td align="center" width="33%"><img src="images/features/me.png" alt="我的：签到、鸡腿和自己的主题、回复"><br><sub>我的：签到、鸡腿和自己的主题、回复</sub></td><td align="center" width="33%"><img src="images/features/icons.png" alt="App 图标：几组可换"><br><sub>App 图标：几组可换</sub></td><td align="center" width="33%"><img src="images/features/privacy.png" alt="联网：不含遥测，只发这几类请求"><br><sub>联网：不含遥测，只发这几类请求</sub></td></tr>
</table>

截图里的名字、头像和帖子都是演示数据。机身图片来自 Apple 的 [Apple Design Resources](https://developer.apple.com/design/resources/)，按 Apple 的许可只用来展示 Coop 的界面，请勿提取或另作他用。

## 安装

需要 iOS 27。每个 [Release](https://github.com/zhdsmy/Coop-release/releases) 都附带未签名的 IPA，用你自己的证书签名后安装。

在 LCSign、SideStore 等支持 AltStore 源的工具里添加下面这个源，就能收到更新：

```
https://raw.githubusercontent.com/zhdsmy/Coop-release/main/Coop-source.json
```

## 隐私

- 登录在 NodeSeek 官网的登录页里完成，Coop 不读取、也不保存你的密码。
- 浏览记录、草稿和「猜你想搜」用到的词都只存在本机。
- 没有接入第三方统计或崩溃收集 SDK。崩溃记录由 iOS 交给 Coop，只存在本机；摇一摇反馈只生成文件，发不发、发给谁由你决定。
- Coop 只连接 NodeSeek、帖子里图片所在的网站、你上传图片时用的 NodeImage，以及检查更新时的 GitHub。

## 许可

用到的第三方软件的许可，见每个 Release 附带的 `NOTICE`。
