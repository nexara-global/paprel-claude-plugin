---
name: draft-invoice
description: Prepare a draft invoice in the connected Paprel company from the user's description - find the client and items, reuse their prices and taxes, create the draft, and confirm it stayed a draft. Use for requests like "invoice Atlas Bikes for 10 design hours", "bill this client for last month's retainer", or "draft an invoice for the website project". It never sends the invoice, posts it, or records payment.
---

# Draft Invoice

Create one accurate draft invoice the user can review and send from Paprel. Resolve every reference from the company's own records; ask instead of guessing.

## Workflow

### 1. Collect what the invoice needs

From the user's request, identify:

- the client;
- each line: item or service, quantity, and price if the user gave one;
- issue date and due date (or payment terms);
- currency, if it differs from the client's default;
- any reference such as a PO number, or notes.

If something essential is missing (who to bill, what for, or how many), ask once with all the questions together.

### 2. Resolve the client

Call `clients_list` with a name filter. If more than one client matches, show the candidates and ask. If none matches, tell the user; create a new client only if they ask for it (`client_create` sends the client a portal invitation).

### 3. Resolve the items

For each line, call `items_list` with the name or SKU. Use the item's own `sales_price`, `sales_account_id` and sales taxes unless the user gave different terms; say when you override a price.

If no item matches, ask whether to bill it as a one-off line with a description and price, or to create the item first (`item_create`, only on the user's go).

For taxes, use the item's sales taxes. Call `taxes_get_all` only when the user asks for a different tax.

### 4. Show the draft before creating it

Present the invoice back to the user: client, dates, currency, each line (description, quantity, unit price, tax, line total) and the expected total. Create it only after the user confirms.

### 5. Create and verify

Call `invoice_create_draft` with the resolved ids and the confirmed values, keeping the status as draft. The tool's schema lists the accepted fields; do not add fields it does not list.

Then call `invoice_get` with the returned id and check:

- `document_status` is still `draft`;
- the client, lines and total match what the user approved.

Report the draft's number, total and due date, and tell the user it is waiting in Paprel for review and sending.

If the create call fails, quote the reason and do not claim the draft exists.

## Billing expenses or time

A line that references an expense (`expense_id`) reserves that expense for this invoice, and a referenced timesheet (`time_sheet_id`) is marked invoiced. Use them only when the user asks to bill specific expenses or time, and say so in the confirmation step.

## Safety boundaries

- Drafts only. This skill never sends, emails, posts, or records payment for an invoice.
- Never invent client, item, tax or account ids; use the ids the tools return.
- Do not create recurring invoices; recurring schedules are set up in Paprel.
- One invoice per confirmation. For several invoices, confirm each one, or confirm a full list the user has reviewed.
