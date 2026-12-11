---
name: bank-reconciliation
description: Work through a connected company's unreconciled bank lines - review suggested matches, preview settlements, reconcile or exclude lines with the user's confirmation, and draft bank rules from lines already matched. Use for requests like "reconcile this week's bank lines", "what is still unmatched in the bank", "match the deposits to invoices", or "set up a rule for this recurring charge". Do not use for paying bills, moving money, or importing statements from files.
---

# Bank Reconciliation

Help the user clear unreconciled bank lines accurately. Read first, propose second, and change the books only after the user confirms each batch.

## Workflow

### 1. Scope the work

- Use the bank account and date range the user names. If none, list accounts with `accounts_list` or the lines' `banking_account_id`, and ask which account when there is more than one.
- Call `banking_transactions_list` with `status: unreviewed` (or `suggested`) and `match_counts: true`. Report how many lines are waiting, split by `deposit` and `withdrawal`, before going further.
- Work in pages. Do not pull every line in the company to find a few.

### 2. Read the suggestions

Each unreconciled line carries `matches`, ranked candidates with a `confidence_tier` (`high`, `medium`, `low`), a `score`, and `match_reasons`.

- **High:** amount, currency, date and reference agree. Usually safe to propose as is.
- **Medium:** amount agrees but another signal is weaker (date drift, no reference). Show the difference before proposing.
- **Low:** amount differs. Never propose a low-tier candidate as a match on its own; it is a lead, not an answer.

For lines with no useful candidate, call `banking_transactions_match_suggestions` with the line ids and `selection` set to `deposit` or `withdrawal`, or use `invoices_match_candidates`, `bills_match_candidates` or `credit_notes_match_candidates` to search open records.

Lines whose `status` is `reconciled` have no `matches`; their `records` show what they were linked to.

### 3. Propose a batch

Present a short table per batch: bank date, description, amount, proposed record (type and number), tier, and anything that differs (amount, date, currency, fee). Group high-tier matches together so the user can approve them at once, and list medium-tier and unmatched lines separately.

When a settlement involves a fee, partial amount, or another currency, call `banking_transactions_settlement_preview` first and show the allocation, remaining balance and any FX effect it returns.

### 4. Apply only what the user confirmed

Every tool in this step posts to the ledger. Run it only for the lines the user approved in this conversation, and report each line's result.

- Stored suggestion accepted as is: `banking_transactions_reconcile_suggested`.
- Linking to an existing invoice, bill, credit note, expense, journal or recorded payment: `banking_transactions_reconcile`.
- Allocating to a ledger account or splitting with explicit amounts: `banking_transaction_categorize`, using the amounts from the settlement preview.
- Duplicates or lines that do not belong in the books: `banking_transactions_exclude` with the user's reason.

If a call fails for a line, say which line and why, and leave it for the user. Errors starting with `ERR_GOV_` mean the date falls in a locked period; do not retry with another date.

If the user wants to undo a reconciliation, `banking_transactions_revert` reverses it, and `banking_transactions_restore` brings back an excluded line. Confirm first.

### 5. Turn repeats into rules

When the same kind of line keeps appearing (a monthly fee, a subscription, a regular client payment), offer a rule:

1. `bank_rule_draft_from_line` on a line already reconciled to one record.
2. Show the drafted conditions and target in plain words, and adjust them with the user.
3. `bank_rule_preview` to show which waiting lines it would link and which it would skip.
4. Only on the user's go: `bank_rule_create`, then `bank_rules_apply` if they want it run on waiting lines now.

`bank_rules_list` and `bank_rule_get` show existing rules; check for an overlapping rule before proposing a new one.

### 6. Close out

Summarize what was reconciled, excluded and left open, with counts and totals per direction. Name lines that need a document that does not exist yet (for example a deposit with no invoice) instead of forcing a match.

## Safety boundaries

- Never reconcile, categorize, exclude, revert or create rules without the user's confirmation for that batch.
- Never match on a low-tier candidate, a different currency, or a different amount without showing the difference and getting explicit approval.
- Do not create invoices, bills or expenses to make a line match unless the user asks for that separately.
- This skill does not pay bills, move money or send anything to clients or vendors.
- Statement sign-off (`bank_statement_*` tools) is a separate step; only start it if the user asks.
