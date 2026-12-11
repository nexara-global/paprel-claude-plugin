---
name: review-financials
description: Review a connected company's financial performance, health, trends, risks, and exceptions using the get_financial_insights MCP action and targeted report drilldowns. Use for management summaries, period reviews, financial health checks, performance comparisons, cash or profitability questions, unusual expense review, overdue receivables signals, and requests asking what in the financials needs attention. Do not use for tax, audit, assurance, valuation, solvency opinions, transaction posting, or unsupported forecasts.
---

# Review Financials

Produce a concise, evidence-backed financial review from the connected accounting platform. Start with the enriched financial insight action and drill down only when it materially improves the answer.

## Workflow

### 1. Establish the review period

- Use dates supplied by the user.
- If the request is vague, use the most recent completed calendar month and compare it with the previous period. State this choice.
- Use a custom comparison only when the user supplies or clearly implies one.
- Do not silently mix calendar, fiscal, or year-to-date periods.

### 2. Fetch the review surface

Call `get_financial_insights` with:

- `date_range` for the selected period;
- `compare_to: previous_period` for a normal performance review;
- `include_drivers: true`;
- `include_attention_items: true`;
- `include_reliability: true`.

Do not reconstruct the insight response by calling every underlying report first.

### 3. Check reliability before interpreting

Read `context`, `reliability`, and `warnings` before writing conclusions.

- State the reporting period and currency.
- Mark an in-progress period as partial.
- If confidence is medium or low, name the reasons and narrow the conclusion accordingly.
- Treat missing widgets, widget errors, and failed comparisons as evidence limitations.
- Never replace missing values with assumptions or zeroes.

See [references/financial-insights-contract.md](references/financial-insights-contract.md) when field meaning or drilldown behavior is unclear.

### 4. Prioritize findings

Use the action's `signals`, `checks`, `attention_items`, and `drivers` as the primary evidence.

Prioritize in this order:

1. Reliability or reconciliation failures that undermine the review.
2. High-priority attention items.
3. Material negative performance signals.
4. Material positive changes worth preserving or explaining.
5. Lower-priority observations.

Use the server-provided priority, status, and materiality. Do not invent universal accounting thresholds or present qualitative confidence as a probability.

### 5. Drill down selectively

Call a suggested report only when:

- a high-priority item needs validation or explanation;
- a material change lacks a sufficient driver;
- two insight fields appear inconsistent;
- the user asks for detail; or
- the next decision depends on entity- or account-level evidence.

Prefer the tool named in `suggested_drilldown`, `recommended_actions`, `drivers`, or `drilldown`. Keep drilldowns permission-aware. If a report is unavailable, explain the limitation and continue with supported evidence.

Do not call every available report. Do not perform broad ledger exploration without a specific unresolved question.

### 6. Produce the review

Use the connected product or partner brand only when authoritative context supplies it. Otherwise say “your accounting platform” or omit the product name.

Structure the result as:

1. **Financial snapshot** — period, comparison, currency, headline, and overall health.
2. **What changed** — up to five material findings with amounts or percentages.
3. **What needs attention** — prioritized exceptions, why each matters, and supporting record or tool references.
4. **Recommended next steps** — review or drilldown actions, not claims of completed work.
5. **Reliability and limitations** — partial periods, missing data, warnings, and assumptions.

Keep facts, derived observations, and recommendations distinguishable. Attribute conclusions to returned metrics, signals, checks, drivers, or drilldown results.

## Safety boundaries

- Remain read-only unless the user separately requests and authorizes a supported action.
- Do not characterize the output as an audit, assurance conclusion, tax opinion, valuation, or solvency determination.
- Do not claim causation when the evidence shows only a change or correlation.
- Do not label an expense, client, account, or transaction as fraudulent from a financial signal alone.
- Do not report a suggested or prepared action as completed.
- Escalate contradictory balances, material missing data, and unexplained high-priority exceptions for human review.

## Action handoffs

Keep this skill read-only even when the review suggests operational work. Offer a clearly labeled handoff instead of silently changing scope:

- Overdue receivables: offer a receivables review using aging, client balance, invoice, and payment reports.
- New customer billing: offer a dedicated draft-invoice workflow. Draft creation does not send, post, or record payment.
- Missing expense: offer a dedicated draft-expense workflow.
- Required adjustment: offer a dedicated draft-journal workflow. The available journal creation action creates an unposted manual draft; it does not post a journal.
- Unresolved bank activity: offer banking review or categorization only when supported and separately authorized.

Do not invoke a write action merely because it appears in `recommended_actions`. Confirm the user's exact intent and use a dedicated guarded workflow.

## Completion standard

Complete the review only when it includes the period, currency, material findings, attention items, next steps, and reliability limitations. If the data cannot support a meaningful review, say so directly and identify the smallest missing capability or evidence needed.
