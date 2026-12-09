# WhatsApp Live · WhatsApp Live
**你自己号码上的每一条 WhatsApp，一进来就被看过、分好类，回复草稿放在你手机上的私人看板，发不发由你按。**
**Every WhatsApp message on your own number is read and sorted the moment it lands, with a draft reply waiting on a private board on your phone. You press send.**

> Saysheji Boss PA · boss-pa-whatsapp-live

## 中文
### 它帮你做什么
- 不用一个一个聊天翻：要回的、在等人的、只是知会的、可以忽略的，自动分好。
- 每个对话一眼看懂：属于生活还是哪门生意、进行到哪一步、多急、球在谁那边。
- 回复草稿用对方的语言写好，你在手机上改一改，按一下就打开 WhatsApp，文字已经在框里。
- 语音讯息在你的 Mac 上转成文字，对方传来的 Word、Excel、PowerPoint 也会读。
- 可选：把人的资料记进你的 vault、早上摘要、提醒、每晚备份、日历按钮等，只装你要的。

### 适合谁 / 不适合谁
适合：WhatsApp 讯息多、有一台可以一直开着的 Mac 的老板。
不适合：用 Windows 的人（没有 Windows 版本）；想要自动回复、群发、或看别人号码的人；没有 Claude 订阅、只用 API 计费的人要小心费用。讯息量不确定的话，可以先用 saysheji-os-whatsapp-triage 试三天。

### 装之前要有
- 一台一直开着、不会睡眠的 Mac，登入 WhatsApp Desktop（连着你的手机）和 Claude Code
- 只支持 macOS
- Mac 和手机都装 Tailscale
- 由你自己在系统设定里开 Full Disk Access
- Homebrew、node、ffmpeg、whisperkit-cli 和约 1.5 GB 的语音模型（安装向导会在你 yes 之后帮你装）
- 建议用 Claude 订阅：每一次判断都是一次 Claude Code run，一天可能用到几百万 token
- Boss PA 主程序的 vault（可选，用来写人物笔记；没有也能用核心功能）

### 怎么装
最简单：打开 Boss PA 训练网站 bosspa.saysheji.my 的「安装」页，复制那段 prompt 贴进 Claude Code。

想自己打命令的话：

```bash
npx skills add -g Say-Sheji-Group-Sdn-Bhd/boss-pa-whatsapp-live
```

### 装好之后怎么开始
在那台一直开着的 Mac 上，开一个新的 Claude Code session，说：

> set up WhatsApp Live

安装向导一站一站走，每站都要测试通过才进下一站，进度记在 `~/WhatsApp-Live/INSTALL-PROGRESS.md`，可以随时停、下次接着。之后可以问 "is my WhatsApp Live running" 或 "why didn't this message show on my board"。

### 它不会做的事
- 永远不会发讯息：没有发送的代码，也没有设定可以加上去。最后一下一定是你按。
- 只读 WhatsApp Desktop 自己在 Mac 上的数据库，不用非官方库，不用浏览器自动化，不连 WhatsApp。
- WhatsApp 数据库不会离开你的 Mac，也不会被备份。
- vault 的每一个改动都是提案，由你决定；你改过的 prompt 和设定不会被覆盖。
- 不会动其他程序的 LaunchAgent 或 port。

### 更新
跟其他 Boss PA skill 一起，用 boss-pa-update 更新。更新之后说 "update WhatsApp Live"，新的内容会一段一段跟你的版本合并，每段都问你。

技术细节看 `boss-pa-whatsapp-live/SKILL.md`

## English
### What it does for you
- No more scrolling chat by chat: Reply, Waiting, FYI and Ignore are sorted for you.
- Every conversation readable at a glance: which part of your life or business, how far along, how urgent, whose move it is.
- A draft reply in the conversation's own language; edit it on your phone, tap once, and WhatsApp opens with the text already in the box.
- Voice notes are transcribed on your Mac, and Word, Excel and PowerPoint files people send are read too.
- Optional: person notes in your vault, a morning digest, alerts, a nightly backup, a calendar button and more. You pick only what you want.

### Who it is for
For: owners with heavy WhatsApp traffic and a Mac that can stay on all day.
Not for: Windows users (there is no Windows path); anyone wanting auto replies, bulk messaging, or to read someone else's number; and on API billing rather than a Claude subscription, watch the cost. Unsure about your volume? Try saysheji-os-whatsapp-triage for three days first.

### Before you install
- A Mac that stays on and never sleeps, signed in to WhatsApp Desktop (linked to your phone) and Claude Code
- macOS only
- Tailscale on the Mac and on your phone
- Full Disk Access, switched on by you in System Settings
- Homebrew, node, ffmpeg, whisperkit-cli and a voice model of about 1.5 GB (the wizard installs them on your yes)
- A Claude subscription is the practical way to run it: every judgment is a Claude Code run, and a day can reach millions of tokens
- A Boss PA Core vault (optional, for person notes; the core works without one)

### Install
Simplest: open the Install page on the Boss PA training site bosspa.saysheji.my, copy the prompt there and paste it into Claude Code.

If you prefer the command:

```bash
npx skills add -g Say-Sheji-Group-Sdn-Bhd/boss-pa-whatsapp-live
```

### Start using it
On the always-on Mac, open a new Claude Code session and say:

> set up WhatsApp Live

The wizard goes one station at a time and each must pass its test before the next. Progress is kept in `~/WhatsApp-Live/INSTALL-PROGRESS.md`, so you can stop and continue later. Afterwards you can ask "is my WhatsApp Live running" or "why didn't this message show on my board".

### What it never does
- Never sends a message: there is no sending code and no setting adds one. The last tap is always yours.
- Reads only the database WhatsApp Desktop keeps on your Mac; no unofficial library, no browser automation, no connection to WhatsApp.
- The WhatsApp database never leaves your Mac and is never backed up.
- Every change to your vault is a proposal you rule on; your own prompts and settings are never overwritten.
- Never touches another program's LaunchAgent or port.

### Updates
Update it together with your other Boss PA skills, using boss-pa-update. Then say "update WhatsApp Live" and the new text is merged into your copies section by section, each on your yes.

Technical detail: `boss-pa-whatsapp-live/SKILL.md`

---
MIT License. Derived from an MIT-licensed original; see LICENSE. © 2026 Say Sheji Group Sdn Bhd for the changes.
Saysheji · 说清楚，做到底。
