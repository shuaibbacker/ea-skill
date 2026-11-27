# Interview questions

Ask in this order. One section at a time; summarise back, let them correct, then move on. Anything skipped becomes `TODO(<first name>)`.

## 1. About you → `context/about-me.md`
- Your name, and what the EA should call you.
- Solo, or do you have a team? (If a team: the EA still works only for you.)
- City / country and **time zone** (for example Asia/Kolkata).
- Usual working hours.
- Where does your time go? (multiple choice, pick several: client chats and calls · building / delivery · sales and proposals · content and marketing · admin and invoicing)
- How do you like answers? (default: short, most important thing first, give a recommendation, then follow my call)

## 2. Business → `context/business.md`
- Business / brand names, and which one goes on proposals.
- What you sell (services, products, packages). Typical price ranges if they're happy to share; otherwise `TODO`.
- Markets and money: currency and tax for each market (for example India: ₹ + 18% GST; UAE: AED + 5% VAT).
- Who sets prices? (default: only you. The EA never quotes, discounts or changes a price; it can repeat a price only if it's already in the CRM or a sent proposal.)
- Your own products, if any, with a one-line status each.

## 3. Channels → `CLAUDE.md` "Tools" + `context/about-me.md`
Multiple choice, pick all that apply:
- **WhatsApp** (Business app or personal) → read via WhatsApp Web in their Chrome
- **Gmail** → Gmail connector
- **Google Calendar** → Calendar connector
- **A CRM** → which one? (Supabase-based CRM, other, or none / a spreadsheet)
- Calls / Google Meet (no connector needed; the Calendar covers meetings)
- Something else (note it; no connector yet)

Then: **which channel do clients use most?** (that becomes the default draft style)

## 4. Voice → `context/voice.md`
- Language(s) for drafts (default: English).
- Tone (multiple choice: friendly and casual · warm but professional · formal).
- Emoji on WhatsApp? (default: light, like 👍 🙂; none in email)
- Email sign-off (for example "Name, Company").
- **Paste 2–3 real messages you've sent clients** (any channel). Put them in `voice.md` under "Real examples". These matter most: without them drafts sound generic. If they skip, leave a `TODO`.

## 5. Clients and leads → `context/clients.md`
Offer three ways (multiple choice):
1. **Type them in**: one per line, `Name | Project | Channel | Phone or email | Currency | Notes`.
2. **A Google Sheet or CSV**: they paste the link or path; read it as in the `add-leads` skill (never edit the sheet).
3. **They're all in my CRM**: just list the 2–5 most important by name, so the EA has context the CRM lacks.

For each person the **phone number (with country code) or email is what matters most**: it's how the EA matches them across WhatsApp, Gmail and the CRM. Group them into sections (for example "Clients", "Leads", "<Event> sign-ups").

Ask before saving other people's contact details: "These will be stored in this folder on your computer. OK?"

## 6. Projects → `projects/<slug>.md`
- Active projects, one line each: client, what it is, stage, what you're waiting on (from them or from you).
- Create one note per project from `templates/projects/project.md`. Finished projects go in `archive/` later.

## 7. Rules → `CLAUDE.md` "Rules"
Ask first (multiple choice):
- **Email sending:** "Send emails after I approve each one" (default) · "Drafts only, I'll send myself". Write the answer into `CLAUDE.md` as `email sending: on` or `off`.

These are fixed; read them out and confirm:
- **Approval before anything goes out.** Emails are sent only after the owner says yes to that exact email (recipient, subject, text) in the chat. The EA never sends invites, and never types into a WhatsApp chat (WhatsApp is drafts only).
- **CRM is read-only.**
- **Never promise dates, deadlines or prices** in a draft without asking first.
- **Only draft to known contacts** (in the CRM or `clients.md`).
- **On demand only.** Nothing runs on a schedule unless they ask.

Ask only:
- **Quiet threshold** (default: flag at 3+ days quiet; 3–4 days = due, 5+ = overdue).
- Anyone the EA must **never** draft to, or topics it must never raise.
