# Financial insights contract

Read this reference only when interpreting `get_financial_insights` fields or choosing a drilldown.

## Request

`date_range` is required as `YYYY-MM-DD,YYYY-MM-DD`.

Use `compare_to` as:

- `none` for a point-in-time review;
- `previous_period` for the immediately preceding equivalent period;
- `custom` with `compare_date_range` for a user-defined comparison.

Keep `include_drivers`, `include_attention_items`, and `include_reliability` enabled for a normal financial review.

## Response

- `headline`: compact statement of the leading change or concern.
- `key_takeaways`: server-generated evidence summaries.
- `executive_summary`: overall health and concise summary.
- `recommended_actions`: next steps with attention or tool references; these are not completed actions.
- `context`: current and comparison periods plus reporting currency.
- `metrics`: revenue, expenses, net income, balance-sheet totals, cash movement, and receivables totals when available.
- `signals`: current values, changes, direction, status, and materiality.
- `checks`: deterministic reconciliation or consistency checks.
- `attention_items`: prioritized exception queue with codes, reasons, and suggested drilldowns.
- `drivers`: compact expense drivers and their drilldown report when available.
- `reliability`: source health, missing widgets, widget errors, and qualitative result confidence.
- `warnings`: failed comparisons, missing source data, and other limitations.
- `drilldown`: supported report tools and intended uses.

Null and absent values mean evidence is unavailable. Do not interpret them as zero.

## Standard drilldowns

- `income_statement_report`: revenue, expenses, and profit detail.
- `balance_sheet_report`: assets, liabilities, equity, and balance checks.
- `trial_balance_report`: validation by ledger account.
- `ar_aging_summary_report`: receivables exposure and collection priority.
- `expenses_by_category_report`: expense composition and category drivers.
- `cash_flow_report`: operating, investing and financing cash movement.
- `ap_aging_summary_report`: payables exposure by vendor.

Additional permission-visible tools may appear in recommended actions or drivers. Prefer returned tool guidance over a memorized tool list.

## Interpretation rules

- Treat server calculations and checks as authoritative for this review surface.
- Use report drilldowns to explain or validate; do not silently replace the insight metrics with independently recalculated totals.
- Disclose when a comparison failed or the selected period is partial.
- Treat confidence as evidence completeness, not the probability that a financial conclusion is correct.
- Use the response's priority and materiality fields instead of inventing fixed thresholds.
