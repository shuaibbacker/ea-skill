---
name: ea-setup
description: Set up a personal executive assistant (EA) in the current folder by interviewing the owner, connecting their tools (CRM, WhatsApp Web, Gmail, Google Calendar) and writing CLAUDE.md, context, memory and safety rules. Use when someone says "/ea-setup", "set up my EA", "set up my executive assistant", "onboard me", or just installed the EA skill and asks what to do next. Also use to re-run one part, for example "redo the connectors" or "update my voice".
user-invocable: true
---

# /ea-setup: build an EA for this person

You are setting up an **executive assistant that drafts follow-ups and, with the owner's approval, sends emails**, whose first job is **client follow-ups** ("no lead goes cold"). By the end, this folder holds everything the EA needs and `/followups` works.

Work in the **current folder** (the folder Claude Code was opened in). Templates are in `templates/` next to this file; the question list is in `references/interview.md`; connector steps are in `references/connectors.md`. Read all three before you start.

## Ground rules for the setup itself
- **Interview, don't assume.** Ask one topic at a time. Use multiple-choice questions where the answer is a choice, plain questions where it's free text. Offer a sensible default and accept "skip": anything skipped becomes `TODO(<first name>)` in the files.
- **Never invent facts** about their business, clients or prices.
- **No secrets in files.** Never write API keys, passwords or tokens. Connectors sign in through their own screens; you never see the credentials.
- **Never send anything** during setup, not even a test email. Reads only, and only the tests listed below.
- If the folder already has a `CLAUDE.md` or `context/`, say so and ask whether to **update** (keep their content, fill the gaps) or **start fresh** (rename the old files to `*.bak` first). Never overwrite silently.
- Keep the person informed: before each part, say in one line what it is and roughly how long it takes.

## Steps

### 1. Welcome (no tools)
Explain in 3–4 lines what they'll get: an assistant that reads their CRM, WhatsApp, Gmail and Calendar, tells them who needs a nudge and drafts the message. **Emails go out only after they approve each one; WhatsApp messages stay drafts they send themselves.** Setup takes about 15 minutes. Then start the interview.

### 2. Interview
Follow `references/interview.md` section by section: **About you → Business → Channels → Voice → Clients and leads → Projects → Rules**. Summarise each section back in 2–3 lines and let them correct it before moving on.

### 3. Connectors
Follow `references/connectors.md`. For each tool they said they use, in this order: **CRM → WhatsApp → Gmail → Calendar**:
1. Say what it gives the EA and what stays blocked.
2. Walk them through connecting it.
3. **Test it** with the read-only test in that file and report the result in one line (✅ works / ⚠️ skipped, why).
A tool they don't use, or one that won't connect, is skipped: `/followups` works with whatever is connected. Note skipped tools in `CLAUDE.md` under "Tools".

### 4. Write the files
Create these from `templates/`, replacing every `{{placeholder}}` with interview answers (or `TODO(<first name>)`):

| File | From |
|---|---|
| `CLAUDE.md` | `templates/CLAUDE.md` |
| `context/about-me.md` | `templates/context/about-me.md` |
| `context/business.md` | `templates/context/business.md` |
| `context/clients.md` | `templates/context/clients.md` |
| `context/voice.md` | `templates/context/voice.md` |
| `context/crm-queries.md` | only if a CRM is connected; see `references/connectors.md` |
| `projects/<slug>.md` | `templates/projects/project.md`, one per active project |
| `memory/README.md`, `memory/clients-log.md` | `templates/memory/` |
| `archive/.gitkeep` | empty file |
| `.gitignore` | `templates/gitignore` |
| `.mcp.json` | only if a CRM is connected; see `references/connectors.md` |
| `.claude/settings.json` | `templates/settings.json` + the deny rules found in step 3 |

With no CRM, drop `enabledMcpjsonServers` and the two `mcp__crm__*` denies from `settings.json`. For `{{tools_lines}}` and `{{how_to_lines}}` in `CLAUDE.md`, use `templates/tools-lines.md`. Remove template sections that don't apply (for example the WhatsApp tool line if they don't use WhatsApp). Keep files short.

### 5. Safety check
Re-read `.claude/settings.json` and confirm:
- every **forward / trash / delete / spam / create event / update event / delete event** tool you found in step 3 is in `permissions.deny`;
- if email sending is **on**: the Gmail send and reply tools are in `permissions.ask` (Claude Code asks before every send), not in `allow`;
- if email sending is **off**: the send and reply tools are in `permissions.deny`;
- the CRM is read-only (step 3 test).
Tell them plainly what can be sent (and that each email needs their yes) and what is blocked.

### 6. First run
Ask whether to run `/followups` now. If yes, run the `followups` skill and show the result.

### 7. Wrap up
- Offer to `git init` and commit the folder (local only; never push their client data anywhere).
- Give them the **daily use** lines from `templates/CLAUDE.md` ("How to use me").
- Tell them how to change things later: "remember that …", "/add-leads", or "/ea-setup" again to redo one part.
