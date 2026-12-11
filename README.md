# Paprel plugin for Claude

Connect Claude to your Paprel company to review financial performance, reconcile bank lines, follow up receivables and prepare draft invoices. The plugin bundles the Paprel connector with skills that guide Claude through common accounting work.

## What it includes

- **Paprel connector** (`.mcp.json`): the remote MCP server at `https://connect.paprel.com/v1/mcp`. You sign in with your Paprel account (OAuth). Claude can use only the tools your Paprel permissions allow, for the company you choose.
- **`review-financials` skill**: a period review built on the financial insights tool, with report drilldowns only where they explain a finding. Read-only.
- **`bank-reconciliation` skill**: reviews unreconciled bank lines and their suggested matches, previews settlements, and reconciles, excludes or drafts bank rules only after you confirm each batch.
- **`receivables-follow-up` skill**: ranks overdue invoices and clients to follow up, from AR aging, invoice detail and payments received. Read-only; it sends nothing.
- **`draft-invoice` skill**: finds the client and items, shows the invoice for your approval, creates it as a draft and checks it stayed a draft. It never sends, posts or records payment.

## What the connector's tools can change

Most tools only read. 24 tools write to the connected Paprel company, always within the signed-in user's Paprel permissions:

- **Create:** draft invoices, draft expenses and unposted draft journals, plus items and clients. Drafts are not sent or posted until you act in Paprel. Creating a client emails that client an invitation to the Paprel client portal. Invoice lines that reference expenses or timesheets reserve them for the invoice.
- **Bank reconciliation:** import bank lines; reconcile, allocate or exclude lines, which posts to the ledger; undo a reconciliation; restore excluded lines. Match suggestions and settlement previews change nothing.
- **Statement reconciliation:** start, update, complete, void or delete one, and attach a file.
- **Bank rules:** create, update, delete, reorder and run rules, or draft one from a matched line; the first rule listing adds the default rules.

No tool sends invoices, makes payments, moves money, or changes users' access or permissions. The only email sent is the client portal invitation. The skills in this plugin ask for your confirmation before any of these changes.

## What it runs, sends and fetches

The plugin contains no scripts, hooks or local programs. Its only network connection is the Paprel MCP server named above, which Claude calls on your behalf after you sign in. Data you ask about is read from your Paprel company through that server. Changes happen only through Paprel tools you confirm in the conversation.

## Requirements

- A Paprel account with access to at least one company.
- Claude on the web, desktop, Cowork or Claude Code.

## Links

- Documentation: https://paprel.com/documentation
- Support: https://paprel.com/contact
- Privacy policy: https://paprel.com/privacy
- Terms: https://paprel.com/terms

## License

MIT. See [LICENSE](LICENSE).
