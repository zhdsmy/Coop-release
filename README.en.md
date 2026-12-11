# Coop 🐤舍

[简体中文](README.md) | English

An unofficial [NodeSeek](https://www.nodeseek.com) client for iPhone, specially adapted for the iPhone Duo foldable. It runs on other iPhones too, but has not been thoroughly tested on them. It is not affiliated with NodeSeek.

![Unfolded: the list on the left, the thread on the right](images/duo-flat.png)

> This is 1.0.0 alpha: the main features work, but it is still being tested and you may run into problems.

This repository holds release files only. The source code is not public.

The app is in Simplified Chinese for now.

## Features

- **Specially adapted for the iPhone Duo**: on the inner screen the list sits on the left and the thread on the right; close the phone and carry on reading on the outer screen. Half open and held sideways (book), the list and the thread take half each; stood upright (chair), the thread is on top and the list below.
- **Boards and lists**: swipe left or right on the list to change boards, and long-press a board to manage them. Come back after a while and the list catches up by itself.
- **Threads and replies**: reply, quote a floor, and preview before sending; unfinished drafts are kept on the device. Vote in polls inside threads, and start a poll when you post or reply.
- **Posting**: Coop's own editor, with formatting buttons, stickers, image upload through NodeImage, and a preview.
- **Messages**: notifications and private messages are together under 消息 (Messages), and open at the floor they're about. While Coop is open, new messages slide in as a banner at the top; checking for new notifications in the background can be turned on too.
- **Search**: search threads and members. 猜你想搜 (search suggestions) guesses from the threads you've read, and stays on your device.
- **Check-in**: check in under 我的 (Me), or let Coop check in automatically once a day.
- **Stickers and icons**: a sticker set drawn for Coop, many of them animated; three groups of app icons and five styles of interface icons.
- **coop:// links**: replace the `https` at the start of a NodeSeek address with `coop`, and open it from Safari, Notes or Shortcuts to go straight to Coop.
- **Update check**: Coop tells you when a new version is out.

## Screenshots

<p>
<img src="images/duo-book.png" width="49%" alt="Book: half open and held sideways, the list and the thread take half each">
<img src="images/duo-chair.png" width="49%" alt="Chair: half open and stood upright, the thread on top and the list below">
</p>

Left, book: half open and held sideways, the list and the thread take half each. Right, chair: half open and stood upright, the thread on top and the list below.

<p>
<img src="images/duo-closed.png" width="49%" alt="Closed: the list and a thread on the outer screen">
<img src="images/secret.png" width="49%" alt="A question mark and a chick peeking out">
</p>

Left, closed: carry on with the list or a thread on the outer screen. Right: there is something else in there, left for you to find.

### Screens

Taken on the outer screen of a closed Duo.

<table>
<tr><td align="center" width="33%"><img src="images/features/list.png" alt="Home: swipe between boards, long-press one to manage them"><br><sub>Home: swipe between boards, long-press one to manage them</sub></td><td align="center" width="33%"><img src="images/features/thread.png" alt="Threads: tables, code blocks and polls"><br><sub>Threads: tables, code blocks and polls</sub></td><td align="center" width="33%"><img src="images/features/reply.png" alt="Replies: quote a floor and preview before you send"><br><sub>Replies: quote a floor and preview before you send</sub></td></tr>
<tr><td align="center" width="33%"><img src="images/features/compose.png" alt="New posts: formatting buttons and Coop's own stickers"><br><sub>New posts: formatting buttons and Coop's own stickers</sub></td><td align="center" width="33%"><img src="images/features/messages.png" alt="Messages: replies and mentions together, unread ones marked"><br><sub>Messages: replies and mentions together, unread ones marked</sub></td><td align="center" width="33%"><img src="images/features/search.png" alt="Search: suggestions kept on your phone"><br><sub>Search: suggestions kept on your phone</sub></td></tr>
<tr><td align="center" width="33%"><img src="images/features/me.png" alt="Me: check in, coins, your posts and replies"><br><sub>Me: check in, coins, your posts and replies</sub></td><td align="center" width="33%"><img src="images/features/icons.png" alt="App icons: several sets to choose from"><br><sub>App icons: several sets to choose from</sub></td><td align="center" width="33%"><img src="images/features/privacy.png" alt="Network: no telemetry, only these requests"><br><sub>Network: no telemetry, only these requests</sub></td></tr>
</table>

Names, avatars and posts in the screenshots are demo data. The device frames come from Apple's [Apple Design Resources](https://developer.apple.com/design/resources/) and, under Apple's license, are used only to show Coop's interface. Please do not extract them or use them for anything else.

## Install

Coop needs iOS 27. Each [release](https://github.com/zhdsmy/Coop-release/releases) comes with an unsigned IPA; sign it with your own certificate and install it.

Add this source to LCSign, SideStore or another tool that reads AltStore sources to get updates:

```
https://raw.githubusercontent.com/zhdsmy/Coop-release/main/Coop-source.json
```

## Privacy

- You sign in on NodeSeek's own sign-in page. Coop never reads or stores your password.
- Your reading history, drafts and the words behind 猜你想搜 stay on your device.
- There is no third-party analytics or crash-reporting SDK. iOS hands crash reports to Coop, and they stay on your device; shake-to-report only makes files, and whether to send them, and to whom, is up to you.
- Coop connects only to NodeSeek, the sites that host the pictures in threads, NodeImage when you upload a picture, and GitHub when it checks for updates.

## Licenses

The licenses of the third-party software Coop uses are in the `NOTICE` file attached to each release.
