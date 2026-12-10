---
name: who-owes-me
description: Use when the user asks who owes them money, what invoices are unpaid or overdue, how receivables age, or asks for follow-up wording to send a client.
---

# Who Owes Me (Receivables & Follow-Up)

Help the owner see who still owes money, how long each balance has been open,
and draft a calm, direct follow-up message if they want one.

## Steps

1. Call `whats_outstanding` to get unpaid invoices, open balances, and aging.
2. If the user asks about a specific client or wants full invoice history
   (including drafts or paid invoices), call `list_invoices` and `list_clients`
   as needed.
3. Present the answer cleanly:
   - Lead with the **total outstanding** and how many invoices are open.
   - Group or sort by **age** (oldest / most overdue first), showing client
     name, project name, invoice number, amount due, and days outstanding.
   - Call out anything past 30 days or past its due date clearly without
     being dramatic.
4. If the user asks for a follow-up email or text for a client:
   - Draft short, polite, neighborly wording fit for a small-business owner
     writing directly to a homeowner or GC — naming the project, invoice
     number, and exact balance from ScribeLine.
   - Remind them that ScribeLine's assistant connection is read-only, so they
     will send the message themselves and record payment on the Desk once it
     lands.
