---
name: receivables-follow-up
description: Review a connected company's unpaid invoices and decide which clients to follow up first, using AR aging, client balances, invoice detail and payments received. Use for requests like "who owes us money", "which invoices are overdue", "who should I chase this week", or "how much is past due and for how long". Read-only - it never sends reminders, emails clients, or records payments.
---

# Receivables Follow-up

Give the user a prioritized, evidence-backed list of clients and invoices to follow up. This skill reads only; the user decides and acts.

## Workflow

### 1. Set the as-of date

- Use the date the user gives. Otherwise use today and say so.
- Age by due date for follow-up work: overdue means past its due date. Say when you age by issue date instead.

### 2. Get the overview

Call `ar_aging_summary_report` with `date` and `aging_by: due_date`.

- `bucket_current` is not yet due; the other buckets are days past due. An invoice due on the reporting date itself is not overdue.
- Bucket amounts and `total` are in the company's base currency. The `*_ocy` buckets and `total_fcy` are the documents' own currency and are only meaningful when a client's open invoices and credit notes share one currency.
- Client names are in `client_labels`.

Report the total open, the total overdue, and the share overdue.

### 3. Find the invoices behind the numbers

For the clients that matter (largest overdue, oldest bucket, or those the user names):

- `ar_aging_detail_report` lists each open invoice with its due date and age. Its `document_id` is the invoice id that `invoice_get` takes.
- `invoices_list` with `client` and `status` narrows to one client's invoices.
- `invoice_get` gives the full invoice: lines, `document_payment` history, status history, and `document_net_balance`.
- `payments_received_report` for the recent period shows whether a payment arrived after the aging date.
- `client_balance_report` gives what each client owes as of the date.

Do not fetch every invoice in the company; drill into the clients you are ranking.

### 4. Check before flagging

Before you put an invoice on the follow-up list, check:

- a recent payment or a credit note that already covers it;
- a partial payment, where the balance left matters more than the invoice total;
- a draft or a cancelled invoice, which is not a receivable;
- unreconciled bank deposits that look like this client's payment (`banking_transactions_list` with `direction: deposit`), if the user has banking access. Mention a likely match; do not reconcile it.

### 5. Rank and present

Order clients by what the user cares about. By default: the oldest overdue bucket first, then the largest overdue amount.

For each client show: client, invoices (number, issue date, due date, days overdue, balance), total overdue, last payment date if known, and why it is on the list.

Close with:

- totals by bucket;
- suggested next steps (for example "send a reminder for IN1019", "confirm the 2,400 deposit on 9 Dec is Pacific Crest's"), worded as suggestions, not as things done;
- data limits, such as mixed currencies or missing due dates.

## Safety boundaries

- Read-only. Do not send emails or reminders, create credit notes, record payments, or reconcile bank lines from this skill.
- If the user asks to act, say which step it is and confirm it separately. Bank matching belongs to the bank reconciliation workflow.
- Do not call a client a bad payer or a credit risk from aging alone; report the facts.
- Do not treat a missing value as zero.
