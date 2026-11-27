# CRM queries (read only, run through the `crm` server)

Default queries for the **wacrm / crmwaai WhatsApp CRM** schema on Supabase (tables `contacts`, `deals`, `pipeline_stages`, `conversations`, `messages`, `contact_notes`). Tested against a live database: all columns exist.
Single-owner setup, so there's no `account_id` filter. If your CRM has several accounts, add `where <table>.account_id = '<your account id>'`.

`/ea-setup` copies this file to `context/crm-queries.md` (or writes custom queries there for a different schema). `/followups` reads `context/crm-queries.md` first.

If a query fails on a column name, run `list_tables` (verbose) and fix the copy in `context/`. Never fall back to writing.

## Q_ACTIVE_DEALS
Open deals with their stage, contact and last activity. `last_activity` = the latest of the deal update and the last chat message.

```sql
select d.id            as deal_id,
       d.title,
       d.value, d.currency,
       d.notes          as deal_notes,
       ps.name          as stage,
       c.id             as contact_id,
       c.name           as contact_name,
       c.phone, c.email, c.company,
       conv.last_message_text,
       conv.last_message_at,
       greatest(d.updated_at, coalesce(conv.last_message_at, d.updated_at)) as last_activity,
       extract(day from now() - greatest(d.updated_at, coalesce(conv.last_message_at, d.updated_at)))::int as quiet_days
from deals d
join pipeline_stages ps on ps.id = d.stage_id
join contacts c         on c.id  = d.contact_id
left join conversations conv on conv.id = d.conversation_id
where d.status = 'active'
  and ps.name !~* '(won|lost|closed|completed|cancel)'
order by last_activity asc;
```

## Q_CONTACT_ACTIVITY
Who spoke last in each contact's latest conversation (`customer` = they wrote last, so the ball is in **our** court).

```sql
select distinct on (c.id)
       c.id as contact_id, c.name as contact_name, c.phone, c.email,
       conv.id as conversation_id, conv.status as conversation_status,
       m.sender_type  as last_sender,
       m.content_text as last_message,
       m.created_at   as last_message_at,
       extract(day from now() - m.created_at)::int as quiet_days
from contacts c
join conversations conv on conv.contact_id = c.id
join messages m         on m.conversation_id = conv.id
order by c.id, m.created_at desc;
```

## Q_RECENT_NOTES (optional context for a draft)
```sql
select note_text, created_at from contact_notes
where contact_id = '<contact_id>' order by created_at desc limit 3;
```
