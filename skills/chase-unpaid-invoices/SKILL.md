---
name: chase-unpaid-invoices
description: Help a trades or home-service shop on NoMissedJobs collect money it's owed. Use when the owner asks "who owes me", "unpaid invoices", "overdue", "chase payments", "collections" or "quotes waiting for an answer". Lists unpaid invoices and open quotes by priority and drafts short, polite reminder texts for the owner to send.
---

# Chase unpaid invoices

Help the owner get paid without souring the relationship.

## Steps

1. Call `list_unpaid_invoices` (keep `include_open_quotes` on unless the owner only wants invoices).
2. Show the total owed first, then the invoices sorted by days overdue, oldest first: customer, invoice amount, days overdue, and whether the customer says they've already paid.
3. Group them:
   - **Says paid:** the customer reports paying. Suggest the owner check their bank or e-Transfer before chasing.
   - **1 to 14 days overdue:** a friendly nudge.
   - **15 to 45 days:** a firmer reminder with a clear ask.
   - **Over 45 days:** suggest a phone call instead of a text.
4. For quotes waiting more than 7 days, suggest a short check-in.
5. If the owner wants more detail on one invoice, call `get_job` with its job.
6. When the owner asks, draft reminder texts. Each one:
   - one or two sentences, friendly, no threats or legal wording
   - names the work and the amount owed, as the tool returned it
   - signed with the shop's name (ask for it if you don't know it)
   - ready to paste; the owner sends it from their own phone or NoMissedJobs

If the NoMissedJobs tools aren't available, tell the owner to connect NoMissedJobs first and stop.

## Rules

- Nothing here sends texts, emails or invoices, and nothing takes or moves money. You only draft.
- Don't add late fees, interest or payment deadlines unless the owner asks for them.
- Use the amounts exactly as the tool returns them, in Canadian dollars.
- Don't guess a customer's phone number or email.
