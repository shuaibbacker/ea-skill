# Connecting the EA's tools

Do these in order: **CRM → WhatsApp → Gmail → Calendar**. Skip any they don't use. After each one, run its **test** and report ✅ or ⚠️ in one line.

Useful in any step: the `session_connectors_status` tool (if available) lists every MCP server in this session with `connected`, `needs_auth` or `failed`.

---

## CRM (Supabase, read-only)

**What it gives:** contacts, deals, pipeline stages and chat history, so `/followups` knows who's quiet.
**What's blocked:** every write. The database itself refuses them (read-only mode), and the write tools are denied in settings.

### Connect
1. Ask for the **Supabase project ref** (the part of the dashboard URL after `/project/`, about 20 letters). It's not a secret.
2. If the project is **paused** (free tier pauses after inactivity), ask them to restore it in the Supabase dashboard first.
3. Write `.mcp.json` in the EA folder from `../../templates/mcp.json`, with their project ref:
   ```json
   { "mcpServers": { "crm": { "type": "http",
     "url": "https://mcp.supabase.com/mcp?project_ref=<REF>&read_only=true&features=database" } } }
   ```
   `read_only=true` makes every query run in a read-only transaction. Never remove it.
4. Add `"enabledMcpjsonServers": ["crm"]` to `.claude/settings.json`.
5. **Sign in:** the server only loads when Claude Code starts in this folder. Ask them to:
   - type `/mcp` **in this session's message box** (exactly `/mcp`, with the slash), pick **crm**, and approve the Supabase sign-in in the browser;
   - if `/mcp` doesn't open a server list here, or `crm` still shows `needs_auth` afterwards: open a terminal in this folder, run `claude`, type `/mcp`, sign in to **crm** there, exit, then **restart this session** so it loads the saved sign-in.
   Each session keeps its own sign-in state; a sign-in done in a different session or folder doesn't count until this one restarts.

### Test (all three must pass)
1. **Row counts.** List tables (`mcp__crm__list_tables`, verbose), then count rows in the main ones, for example:
   `select (select count(*) from contacts) contacts, (select count(*) from deals) deals, (select count(*) from messages) messages;`
   Report the numbers. If everything is 0, tell them plainly: the CRM is connected but empty, so `/followups` will rely on `context/clients.md` and WhatsApp.
2. **Read-only proof.** Run an update that changes nothing, on a real table, for example
   `update contacts set name = name where false;`
   It **must fail** with `cannot execute UPDATE in a read-only transaction`. If it succeeds, **stop**, tell them immediately, delete `.mcp.json`, and don't continue with the CRM.
3. **Queries.** Write `context/crm-queries.md`:
   - If the schema has `contacts`, `deals`, `pipeline_stages`, `conversations` and `messages` (the wacrm / crmwaai WhatsApp CRM schema), copy `../../../followups/references/crm-queries.md` as is.
   - Otherwise write two queries from their real columns (`list_tables` verbose): **Q_ACTIVE_DEALS** (open deals or leads with stage, contact name, phone, email and last activity time) and **Q_CONTACT_ACTIVITY** (per contact: last message, who sent it, when). SELECT only.
   - Run both. Postgres checks column names even on empty tables, so "ran with no error" proves the columns are right. Fix and re-run until they do.

### Deny rules for the CRM
Add to `permissions.deny`: `mcp__crm__apply_migration`, `mcp__crm__deploy_edge_function`.
If they also have the **Supabase claude.ai connector** (tool names like `mcp__<id>__execute_sql` where the server is "Supabase"), it is **not** read-only: deny its `execute_sql`, `apply_migration`, `deploy_edge_function`, `create_project`, `pause_project`, `restore_project`, `create_branch`, `delete_branch`, `merge_branch`, `reset_branch`, `rebase_branch` so the EA can only use the read-only `crm` server.

### No Supabase CRM?
Skip all of the above. `context/clients.md` becomes the roster; tell them to keep phone numbers and emails there.

---

## WhatsApp (WhatsApp Web, read-only, through Claude in Chrome)

**What it gives:** who wrote last in each chat and when.
**What's blocked:** by rule, the EA never types into a message box or clicks send. The only thing it may type is a name or number into the **search** box.

### Connect
- It must be their **real Chrome with the Claude in Chrome extension** (tools named `mcp__claude-in-chrome__*`). The Claude desktop app's **built-in browser does not work**: WhatsApp blocks it.
- In Chrome, open `https://web.whatsapp.com` and link it to their phone (WhatsApp → Linked devices → scan the QR code). For WhatsApp Business, link the Business app.
- Keep Chrome open with the extension connected whenever they run `/followups`.

### Test
1. Load the Chrome tools in one ToolSearch call (`tabs_context_mcp`, `tabs_create_mcp`, `navigate`, `get_page_text`, `find`, `computer`, `tabs_close_mcp`, `browser_batch`).
2. Open a **new tab**, go to `https://web.whatsapp.com`, wait ~10 seconds (it's slow to load; if a screenshot times out, wait and retry).
3. `get_page_text`: a chat list = ✅. A QR code = not linked yet. Ask them to scan it, then retry.
4. **Search check:** type the digits of one number from the visible chat list (no spaces, no `+`) into the search box and confirm the chat comes up. This proves number search works, so later "No chats found" really means no chat.
5. Clear the search box and **close your tab**.
Tell them: opening a chat marks it as read on their phone too.

---

## Gmail (connector)

**What it gives:** the latest email thread with each contact; saving **drafts** in Gmail; and, if email sending is on, **sending** follow-ups the owner has approved one by one.
**What's blocked:** forwarding, trashing, deleting, marking spam. Sending and replying are either **ask-first** (sending on) or **blocked** (sending off).

### Connect
Ask them to connect **Gmail** in Claude: claude.ai → Settings → Connectors (or the Connectors menu in the desktop app), then come back. It may need a new session to appear.

### Find the tool names and set the permissions
Connector tool names include an account-specific id, for example `mcp__1a2b3c4d-…__search_threads`. Find the real prefix with ToolSearch (for example `gmail search_threads`) or `session_connectors_status`. Then, for every one of these that exists for that prefix:
- **Always deny** (`permissions.deny`): `forward`, `trash_message`, `trash_thread`, `delete_message`, `delete_thread`, `delete_draft`, `delete_label`, `mark_message_spam`, `mark_thread_spam`, and any other tool whose name contains `forward`, `trash`, `delete` or `spam`.
- **Send tools** (`send_message`, `send_draft`, `send_email`, `reply`, `reply_all`, and any other tool whose name contains `send` or `reply`):
  - email sending **on** → put them in `permissions.ask`, so Claude Code asks the owner before every single send, on top of the chat approval. Never put them in `allow`.
  - email sending **off** → put them in `permissions.deny`.
- If the deny list from an earlier setup blocks the send tools and sending is now on, move them from `deny` to `ask` (deny always wins over ask).
- If the connector has **no** send tool at all, tell the owner: emails can only be saved as Gmail drafts for them to send; set `email sending: off`.

### Test
Search their recent threads (for example `newer_than:7d`, 5 results) and report how many came back. Don't open personal emails beyond that. **Don't send a test email**; the first real send happens in `/followups`, with their approval.

---

## Google Calendar (connector)

**What it gives:** meetings with a contact in the last 3 days or next 7 (anyone with one isn't nudged).
**What's blocked:** creating, changing, deleting or responding to events.

### Connect
Same place as Gmail: connect **Google Calendar**.

### Deny
Find the prefix the same way and deny: `create_event`, `update_event`, `delete_event`, `respond_to_event`, plus any tool whose name contains `create`, `update`, `delete`, `move` or `respond`.

### Test
List events for the next 7 days and report the count. Note the calendar's time zone in `CLAUDE.md`.

---

## When something won't connect
- **`needs_auth`**: only the person can sign in (`/mcp`, or Connectors). If it stays `needs_auth` after signing in, restart the session.
- **`failed`**: try reconnecting once (Reconnect in `/mcp`, or the `reconnect_session_connector` tool for a claude.ai connector). If it still fails, skip it and note it in `CLAUDE.md`.
- Never work around a missing connector with another tool that can write (for example a non-read-only database connector).
