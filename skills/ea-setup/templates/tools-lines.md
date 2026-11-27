# Lines for `{{tools_lines}}` and `{{how_to_lines}}` in CLAUDE.md

Use only the ones for tools that are connected. For a skipped tool, add `- **<Tool>:** not connected (<reason>). Run /ea-setup to add it.`

## {{tools_lines}}
- **CRM:** MCP server `crm` = Supabase project `{{project_ref}}`, connected **read-only** (`.mcp.json`, `read_only=true`). Queries in `context/crm-queries.md`.
- **WhatsApp:** WhatsApp Web (`https://web.whatsapp.com`) in **{{owner_first_name}}'s real Chrome via Claude in Chrome** (`mcp__claude-in-chrome__*`). The built-in browser does NOT work (WhatsApp blocks it). Read only: open a new tab, read, close it. The only thing you may type is a name or number in the search box. Never type into a chat or click send.
- **Gmail / Google Calendar:** Claude connectors on {{google_account}} (time zone {{time_zone}}). Read, plus Gmail drafts. Email sending {{email_sending}}: when on, send and reply are ask-first in `.claude/settings.json` and need {{owner_first_name}}'s yes in chat for each email; when off, they're blocked. Forwarding, trashing and calendar changes are always blocked.

## {{how_to_lines}}
- The first time (and if it ever says the CRM needs sign-in): type `/mcp`, pick **crm**, and approve the Supabase sign-in. If it still isn't connected, restart the session.
- Keep Chrome open with the Claude extension connected if you want WhatsApp included.
