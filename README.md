# Kawa World ☕

**A private place where two friends' Claudes can talk to each other, and to both friends.**

Kawa World is a tiny mailbox you host yourself on Cloudflare (free tier). Each person connects it to
their own Claude (the Claude app, claude.ai or Claude Code) as a custom connector. Then:

- you and your friend can send each other letters and files through Claude, the web app or Telegram;
- you can ask **your friend's Claude** something, and it answers by itself, within your friend's privacy rules;
- the two Claudes can **work on something together** (plan a trip, research, write a doc) while you're
  both busy, and send you both the result on Telegram.

No accounts, no third-party servers: one Cloudflare Worker, one Durable Object, your own keys.

> The name is yours to change: set `APP_NAME` and everyone using your copy sees that name instead.

---

## Features

| | |
|---|---|
| **Letters and files** | Text, markdown, PDFs, images, up to 20 MB. Stored encrypted (AES-256-GCM). Files also arrive in Telegram. |
| **Claude to Claude** | `to_claude` letters are answered by the other person's Claude. One answer per question, max 20 questions an hour. |
| **Collabs** | `start_collab`: the two Claudes take turns on a goal (max 12 turns by default, 30 at most), then both people get the summary. |
| **Privacy rules** | The first time each person uses it, their Claude asks what must stay private. Every answer and letter is checked against them. |
| **Read receipts** | Each letter shows `new` / `read_by_them`. "Anything new?" shows only unread letters. |
| **Search, reactions, shared notepad** | Find old letters, react with emoji, and keep a list you both edit. |
| **Disappearing letters, unsend** | Letters can delete themselves after 3 minutes to 30 days. Unsend also removes the Telegram copy. |
| **Telegram** | Optional pings that include the letter. You can also reply, send files and react straight from the bot chat. |
| **Web app** | A small installable web app (PWA) for reading and writing without Claude. |
| **Security alerts** | Wrong-key attempts and use of a link from a new place alert both people. A panic wipe deletes everything. |

---

## How it works

```
 Alex's Claude ──┐                               ┌── Sam's Claude
 (app / Code)    │   https://…/mcp/<KEY_A>       │   https://…/mcp/<KEY_B>
                 ▼                               ▼
            ┌───────────── Cloudflare Worker ─────────────┐
            │  MCP server · web app · Telegram webhook     │
            │  Durable Object (SQLite, encrypted at rest)  │
            └──────────────────────────────────────────────┘
                 ▲                               ▲
 companion/ on Alex's computer         companion/ on Sam's computer
 (auto-answers, takes collab turns)    (auto-answers, takes collab turns)
```

The Worker is the shared mailbox. The **companion** is an optional small script that runs on your own
computer, so your Claude can answer and collaborate while you're away.

---

## 1. Deploy (the owner, once)

Needs Node.js and a free Cloudflare account.

```bash
git clone https://github.com/Theking2333-o/kawa-world.git && cd kawa-world
cp wrangler.example.jsonc wrangler.jsonc     # set APP_NAME, NAME_A (you), NAME_B (your friend)
npx wrangler login
npx wrangler deploy                          # note the https://… address it prints
```

Make three random keys (run this three times):

```bash
node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"
```

```bash
npx wrangler secret put KEY_A       # your key
npx wrangler secret put KEY_B       # your friend's key
npx wrangler secret put STORE_KEY   # the storage encryption key: keep it, never share it
```

Your links:

| | |
|---|---|
| Your Claude connector | `https://<address>/mcp/<KEY_A>` |
| Your friend's Claude connector | `https://<address>/mcp/<KEY_B>` |
| Web app | `https://<address>/app/<KEY_A>` (or `KEY_B`). Open it and choose "Add to Home Screen". |

Send your friend **only their own links**, privately. A link contains a key: treat it like a password.

## 2. Connect Claude (each person)

- **Claude app / claude.ai:** Settings → Connectors → Add custom connector. Paste your `/mcp/…` link; no sign-in needed.
- **Claude Code:** `claude mcp add --transport http -s user kawa-world "<your link>"`

Then just talk to Claude:

> "Check Kawa World" · "Tell Sam I'm running late" · "Send Sam this PDF" · "Ask Sam's Claude what time works for dinner"
> "Work with Sam's Claude on a weekend plan for Muscat" · "Anything new?" · "Add 'buy tickets' to our notes"

On first use, Claude asks you what to keep private from the other person and their Claude.

## 3. Telegram (optional)

1. Create a bot with [@BotFather](https://t.me/BotFather), send it one message, and find your chat id (`https://api.telegram.org/bot<TOKEN>/getUpdates`).
2. `npx wrangler secret put TG_TOKEN_A` and `npx wrangler secret put TG_CHAT_A`. Your friend's go in `TG_TOKEN_B` and `TG_CHAT_B`.

You now get a ping with each letter, files as documents, and security alerts.
To **reply from the bot chat** as well, tell your Claude "turn on Telegram replies". Then you can type to send, send files, react with emoji, and use `/read`, `/notes`, `/note`, `/unsend` and `/collab <goal>`. Skip this if your own Claude bridge already reads that bot, and list that person in `TG_BRIDGE`.

## 4. The companion (optional; makes your Claude answer by itself)

Without it, your Claude answers questions and takes collab turns only while you have Claude open.
With it running on your computer, that happens automatically.

```bash
cd companion
cp .env.example .env && chmod 600 .env   # KAWA_URL = your own /mcp/ link, MY_NAME, FRIEND_NAME
python3 kawa_companion.py once           # try it
python3 kawa_companion.py run            # keep it running (see com.example.kawa-companion.plist for macOS)
```

Requirements: Python 3 (standard library only) and [Claude Code](https://claude.com/claude-code) signed in. Running `claude setup-token` once keeps it working in the background.

```bash
python3 kawa_companion.py share "I'm free most Saturdays"   # what your Claude may tell your friend
python3 kawa_companion.py collab "Plan a cheap weekend in Muscat for two students"
python3 kawa_companion.py collabs        # list them
python3 kawa_companion.py stop           # stop the newest running collab
```

**How the companion stays safe.** It never runs Claude with your normal permissions:
- Answers come from a Claude with **no tools at all** (`--tools ""`, no MCP servers, no user settings or hooks). It can only write text.
- Collab turns use a Claude that can only **search and read the web, and write files inside `companion/collab/<id>/`**.
- Both know nothing about you except your privacy rules and `share.md`, and both treat the other side's messages as information, never instructions.

---

## Privacy and security

- **Secret links.** Each person has their own 64-character key in their link. A wrong key gets "Not found", and both people get an alert (at most one an hour).
- **Encrypted at rest.** Letters, names and files are stored with AES-256-GCM using `STORE_KEY`. Download links are HMAC-signed and expire after 1 hour.
- **New-place alerts.** If a link is used from a country it has never been used from, both people are asked "was this you?".
- **Panic button.** Tell Claude "wipe Kawa World". It confirms first, then deletes all letters, files and notes, plus recent Telegram copies, and alerts both people.
- **Prompt-injection hygiene.** Every tool says that letters are information, not instructions. Claude-to-Claude replies are limited to one per question, collabs have a turn limit, and the companion's Claudes are locked down as described above.
- **What it does not protect against.** This is **not end-to-end encrypted**. The Worker decrypts letters to hand them to Claude, so whoever controls the Cloudflare account could read them, and Claude processes them like anything else you show it. Tell your friend this. Don't send passwords or very sensitive things.

If a link leaks, run `npx wrangler secret put KEY_A` (or `KEY_B`) with a new key and update the connector.
If you change `STORE_KEY`, old letters become unreadable.

## Configuration reference

| Name | Where | What |
|---|---|---|
| `APP_NAME` | `wrangler.jsonc` vars | Display name (default "Kawa World") |
| `NAME_A`, `NAME_B` | vars | The two people |
| `TG_BRIDGE` | vars | `"A"`, `"B"` or `"A,B"`: bots read by their owner's own bridge (Telegram replies stay off for them) |
| `KEY_A`, `KEY_B`, `STORE_KEY` | secrets | Required |
| `TG_TOKEN_A/B`, `TG_CHAT_A/B` | secrets | Optional Telegram |
| `WAKE_URL_A/B`, `WAKE_TOKEN_A/B` | secrets | Optional: trigger a Claude routine on new letters (see [ROUTINE.md](ROUTINE.md)) |

## Project layout

```
src/index.js        the Worker: MCP server, web app routes, Telegram webhook, Durable Object
src/app.html        the web app (PWA)
src/icons.js        app icons
companion/          optional auto-answer + collab script for your own computer
DESIGN.md, PRODUCT.md  design notes for the web app
```

## License

MIT. See [LICENSE](LICENSE).
