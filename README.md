# dreytools-chat

Chat UI — split-pane messaging app for drey tools.

**Live:** https://chat.dreytools.com
**CF project:** `dreytools-chat`

## What it has

- Sidebar with contacts, avatars, last-message preview, unread badges, status dots (online/away/offline)
- Tabs: All / Unread / Groups
- Search (real-time filter)
- Thread pane: day separator, message bubbles (in/out), delivered checkmarks, timestamps, typing indicator
- Composer with attach icon, auto-grow textarea, cyan circular send button (disabled until valid)
- Auto-reply mocks per contact (Dottie, Kevin, Amanda, ABS group, Luis, Ryan)
- Mobile: single-pane — tap contact to open thread, back arrow to return
- Desktop: both panes visible side-by-side
- Safe-area insets for notch/home bar
- iOS zoom-blocker (16px inputs)
- Enter to send on desktop, shift+enter for newline

## Intended homes

Can fold into either:
- **Dottie web chat** — phone AI agent's web channel (complement to SMS)
- **ABS Club community** — Skool-killer community messaging

Decision pending — either home can adopt this UI wholesale.

## Mock contacts (6)

- Dottie (AI agent) — call logs + actions
- Kevin (1BB partner) — deal close updates
- Amanda (client) — creative queue
- ABS Club General (group) — builder channel
- Luis Carrillo (partner) — tech collabs
- Ryan M. (VE) — weekly check-in

## Stack

Pure HTML + CSS + vanilla JS. Zero dependencies.

## Deploy

```bash
wrangler pages deploy . --project-name dreytools-chat --branch main
```
