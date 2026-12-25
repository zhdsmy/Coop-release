# Coop 🐤舍

[简体中文](README.md) | English

An unofficial [NodeSeek](https://www.nodeseek.com) client for iPhone, made for both regular iPhones and the iPhone Duo foldable. Free, no telemetry, not affiliated with NodeSeek. The app is in Simplified Chinese for now.

**iOS 27 · alpha · sign it yourself**: [Download the IPA](https://github.com/zhdsmy/Coop-release/releases/latest) · [Install](#install) · [Comic · No. 04 (in Chinese)](comics/04/README.md) · [Release notes](https://github.com/zhdsmy/Coop-release/releases) · [Feedback](#feedback)

![Coop on a regular iPhone and on the iPhone Duo](images/launch/en/hero.png)

## Install

Coop needs iOS 27. There is no TestFlight yet, so you sign it with your own certificate and install it.

- **Subscribe in a signing tool**: add this source to LCSign, SideStore or another tool that reads AltStore sources, install Coop from it, and update it there later.

  ```
  https://raw.githubusercontent.com/zhdsmy/Coop-release/main/Coop-source.json
  ```

- **Install by hand**: download the `.ipa` from the [latest release](https://github.com/zhdsmy/Coop-release/releases/latest), sign it and install it.

Upgrading from 1.1.8 or earlier? Save any unsent drafts somewhere else first: from 1.1.9 drafts are kept per account, and older drafts stay on the device but are not filled back into the editor.

This repository holds only the releases, the update source and these notes. The source code is private.

## What it does

- **Reading**: swipe to switch boards and long-press one to manage them; jump to the last of 600 replies in one tap; tap a floor reference to preview it in place and keep following the quotes back; adjust text size and line spacing as you read.
- **Writing**: preview replies, quotes and new posts before sending, with formatting buttons, stickers and image upload through NodeImage; half-written drafts are kept on the device per account; vote in polls right inside threads.
- **Messages and check-in**: notifications and private messages are together under 消息 (Messages) and open at the floor they're about; Coop can check in for you once a day.
- **AI (optional, off by default)**: add your own API key for DeepSeek or a compatible service, then tap the chick to sum up a thread, ask follow-ups, work out remaining value and premium, or read test screenshots. It also works on private messages. Answers cite floors, and a tap takes you there. AI makes mistakes, so check before you pay.

There are also your own imported fonts, several sets of app icons and interface icons, `coop://` links and an update check.

## On a regular iPhone

![Regular iPhone: swipe to switch boards, jump to the last of 600 replies, half-written replies wait for you](images/launch/en/phone.png)

## On the iPhone Duo (foldable)

![iPhone Duo: book, chair and closed](images/launch/en/duo.png)

<details>
<summary>More screenshots: the outer screen when closed</summary>

<table>
<tr><td align="center" width="33%"><img src="images/features/list.png" alt="Home: swipe to switch boards, long-press a board to manage them"><br><sub>Home: swipe to switch boards, long-press a board to manage them</sub></td><td align="center" width="33%"><img src="images/features/thread.png" alt="Thread: tables, code blocks and a poll"><br><sub>Thread: tables, code blocks and a poll</sub></td><td align="center" width="33%"><img src="images/features/reply.png" alt="Reply: quote a floor and preview before sending"><br><sub>Reply: quote a floor and preview before sending</sub></td></tr>
<tr><td align="center" width="33%"><img src="images/features/compose.png" alt="New post: formatting buttons and stickers drawn for Coop"><br><sub>New post: formatting buttons and stickers drawn for Coop</sub></td><td align="center" width="33%"><img src="images/features/messages.png" alt="Messages: replies and mentions together, unread at a glance"><br><sub>Messages: replies and mentions together, unread at a glance</sub></td><td align="center" width="33%"><img src="images/features/search.png" alt="Search: suggestions that stay on your device"><br><sub>Search: suggestions that stay on your device</sub></td></tr>
<tr><td align="center" width="33%"><img src="images/features/me.png" alt="Me: check-in, drumsticks and your own threads and replies"><br><sub>Me: check-in, drumsticks and your own threads and replies</sub></td><td align="center" width="33%"><img src="images/features/icons.png" alt="App icons: several sets to choose from"><br><sub>App icons: several sets to choose from</sub></td><td align="center" width="33%"><img src="images/features/privacy.png" alt="Connections: no telemetry, only these kinds of requests"><br><sub>Connections: no telemetry, only these kinds of requests</sub></td></tr>
</table>

</details>

<img src="images/secret.png" width="49%" alt="A question mark and a chick peeking out">

There's something else tucked away too. We'll leave that for you to find.

Names, avatars and posts in the screenshots are demo data. Coop has been walked through in full on the simulator for regular iPhones, but not tested on every model. The device frames come from Apple's [Apple Design Resources](https://developer.apple.com/design/resources/) and, under Apple's license, are used only to show Coop's interface. Please do not extract them or use them for anything else.

## Comics

**My “Heirloom” VPS** · A comic series in Chinese

I paid ¥37.43 for the time left on a Tokyo VPS that cost ¥99 a year. A few months later someone offered ¥297 on top of its remaining value. Would you sell?

- [No. 01 — Just One More Page](comics/01/README.md)
- [No. 02 — You Called It](comics/02/README.md)
- [No. 03 — What Came After the Price Hike](comics/03/README.md)
- [No. 04 — One Last Look Before Sleep](comics/04/README.md)

## Privacy

- You sign in on NodeSeek's own sign-in page. Coop never reads or stores your password.
- There is no third-party analytics or crash-reporting SDK.
- Coop sends only these 11 kinds of requests (the same list is in the app under 关于 Coop → 联网):
  - NodeSeek: pages, the API and avatars.
  - Pictures in threads: loaded from wherever they are hosted, without your sign-in.
  - NodeImage: only after you connect it, when you upload a picture.
  - AI: off by default. Once on, tapping the chick first reads replies of the current thread that are not loaded yet, newest page first and up to 5 pages, then sends what it has read to the provider you entered. For private messages, only loaded messages are sent. When the AI needs them, pictures in the thread are sent too, scaled down and without their addresses. Follow-ups can include earlier answers, your preferences, saved notes and material you added. The provider may keep the data and charge you. Your forum sign-in is never included.
  - AI looking up threads: to check another thread or the same product, Coop searches and reads NodeSeek with your sign-in. Search words are only vendors, models or public keywords, never private messages or saved notes.
  - Reference exchange rates: with AI on, converting a foreign price reads Frankfurter's daily rates, or the source you entered, anonymously. No threads or amounts are sent, and it can be turned off.
  - Test reports: with in-app reports on, a report loads from NodeQuality or TcpQuality only when you tap its link, without your sign-in.
  - Font downloads: only when you tap download. Apple's fonts come from the system, the others from GitHub, jsDelivr or unpkg.
  - Checking for new notifications in the background: off by default; when on, the phone asks NodeSeek directly, through no other server.
  - Checking for updates: reads the public release source on GitHub, without account details; it can be turned off.
  - Pages opened in the web view: whatever NodeSeek's pages load themselves.
- Your AI key stays in this device's keychain and is sent only to the address you entered. AI conversations stay on this device, for 7 days by default, and can be turned off or cleared.
- Your reading history, drafts and the words behind 猜你想搜 (search suggestions) stay on your device. iOS hands crash reports to Coop and they stay on your device too; shake-to-report only makes files, and whether to send them, and to whom, is up to you.

## Feedback

- Reply in the [release thread on NodeSeek](https://www.nodeseek.com/post-1122858-1), or send me a private message there.
- [GitHub Issues](https://github.com/zhdsmy/Coop-release/issues): issues are public, so don't paste cookies or passwords.
- Everyone who has reported a problem or suggested something becomes a permanent tester: your feedback gets answered first, and you get to try new features early.

If you like Coop, give it a ⭐. Past **100 stars**, a TestFlight build comes out, and we'll try for the App Store too.

## Licenses

The licenses of the third-party software Coop uses are in the `NOTICE` file attached to each release.
