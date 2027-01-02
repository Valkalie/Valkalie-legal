# Valkalie Bot — Privacy Policy & Terms of Service

**Effective date:** 2 January 2027
**Contact:** Discord user `hoyorai` · Support server: https://discord.gg/GXPgH3AZCe

Valkalie is a multi-purpose Discord community management bot. This page explains what data Valkalie collects, why it collects it, who else processes it, how long it is kept, and how you can opt out or have it deleted.

---

## 1. Data we collect

### Server data
- The roles and members a server's owner or admins allow to manage each Valkalie feature.
- **Feature activity counts:** how many times each server's embeds, notifications, and scheduled actions ran or failed in each hour. These are totals only. They do not record who triggered them.
- Server, channel, and role IDs used to store each server's settings: welcome/leave messages, forms, embeds (including the channel and message IDs of embed messages Valkalie posted, so the web panel can show where each embed is posted and update those messages when an admin edits the embed), sticky messages, scheduled actions, VarTable values and automation rules, mini-game setups, YouTube/Twitch notifications, server stat counters, XP settings, the XP shop, security settings, and server activity log settings.
- **Server activity logs (only in servers that turn them on):** Valkalie posts voice-channel joins, leaves, and moves (with how long the member stayed); channel changes (including which permissions changed); and member changes (nickname, username, display name, avatar, roles, and timeouts) to a channel the server's admins choose. A separate shop log can also post XP shop activity: purchases, deliveries, refunds, transfers between members (with the note the sender wrote), balance changes made by admins, and changes to the shop's items (added, removed, restocked, sold out, opened or closed for sale, and price changes). Each entry says where the change came from: a Valkalie feature, Discord itself (for example a server boost), another bot, an admin, or the member. When the audit log shows who made a change and why, that is included. For an avatar change, Valkalie posts the old and new avatar as one image in that channel. Discord deletes an old avatar as soon as it is changed, so in servers with the avatar log turned on, Valkalie keeps a copy of the avatars of members who recently chatted, joined a voice channel, or joined the server (in memory only, at most 1,500 images, never written to disk). Valkalie does not keep a copy. The log exists only as messages in that server's channel.
- **Message log (only in servers that turn it on):** when a message is deleted or edited, Valkalie posts its earlier text and attachment names, who sent it, and who deleted it, to the staff log channel. When many messages are deleted at once, it posts them as a text file. It also logs who pinned or unpinned a message. To do this, Valkalie holds recent messages from that server in memory (see section 2). They are never written to disk.
- **Invite use (only in servers that turn on the Invite Tracker or invite reward roles):** Valkalie reads the server's invite list (invite code, who created it, and how many times it was used) to tell which invite a new member used. The invite list is held in memory only. Valkalie also records how each new member joined: the invite code, the time, who invited them (the inviter's user ID), and whether they came from the Valkalie web page, an invite made by the bot, or another invite. To tell web page joins apart, Valkalie keeps the time when someone pressed the join button on the server's page, in memory for up to 1 hour. It does not record who pressed it. It uses this record to count how many invited members are still in the server and to give or remove the server's invite reward roles. The record is deleted when the invited member leaves the server.
- **Member history (only on Tier 2 servers whose owner or an Administrator turns it on; off by default):** for moderation, Valkalie keeps a per-member history for that server: when each member joined and left (account age, the invite link used if the Invite Tracker knows it, whether they left, were kicked or were banned, by whom, and the roles they had when they left); the messages they send (channel, time, attachment file names, and, when the server keeps message text, the text itself), which of their messages were edited (the text before and after) or deleted (and whether they, Valkalie or a moderator deleted it, from the audit log); each time they join and leave a voice channel; nickname and username changes; roles they gained or lost and who changed them; timeouts and bans; settings they changed on the Valkalie web panel; and changes they made to the server through Discord as shown in the audit log (for example editing a channel or a role). Messages from bots and webhooks are not kept. The server's owner, Administrators and people they give access to can view and search this history on the web panel; when someone opens a member's history, that is recorded in the server's web-panel change history. It is deleted automatically after the period the server chooses (30, 90 or 180 days), when the server's admins delete it, and within about an hour after Valkalie leaves the server.
- A backup of the server's channel and role structure (names, permissions, positions). Valkalie uses it to restore the server after a raid or nuke. It never includes message content.
- **Images used in embeds.** When an admin adds an image to an embed, Valkalie downloads it and re-uploads a copy to a private channel the bot owns, so the image keeps working after Discord's links expire. The original image URL is stored with the copy.
- **Stats-card background pictures.** When you set a background picture for your stats card, from a link or from your device, Valkalie downloads it, resizes it, and keeps the resized copy on the developer's own server with your card settings. The original link is not kept. For a picture link from Discord that has expired, Valkalie asks Discord for a new link so it can save the copy. Your card, including the picture, can be seen by people who can see your stats card. Background links set before 2 January 2027 are converted in the same way.
- **Embed share codes (only when an admin creates one).** When an admin presses 🔗 แชร์โค้ด on an embed, Valkalie stores a copy of that embed under a short code so admins of other servers can import it with `/embed import`. The copy contains the embed's content and settings (including the IDs of roles and channels its buttons use) and is updated each time the admin shares again. The admin can revoke the code at any time, and deleting the embed deletes its code.
- **Server page (every server that uses Valkalie):** each server has its own page on the web panel. A private page can be opened only by signed-in members of that server. A public page can be opened by anyone and appears on the Explore page. If a public page has no invite link, Valkalie creates a permanent one in a channel everyone can see and tells the server's admins in the settings.
- **Explore page (every server whose admins make its page public; a server that is already public on Discord through Server Discovery or a vanity invite link starts public until an admin changes it):** the categories the admin picks, when the server was listed, and the weekly hall-of-fame results. Rankings use server totals only: how many different members chatted, how many members joined, voice hours, and votes. They never show who did what. Valkalie also records **promotion purchases** (server, buyer, days, Vlk, start and end) and **Partner status** (when it was given and which developer gave it).
- The user who added Valkalie to a server, read from the audit log. This is used for abuse prevention.

### User data
- **User IDs and display names.** These are used wherever a feature needs to show who did something, such as leaderboards, form submissions, and the donor list.
- **Activity statistics:** message counts with channel and timestamp, voice-channel session durations, emojis used, and server join dates. **We store the fact that a message was sent, not what it said.**
- **Voice time for voice-time roles (only in servers that set them up):** Valkalie records how many minutes you spend in each voice channel each day, so it can give the roles a server sets for voice time (and, for roles based on recent activity, take them back when your time drops below the target). Time in the AFK channel is not counted, and by default neither is time while you are deafened or alone in a channel. Daily records older than 90 days are combined into one running total per channel.
- **Stats-card settings:** your card's theme, colours, privacy setting, and any custom background image URL you set. They apply in every server unless you set different ones for a particular server.
- **Game activity from Discord Presence:** the name of the game you are playing and when you started and stopped. Valkalie uses this for per-server stats cards and leaderboards. See *Opting out* below.
- **Command usage:** each time you use a Valkalie slash command, we record your user ID, the server, the channel, the command name, and the time. This helps us see which features are used and fix problems. Command options and their values are not stored.
- **Embed interactions:** when you press a button on a Valkalie embed, we record your user ID, which button it was, and the time. Valkalie also records which dropdown and button rewards you have already claimed (so each one can only be claimed once), the order and time you pressed a limited "first N people" button (server admins can see this list of names on the web panel and reset it), and which rooms you own if a button created one for you.
- **XP and levels:** XP totals, levels, point balances, custom currency balances, XP shop orders (when you buy an item for another member, the order is theirs and also records that you paid, so a refund goes back to you; they get a DM saying who sent it; if the item asks questions before you buy, such as your in-game ID, your answers are kept with the order so the server's staff can deliver it), random item pull history (the server, the item, the prize, its chance and the time), and whether you have turned off level-up DMs.
- **Role transfer requests:** when you press a role-transfer button on an embed, Valkalie records your user ID, the account you want the roles moved to, which roles, your optional note, the time, and which staff member approved or rejected it. The request is posted to a staff channel the server's admins chose, and you get the decision by DM.
- **Transfers:** when you send points or a custom currency to another member, Valkalie records the sender's and recipient's user IDs, the amount, the currency, the optional note, and the time.
- **Form submissions:** your answers to forms a server admin creates (for example reports or applications), together with your user ID and username. For a report, the reported member's ID and username are stored too.
- **Security records:**
  - If the anti-spam, anti-link, or word filter system acts on your account, Valkalie stores how many times that system has acted on you, and when it last did, for that server. Each system keeps its own count.
  - Each server's security log keeps its 15 most recent events. Each event lists the member's ID, the channel, and the reason. The reason can include the domain of a blocked link or the blocked word that was found.
  - **Security history:** every time a security system acts, Valkalie also stores the same event (member ID, system, reason, and time) in a history that the server's admins can view and download to analyze attacks. If the 🧩 external app blocker acts, the app's ID and name are stored too.
  - **How you joined:** for about an hour after you join a server, Valkalie keeps in memory when you joined, how old your account is, and, if the server uses the Invite Tracker, which invite link you used and who created it. This is written to the security history only if a security system acts on you, or if Anti-Raid detects a raid while you are among the accounts that joined around then. Otherwise it is discarded.
  - **Records from other servers:** when a server's admins investigate an account in their security history, they can see whether Valkalie's security systems acted on that account in other servers that use Valkalie in the last 90 days. They see only how many servers, how many times, which types of security action, and when. They never see which servers. The same summary is used in the server's "suspicious people" list, which can include current members who have such records from other servers, even if nothing has happened in this server.
  - **Rate-limit records:** when Discord slows the bot down (a "rate limit"), Valkalie stores the time, the type of API request, the server it was for, and which part of the bot sent it. These records hold no message content and no user IDs, and only the Valkalie team can view them.
- **Mini-game results:** for each finished game, your side and role, whether you won, whether you survived, the number of players, and the date. If the server gives game rewards, the daily total you received is also stored.
- **Support tickets:** what you write when you open a ticket with `/valkalie_support`, and the messages you and the staff send each other while that ticket is open. You can send messages by DM to Valkalie or on the web panel's support page. They go straight to a private thread for your ticket in a staff channel in the Valkalie support server, with copies of the files you attach (files over 8 MB are sent as links). Staff replies reach you by DM and also appear on the web panel's support page. Valkalie keeps your user ID, the ticket's type and subject, and the chat messages while the ticket is open, so messages reach the right ticket and you can read the chat on the web panel.
- **Donations:** your user ID, display name, amount, the bank slip reference number, and the date. See section 4.
- **Vlk wallet and plans:** your Vlk balance, every change to it (top-ups, bonuses, codes, purchases, and adjustments, each with the amount, the time, and the slip or Ko-fi reference), your wallet's Ko-fi code, the servers you bought Tier 1 or Tier 2 for, and whether you pay for a server's automatic renewal. See section 5.
- **Web panel sign-in (beta):** when you sign in to the Valkalie web panel with Discord, Valkalie asks Discord only for your basic profile (the `identify` permission): your user ID, display name, and avatar. It does not receive your email, your server list, or your messages. Discord's access token is used once to read your profile and is then revoked, so it is never stored. Valkalie keeps a login session with your user ID, display name, and avatar link. Your browser holds the session as a cookie, and the database stores only a scrambled (hashed) copy of it. If you open the panel from a Valkalie button in Discord, you are signed in without entering a password: Valkalie uses the user ID, display name and avatar Discord already provides to the bot when you press the button. That sign-in link is shown only to you, works once, expires after 5 minutes, and only a scrambled (hashed) copy of it is stored. The panel uses this one sign-in cookie (plus one guest cookie if you play as a guest) and no tracking or advertising cookies. It also keeps a few display preferences in your browser's own storage (local storage), such as the last page and sections you had open; these stay in your browser and are never sent to Valkalie. Each server also has a server page in the panel. Signed-in members of that server can see their own level, points, activity, orders and form submissions there, and can buy from the server's shop or send its forms, exactly as they could in Discord. A server admin can make the page public. A server that is already public on Discord (listed in Discord's Server Discovery, or with a custom vanity invite link) has its page made public automatically until an admin turns it off; other servers stay private until an admin turns the page on. Anyone with the link to a public page can see the server's name, icon, banner, description, member count, emojis, the admin's introduction text, any extra boxes the admin adds on a Tier 2 server (text, images the admin uploads, social links, rules and FAQ) and an invite link (the server's vanity link, or one Valkalie creates in a channel the admin chooses); no member's personal data is shown on the public part, except that on a Tier 2 server the admin may turn on a public XP leaderboard showing the display name, avatar and level of the top 10 members; members who set their `/stats` card to private never appear on it. On a Tier 2 server the admin may also show the server's upcoming Discord events on the public page (name, description, time, place, cover image and how many people are interested); events in channels that ordinary members cannot see are never shown. An admin of a Tier 2 server may also turn on a monthly recap that Valkalie posts in a channel of that server on the 1st of each month: server totals for the previous month (messages, voice hours, new members, active members, busiest channel and day) and the display names of the 3 members who sent the most messages and the member with the most voice time. It uses the activity statistics Valkalie already keeps and stores nothing new; members who set their `/stats` card to private are never named, and channels that ordinary members cannot see are never named. Any server admin can also turn on a weekly leaderboard that Valkalie posts in a channel of that server at the day and time they choose: the display names of the top members by messages or voice time in the last 7 days, by level, or by invites. It also stores nothing new, does not mention (ping) anyone, and members who set their `/stats` card to private are never named. On Tier 2 servers Valkalie also keeps a daily backup of the server's structure (role and channel names, settings and permissions, not messages) for 30 days, and a list of who changed which setting in the web panel (display name, user ID and time, last 200 changes). Settings you change in the panel are recorded in the bot's log files with your user ID and display name.
- **Share hub (web panel):** when a server admin shares something in the share hub (an embed, a game, a server page design, welcome and leave messages, a form's questions, or a whole-server template), Valkalie keeps a copy of it, its title and description, the sharer's user ID and display name, and the server's name. Anyone can see the shared item with the sharer's display name, and with the server's name unless the sharer hides it. A copy of an embed or a welcome message can still contain the source server's role, channel and form IDs, and any mentions written in its text. A copy of a page design or a form does not contain links, images, channels, roles or members' answers. A whole-server template contains the names, topics, order and basic permissions of categories and channels, and the names and colors of roles. It does not contain Discord IDs, members, messages, links in topics or moderation permissions, and private channels are left out unless the sharer includes them. If an admin turns on "let other servers use this look" for a public server page, admins of other servers can copy its theme and layout (not its text, images or links) until the setting is turned off. When someone uses a shared item, Valkalie records which server used it and who used it, to show the number of servers. It also keeps, for 30 days, a record of what was added or changed (including the previous page design or welcome setting, and the IDs of the channels and roles it created), so the person who used it can undo it. When you report an item, your user ID and the reason are kept and sent to the developer. The person who was reported does not see who reported them.
- **Global werewolf (web panel):** members of servers whose admin turned it on can play werewolf on the web panel with people from other servers. Players see each other only by a random in-game nickname until the game ends; then every player's Discord display name is shown to the others in that game (not their user ID, avatar or server). Chat messages are passed only to the other players in the same game and are not saved to disk; links, invites and mentions are not passed on, and some swear words are hidden. Valkalie keeps the game and its chat in the bot's memory while it runs and for about 15 minutes after it ends. When you report a message, the message, the few messages before it, and the sender's user ID, display name and server are sent to the developer, together with your user ID and display name. The developer can ban an account from global games; the ban list keeps the user ID, display name, reason and time.
- **Server reviews (only on servers whose admins turn them on):** when you review a server on its web page, Valkalie stores your user ID, display name, star rating, text, and the time. Each member can have one review per server and can edit or delete it at any time. Your review, display name and avatar are shown to everyone who can open that server's page (anyone, if the page is public), and the server's admins can have new reviews posted to a channel or sent to them by direct message. If you choose not to show your name, the page, the admins and the Discord messages do not show who wrote it; Valkalie still stores your user ID with it. Admins can hide a review's text, but its stars still count.
- **Server reports:** when you report a server on its web page, Valkalie stores your user ID, the reason, your note and the time, and sends them with your display name to the developer by direct message. The reported server is not told.
- **Explore page votes:** when you vote for a server, Valkalie stores your user ID and the time, so each account can vote once per server per day. Votes count for 30 days. No one else can see who voted.
- **Guest play:** you can play the web games (Starfall and Werewolf Global) without signing in. Valkalie then stores only the name you choose, a random guest ID and a scrambled (hashed) copy of a guest cookie, for 30 days. Guests get no statistics and no Shard. Other players in the room see your name. Guest chat in Werewolf Global is filtered, can be reported, and exists only while the room is open. Choosing a guest name that impersonates someone or is abusive is not allowed.
- **Shard (💠, formerly stardust ✨ ละอองดาว):** your stardust balance, your daily check-in streak and the date of your last check-in, every change to your balance (the amount, the reason such as a check-in, a game or a vote, and the time), and the card customizations and themes you unlocked with it. See section 5.
- **Error reports and logs:** if a command fails, the developer receives a private report with your username, the server name, the command, and technical error details. The bot's own log files also contain user and server IDs and names; the daily log files are deleted automatically after 14 days, and only the developer team can read them. Errors and log lines are also sent to Sentry (section 3).

### What we do NOT store
- **The text of your messages,** except in member history (section 1) on Tier 2 servers that turn it on and choose to keep message text. Everywhere else, message content is read in memory only (section 2) and is never written to disk. The other exceptions are the domain of a link that the security system blocks and the blocked word that the word filter finds. Both are kept in that server's security log. In servers that turn on the message log, recent messages are held in memory for a limited time, and the text of a deleted or edited message is posted to that server's staff log channel.
- Passwords or Discord login credentials.
- Your IP address.
- Images of bank-transfer slips. They are sent to SlipOK for verification and are not kept.
- Your bank account details, card numbers, or Ko-fi/PayPal login. Card and PayPal payments are handled entirely by Ko-fi.

### Where data is stored
All data is stored in databases and files on the developer's own server. No outside database or cloud-storage provider is used. The only exception is embed images, which are kept as files in a Discord channel the bot owns.

---

## 2. How Valkalie uses message content

Valkalie uses Discord's Message Content intent for the features below. Except for member history, the text is processed in memory and is never written to disk. The message log holds message text in memory for a limited time. Member history is the only feature that writes message text to disk, only on Tier 2 servers whose admins turn it on and choose to keep message text, and only for the period they choose (see the table).

| Feature | What it reads | What it keeps |
|---|---|---|
| **Anti-Link / anti-scam** | Links in messages. They are checked against a blocklist, for look-alike and punycode domains, and with online URL reputation services (section 3). | If a link is malicious, the message is deleted, moderators are alerted with the reason, and the offense is counted. The security log keeps the member ID, the channel, and the blocked domain. Nothing else from the message is kept. |
| **Word filter** | Whether your message contains a word or phrase on the server's blocked list, in servers where an admin has turned it on | If a blocked word is found, the message is deleted and the offense is counted. The security log keeps the member ID, the channel, and the blocked word that was found. Nothing else from the message is kept. |
| **Anti-Spam / cross-post detection** | A one-way hash of the message (text plus attachment names and sizes), compared against your recent messages to spot the same content posted in many channels. Also how many members and roles the message mentions, and whether it combines `@everyone`/`@here` with a link. | The hash is held in memory for about two minutes. Nothing is written to disk except the offense count and the security-log entry. |
| **Text-to-Speech (TTS)** | Messages in the **one** text channel a TTS session is started for, only while the session is running. If the "read names" option is on, the sender's display name is read too. | Nothing. The generated audio is held in memory only while it plays. |
| **Message log** | Messages in servers where an admin has turned on the message log | The latest 5,000 messages per server, held **in memory only** for up to 3 days, so that a deleted or edited message's earlier text and attachment names can be posted to the server's staff log channel. They are cleared when the message log is turned off or the bot restarts. Messages from Valkalie itself are not kept. |
| **Member history (Tier 2, opt-in per server)** | Messages members send in that server, and their edits and deletions | If the server keeps message text: the text (up to 2,000 characters), attachment file names, channel and time, and the earlier text of edited messages, for 30, 90 or 180 days as the server chooses, so its moderators can look back at a member's history and search it. Otherwise only the channel, time and attachment file names. Bot and webhook messages are not kept. Deleted when the period ends, when the server's admins delete it, or when Valkalie leaves the server. |
| **Emoji statistics** | Emojis in your message | The emoji and a timestamp. |
| **Stats-card trigger word** | Whether your message exactly matches a trigger word an admin has set | Nothing. |
| **Support replies** | DMs you send to Valkalie, or messages you send on the web panel's support page, while you have an open support ticket. DMs sent when you have no open ticket are ignored. | See "Support tickets" in section 1. |

Message content is **never** sold, used to train AI or machine-learning models, or used for advertising.

---

## 3. Third-party services

Valkalie sends data to the following services only to provide the feature listed:

| Service | What is sent | Why |
|---|---|---|
| **Google Safe Browsing** | URLs found in messages, in servers with Anti-Link enabled | Detect phishing and malware links |
| **VirusTotal** | URLs found in messages, in servers with Anti-Link enabled | Detect phishing and malware links |
| **Google Text-to-Speech** | Text being read aloud: messages in a TTS channel or live-stream chat, plus the sender's name if "read names" is on | Turn text into speech |
| **YouTube / Twitch** | Channel names or IDs that a server follows, and the stream link when TTS reads a live chat | Live-stream and upload notifications, and reading live-stream chat aloud |
| **ngrok** | Incoming YouTube upload notifications, traffic to the developer's private dashboard, and traffic to the Valkalie web panel | Receive notifications from YouTube and make the web panel reachable |
| **Tailscale Funnel** | Incoming Ko-fi payment notifications and traffic to the Valkalie web panel | Make them reachable from the internet |
| **SlipOK** | Bank-transfer slip images sent with `/donate_slip` or `/billing` | Check that a slip is genuine |
| **Ko-fi** | Nothing is sent by Valkalie. When you pay on Ko-fi, Ko-fi sends Valkalie your Ko-fi display name, the amount and currency, your message, and your email address. Valkalie keeps the display name and amount, the message only if the payment could not be matched to a wallet, and a one-way hash of the email (never the email itself) to match later monthly Ko-fi payments to your wallet. | Top up Vlk with a card or PayPal |
| **Sentry** | Errors and log lines from the bot and the web panel. These can include user and server IDs and names, and command names. Passwords, access tokens, sign-in links, cookies, IP addresses and web form contents are left out or removed before sending. | Find and fix errors |
| **Top.gg** | Total number of servers Valkalie is in | Bot listing |

We do not sell user data. We do not share it with anyone else unless you explicitly agree or the law requires it.

---

## 4. Donations

Donations are voluntary support for the developer and are separate from the paid plans (section 5). A donation does not buy Vlk or a plan. When you donate with `/donate_slip`:
- your slip is checked with SlipOK, and the image is not kept;
- your user ID, display name, amount, slip reference number, and date are recorded so the donation is not counted twice and so you can receive the Donor role in the Valkalie server;
- your display name and total donated may appear on the `/donate_top` leaderboard.

A donation under **20 baht** is still welcome, but it is not recorded and does not count toward the Donor role or the leaderboard.

If you do not want to appear on the leaderboard, contact us (section 9).

*Older records from a previous paid-features system (wallet balances, transaction history, and agreement acceptances) may still exist in our database. They are kept as financial records and can be deleted on request. That system's `/agreement` command has been removed, so no new agreement acceptances are recorded.*

---

## 5. Plans and Vlk

### Tier 1 and Tier 2
- **Tier 1** is every regular Valkalie feature, without limits. It costs **40 Vlk once per server**. It has no expiry date and never needs renewing: the server keeps it for as long as Valkalie runs. It belongs to the server it was bought for and cannot be moved to another server.
- **Tier 2** adds the extra features listed in `/billing` and on the web panel (including everything that used to be in Tier 3). It costs **129 Vlk for 30 days, 349 Vlk for 90 days or 1,289 Vlk for 365 days**, for a server of any size. A server that has never paid for Tier 2 gets its first 30 days for 65 Vlk. Each server can also try Tier 2 free for 7 days, once; nothing is charged when the trial ends.
- Before 26 December 2026, Tier 1 was a monthly plan and there was a Tier 3. Every server that had bought any plan with money or Vlk before the change got Tier 1 permanently at no cost, and Tier 3 time became Tier 2 time.

### When a server needs a plan
- A server with **100 or fewer members** (bots are not counted) uses Valkalie for free.
- When a server first has more than 100 members, it can keep using Valkalie for free for **14 days**. After that, it needs Tier 1 or Tier 2, whatever its size. Anyone in the server can buy it for the server with `/billing`.
- When Tier 2 ends, its extra features stop. A server that has Tier 1, or has 100 or fewer members, simply goes back to Tier 1. Any other server can keep using Tier 1 for **7 more days**; if you renew Tier 2 during those 7 days, the new time starts from the day the old time ended.
- If a server that needs the plan does not have one, **every Valkalie feature stops in that server except 🛡️ Security, 🎲 games (including game settings and any games added later), the 📊 `/stats` card (viewing it and changing your own card; message, voice and game activity keep being counted for it)** and the `/billing` page. Nothing is deleted. Features start again as soon as someone buys a plan.
- The server owner gets a DM before the free period or Tier 2 ends, and when the server stops.

### What Vlk is
Vlk is Valkalie's own credit. You use it to buy plans, card themes, website themes and promotion.
- **1 baht = 1 Vlk.** (Until 26 December 2026 the rate was 1 baht = 5 Vlk. Vlk that was already in wallets kept the same number.) The **minimum top-up is 20 baht** for each slip or Ko-fi payment. A payment under 20 baht is not added to your wallet. The developer is told about it and will contact you to return it. Larger top-ups get bonus Vlk: **10% extra from 100 baht** and **15% extra from 200 baht**. Bonus amounts may change, but Vlk you already have never changes.
- Ways to top up: a bank transfer or PromptPay with the slip sent through `/billing`, or Ko-fi using your wallet code. Vlk can also come from codes the developer gives out.
- Your wallet belongs to **you**, not to a server. You can use it for any server you are in.
- **Vlk does not expire.**
- **Vlk can only be used for Valkalie's own services.** It has no cash value. You cannot withdraw it, exchange it for money, or send it to another user.

### Card themes
- Card themes change how your `/stats` card looks, including its colours and its layout. You buy a theme **once** with Vlk and can keep using it. Some themes are sold only for a limited time. If you bought one, you keep it after the sale ends.
- **A theme purchase cannot be turned back into Vlk.**

### Website themes
- Website themes change how the Valkalie website looks for **you**, including the animation between pages. Other people still see the website in their own look. You buy a theme **once** with Vlk and can keep using it. You can try every theme on the whole website for free before you buy.
- We store which themes you bought. Which one you are using now is saved only in your browser, so you choose it again on each device.
- **A theme purchase cannot be turned back into Vlk.**

### Shard (💠, formerly stardust)
- You earn Shard by finishing games: Discord games, Werewolf Global and Starfall (a Starfall game needs at least 2 people, bots do not count), up to 40 Shard per day. Your Discord account must be at least 7 days old. Guests earn none.
- For now Shard can only be collected: **you cannot spend it**, and you cannot earn it from check-ins or votes.
- While Shard cannot be spent, **customizing your `/stats` card is free**: card colours, hiding boxes, a background image, the status dot and glow. Making your card private is always free.
- Unlocks and card themes you already got with stardust stay yours. Your earlier stardust balance now counts as Shard.
- **Shard cannot be bought with money or Vlk.** It has no cash value. You cannot withdraw it, exchange it for money or Vlk, or send it to another user.
- If we add ways to spend Shard, we will update this page first.

### Random items in the XP shop
- A server can sell random items (a capsule-style pull, a wheel or a mystery box) in its XP shop. You pay with that server's points, a currency the server created, or a token made for that one box. A token or shard works only in its own box and is removed if the server deletes that box. **Real money and Vlk cannot be used, and points, coins and shards cannot be exchanged for money.**
- The chance of every prize is shown before you pull. Results are decided by Valkalie's server, not by the animation. When a prize runs out it leaves the pool and the remaining chances are rescaled.
- The server's admins choose the prizes, chances, quantities and any daily limit. Each server is responsible for the prizes it offers.
- If you already hold a role you win, the server may give back coins or shards instead, as shown on the page. A duplicate does not use up the prize.
- A server can announce wins in a channel and show a short popup to members viewing its page. These show your server display name and the prize.

### Buying and automatic renewal
- Buying a plan takes the price from your wallet straight away. Buying more Tier 2 time adds it after the time the server already has. Buying Tier 1 does not change the server's Tier 2 time. **A purchase cannot be turned back into Vlk.**
- You can turn on **automatic renewal** for a server that has Tier 2. Valkalie then takes the price of 30 days (129 Vlk) from your wallet **1 day before the server's Tier 2 ends**. Tier 1 is paid once, so it is never renewed or charged again. If you do not have enough Vlk, you get a DM and nothing is taken. You can turn it off at any time in `/billing`. It also turns off by itself if you leave that server.
- Only you can turn off your own automatic renewal. A server admin can switch the server's renewal to their own wallet.

### Promotion on the Explore page
- A server listed on the Explore page can buy promotion with Vlk: **3 days for 10 Vlk, 7 days for 20 Vlk, or 30 days for 70 Vlk.** Anyone in the server can buy it. Buying again adds the days after the current promotion ends.
- Promoted servers appear in a separate row marked **"📣 โปรโมต" (Promoted)**. The page shows up to 5 of them at a time, picked at random each time it opens, so a promoted server is not always shown.
- **Promotion never changes rankings,** the hall of fame, or the daily spotlight. Those come only from real activity and votes.
- Promotion time keeps running even if the server is removed from the Explore page. It is not refunded, except when the promotion could not be shown because of a Valkalie fault.
- **Partner** status is given by the Valkalie team and cannot be bought. While a server is a Partner, it gets Tier 2 free. The team can remove Partner status at any time, and the server then goes back to its own plan.

### Refunds
- **Mistakes and double charges:** if a slip or Ko-fi payment was credited wrongly, a payment was taken twice, or Vlk was taken because of a Valkalie error, contact us (section 9) and we will fix it.
- **Unused Vlk you paid for:** you can ask for a refund of unused Vlk **within 14 days of the top-up**. We refund the money you paid for the Vlk still in your wallet. Bonus Vlk and Vlk from codes are not refunded. Refunds go back the same way you paid: by bank transfer, or through Ko-fi for Ko-fi payments.
- **Plans already bought** (Tier 1 or Tier 2 time) are not refunded, except when Valkalie could not provide the service to that server for a long period because of our fault.
- **Chargebacks and fake payments:** if a payment is reversed, or a slip turns out not to be genuine, we remove the Vlk it added. If that Vlk was already spent, we may remove the plan it bought.

### Price changes and closing
- We will announce price changes in the support server at least **30 days** before they apply. Plans you already bought are not affected.
- If Valkalie closes, we will announce it at least **30 days** before and stop accepting top-ups. We will then refund the unused Vlk you paid for that is still in your wallet, if you ask for it before Valkalie closes. Bonus Vlk and Vlk from codes are not refunded.

### Records we keep
Wallet balances, the history of every wallet change, and each server's plan and promotion purchases are financial records. They are kept for **5 years after your last wallet change**, even if you ask us to delete your other data. You can ask us to close your wallet once no payment issue is open. Any Vlk left in it is lost, apart from refunds you are entitled to above. The financial records are still kept for the 5 years.

---

## 6. Opting out

- **Game activity (Presence):** run `/status optout stop_tracking:True`. Valkalie stops recording your game activity in **every** server immediately and **deletes all game-activity data it has already stored about you**. Run it with `False` to turn tracking back on.
- **Stats card visibility:** set your card to *Private* with `/status set`. Only you will be able to see it.
- **Level-up DMs:** use the opt-out button on any level-up DM.
- **Text-to-Speech:** TTS only reads the channel a session is started for, and only while the session is running. If you do not want to be read aloud, do not post in that channel during a session.
- **Security scanning and command-usage records:** anti-spam, anti-link, and command-usage records cover the whole bot, so individual users cannot opt out. None of them store message content. You can still ask us to delete your records (section 8).
- **Member history:** this is turned on by a server's admins for moderation, so individual members of that server cannot opt out. A server's owner or Administrators can delete one member's history at any time, and you can ask us to delete yours (section 8).
- **Server activity logs:** these are turned on by each server's admins for moderation, so individual members cannot opt out. Valkalie keeps no copy. To have log messages removed, ask that server's admins.

---

## 7. Data retention

| Data | How long we keep it |
|---|---|
| Message counts, voice sessions, emoji usage, game activity | **Deleted automatically after 90 days** |
| Command usage records | **Deleted automatically after 180 days** |
| Voice time for voice-time roles | Daily records for 90 days, then combined into one total per channel. The totals are kept until a server admin runs `/stats_reset`, you ask us to delete them, or the developer removes the server's data. |
| Feature activity counts | Hourly for 30 days, then combined into daily totals and **deleted after 365 days** |
| Cross-post detection hashes | About 2 minutes, in memory only |
| Server activity logs | Not stored by Valkalie. They exist only as messages in the channel the server chose. |
| Message text for the message log | In memory only: up to 3 days and at most 5,000 messages per server. Cleared when the message log is turned off or the bot restarts. |
| Invite use counts (Invite Tracker) | In memory only, while the bot is running |
| Who invited each member and how they joined (Invite Tracker) | Until the invited member leaves the server, or the server's data is removed |
| Security log | The 15 most recent events per server. Older events are removed as new ones are added. |
| Security history and rate-limit records | **Deleted after 90 days** |
| Recent joins (join time, account age, invite link) | In memory only, about 1 hour, unless saved with a security event as described in section 1 |
| Security offense counts | Each system's count starts again from zero if you get no new offense in that system within a period the server sets (30 days by default). The record itself stays until it is deleted (see the row below). |
| Embed button-click records | Until the embed is deleted |
| Web panel guest profile (name and random ID) | 30 days, or until you leave guest mode |
| Web panel login sessions | 30 days after your last visit (180 days at most), or until you sign out |
| Tier 2 server-structure backups | 30 days (one per day; older ones are deleted automatically) |
| Tier 2 web-panel change history | The last 200 changes per server |
| Member history (Tier 2, opt-in) | 30, 90 or 180 days, as the server chooses, then deleted automatically. Also deleted when the server's owner or an Administrator deletes it, and within about an hour after Valkalie leaves the server. Turning it off stops recording; what was already recorded is deleted when its period ends. |
| Share hub undo records | 30 days, or until the change is undone. Expired records are removed the next time someone uses a shared item. |
| Share hub items, uses and reports | Until the sharer or the developer deletes the item, or the server's data is removed. Copies already used in other servers stay in those servers. |
| Global werewolf games and chat | In the bot's memory only, until about 15 minutes after the game ends or the bot restarts. Reported messages are sent to the developer and kept in the developer's Discord messages. |
| Global werewolf ban list | Until the developer removes the ban |
| Stats-card background pictures | Until you replace or remove the picture, or ask us to delete it. A picture whose card settings were deleted another way (for example with a server's data) is deleted about 31 days later. |
| Server join dates, stats-card settings, server settings, XP, forms, game results, donations, and other records | Until a server admin removes them, you ask us to delete them, or the developer removes the server's data |
| Error reports | Until the developer clears them |
| Bot log files | Daily log files: deleted automatically after 14 days. The console log of the current and previous run: replaced when the bot restarts, or until the developer clears it. Copies sent to Sentry are deleted automatically by Sentry when its retention period ends. |
| New Year wish event (Valkalie main server only) | The wish you typed is posted publicly with your name in a channel of that server. Valkalie deletes its own copy 30 days after the event ends; the posted message stays in the channel until the server's staff delete it, and you can ask them to. Your user ID, display name and any gift you received are kept as a record of gifts given, until you ask us to delete them or the developer removes the data. |
| Server reviews | Until you delete your review, or the server's data is removed. Deleting a review also deletes the copy Valkalie posted in the server's channel; copies already sent by direct message stay there. After you delete it, Valkalie keeps your user ID, whether an admin had hidden it, and the time of the last notification, so the same review cannot be used to send repeated notifications. |
| Server reports | 180 days. Older reports are removed the next time someone reports that server. The message sent to the developer stays in the developer's Discord messages. |
| Explore page votes | Counted for 30 days. Older votes are removed the next time someone votes for that server, or when the server's data is removed. |
| Vlk wallet history, plan purchases and promotion purchases | 5 years after your last wallet change (see section 5) |
| Random item pull history | 90 days. |
| Open support ticket details and chat (user ID, type, subject and messages) | Until the ticket is closed, or 30 days after its last activity. The web panel keeps up to the latest 300 messages per ticket. Messages already posted to the staff thread stay there until staff delete them. |
| Shard (stardust) balance, history and unlocks | Until you ask us to delete them. Deleting them also removes your unlocks and themes bought with stardust. |
| Server data deleted by the developer | Kept in a recovery bin for 30 days, then deleted permanently |

Removing Valkalie from your server **stops all further collection** for that server. Member history is deleted automatically when Valkalie leaves. Other data already collected is **not deleted automatically** when the bot is removed. Ask us (section 9) if you want it deleted.

---

## 8. Deleting your data

- **Your own game activity:** `/status optout stop_tracking:True` deletes it immediately.
- **A server's statistics:** a server admin can run `/stats_reset`. It deletes that server's message counts, voice sessions, voice time for voice-time roles, emoji usage, game activity, member join dates, and the stats-card settings members made for that server only. Card settings that apply in every server are kept; ask us to delete them (see below).
- **Member history:** the server's owner or an Administrator can delete one member's history, or the whole server's, on the web panel (🕵️ ประวัติรายบุคคล). It is deleted immediately.
- **Everything else:** ask through the support server or message `hoyorai` on Discord. Include your user ID, and the server ID if your request is about one server. We will delete the data within 30 days. Vlk wallet and plan purchase records are the exception and are kept as described in section 5. Deleted data may stay in the recovery bin for up to 30 more days before it is erased permanently.

Server admins should note that form answers can also be copied into the server's VarTable and shown in embeds. Deleting a form does not remove those copies; the admin has to remove them from the VarTable separately.

You can also ask for a copy of the data we hold about you.

---

## 9. Contact

- Discord: `hoyorai`
- Support server: https://discord.gg/GXPgH3AZCe

---

## Terms of Service (summary)

1. By adding Valkalie to a server or using its commands, you agree to these terms and to Discord's [Terms of Service](https://discord.com/terms) and [Community Guidelines](https://discord.com/guidelines).
2. You must meet the minimum age to use Discord in your country (at least 13).
3. Do not use Valkalie to spam, harass, scam, or break any law, and do not try to exploit, overload, or reverse-engineer it.
4. Server admins are responsible for how they configure Valkalie in their server. This includes forms, automated actions, security settings, and which channels can see form submissions. A submission is visible to everyone who can see the channel the admin sends it to.
5. Valkalie is provided "as is", with no guarantee of uptime or that it will be free of errors. Features may change or be removed.
6. We may block a user or server from using Valkalie if it is abused.
7. Donations are voluntary and do not purchase any service or feature. Plans and Vlk follow the rules in section 5, including its refund rules. Vlk has no cash value and cannot be withdrawn or sent to other users.
8. We may update these terms and this policy. The effective date at the top of this page will change when we do.
