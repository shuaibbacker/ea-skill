---
name: add-leads
description: Add clients or leads to the EA's roster (context/clients.md) from a typed list, a Google Sheet link (for example form responses) or a CSV file, so /followups can match them on WhatsApp and Gmail. Use when the owner says "/add-leads", "add these leads", "add my clients", pastes a Google Sheets link or a CSV of contacts, or says "import my sign-ups".
user-invocable: true
---

# /add-leads

Adds people to `context/clients.md`. **Read-only on the source**: never edit the sheet or file.

## 1. Read the source
- **Typed list:** one per line, `Name | Project or interest | Channel | Phone or email | Currency | Notes`.
- **Google Sheet link:** open it in the owner's **real Chrome via Claude in Chrome** (they're signed in there; the built-in browser and web fetch can't see private sheets). Take the spreadsheet id and the `gid` from the link and open
  `https://docs.google.com/spreadsheets/d/<id>/gviz/tq?tqx=out:html&gid=<gid>`
  in a **new tab**: it shows the sheet as a plain table. Read it with `get_page_text`, then **close the tab**. No download needed.
- **CSV / Excel path:** read the file.

## 2. Check what it is before adding
Tell the owner in 2–3 lines what the source actually is (for example "6 sign-ups for your masterclass form, 21–28 Oct, not clients"), and show a short table: name, phone, email, one useful detail. Point out:
- missing country codes (assume the default from `CLAUDE.md`, and say so);
- likely typos in emails (for example `@gamil.com`);
- anyone **already** in `clients.md` or the CRM (update, don't duplicate);
- anyone who matches a WhatsApp chat you've already seen.

Then ask: **"Add them as <section name>?"** (for example "Masterclass leads"). Storing other people's contact details needs the owner's OK; don't write before the yes.

## 3. Write
Add a section to `context/clients.md` (or extend an existing one): Name · Phone (with country code) · Email · Added (`YYYY-MM-DD`) · Interest / source · Notes (typos to check, existing chats). Add one line above the table saying where the list came from. Mark unknowns `TODO(<owner first name>)`, for example an event date or status.

If the folder is a git repo, commit just `context/clients.md` (local only; never push client data).

## 4. Next
Offer to run `/followups` so the new people get checked and drafted.
