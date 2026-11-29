# EA: an executive assistant for Claude Code

Your first job for it: **no lead goes cold.**

It reads your CRM, WhatsApp Web, Gmail and Google Calendar, tells you who needs a nudge (and who is waiting on *you*), and writes a message for each person in your voice.
- **Email:** it sends the ones you approve. You see the To, Subject and full text first, say which to send, and Claude Code asks you once more before each one goes out.
- **WhatsApp:** drafts only. You copy and send them yourself.

Prefer drafts only? Choose that during `/ea-setup` and sending is blocked completely.

## Install

Make a folder for your EA, open a terminal in it, then install the skills.

**Option A: skills CLI (installs into this folder)**
```powershell
mkdir "My EA"; cd "My EA"
npx skills add shuaibbacker/ea-skill
claude
```

**Option B: Claude Code plugin (available in every folder)**
Inside Claude Code:
```
/plugin marketplace add shuaibbacker/ea-skill
/plugin install ea@ea-skill
```

Then, in Claude Code in your EA folder, type:
```
/ea-setup
```

## What `/ea-setup` does (about 15 minutes)
1. **Interviews you**: who you are, your business, markets and currency, channels, how you write (paste 2–3 real messages), your clients and leads, active projects.
2. **Connects your tools**, one at a time, and tests each:
   - **CRM** (Supabase): connected **read-only**. It proves this by running an update that must fail.
   - **WhatsApp Web**: read through your real Chrome with the **Claude in Chrome** extension (the desktop app's built-in browser is blocked by WhatsApp).
   - **Gmail** and **Google Calendar**: Claude connectors. Sending and replying are ask-first (or blocked, if you choose drafts only); forward, trash, delete and calendar changes are always blocked.
3. **Writes your EA folder**: `CLAUDE.md`, `context/` (about you, business, clients, voice), `projects/`, `memory/`, `.mcp.json` and `.claude/settings.json` with the safety blocks.
4. Offers a first `/followups` run.

Skip any tool you don't use. It works with whatever is connected.

## Commands
| Command | What it does |
|---|---|
| `/ea-setup` | First-time setup, or redo one part ("redo the connectors", "update my voice") |
| `/followups` | Who needs a nudge, why, and a message for each; sends the emails you approve. Or just ask "who do I need to chase?" |
| `/add-leads` | Add clients or leads from a typed list, a Google Sheet (for example form responses) or a CSV |

Say "remember that …" and it adds the fact to `memory/clients-log.md`.

## What it will never do
- Send an email you haven't approved in the chat, or email someone who isn't in your CRM or client list.
- Forward, trash or delete email, or send calendar invites.
- Type into a WhatsApp chat.
- Write to your CRM.
- Promise dates, deadlines or prices in a draft without asking you.
- Draft to someone who isn't in your CRM or client list.
- Run on a schedule (only when you ask).
- Put passwords, API keys or tokens in any file.

## What you need
- [Claude Code](https://claude.com/claude-code) (terminal, desktop app or IDE).
- Optional, per tool: a Supabase project for your CRM; Chrome with the Claude in Chrome extension and WhatsApp Web linked; the Gmail and Google Calendar connectors in Claude.
- Node.js only for Option A (`npx`).

## CRM queries
`/followups` ships with queries for the **wacrm / crmwaai WhatsApp CRM** schema (`contacts`, `deals`, `pipeline_stages`, `conversations`, `messages`). For any other Supabase schema, `/ea-setup` reads your tables and writes matching read-only queries to `context/crm-queries.md`.

## Troubleshooting
- **CRM says it needs sign-in**: type `/mcp`, pick **crm**, sign in. If it still isn't connected, restart the session (each session loads the sign-in when it starts).
- **WhatsApp shows a QR code**: link WhatsApp Web in Chrome (phone → Linked devices).
- **Supabase project paused** (free tier): restore it in the Supabase dashboard.

## License
MIT. See [LICENSE](LICENSE).
