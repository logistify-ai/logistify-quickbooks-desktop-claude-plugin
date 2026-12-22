# Logistify for QuickBooks Desktop: Claude plugin

This plugin lets you do everyday bookkeeping in a QuickBooks Desktop company file by asking Claude. It connects Claude to QuickBooks Desktop through [Logistify](https://logistify.ai) and adds six skills, which are written steps that Claude follows for a whole job. It is made for accountants, bookkeepers, and business owners who use QuickBooks Desktop.

## What you can ask for

| Skill | What it does | Changes QuickBooks? |
|---|---|---|
| `get-started` | Shows what needs attention today: cash, late invoices, bills, undeposited payments, and low stock | No |
| `create-reports` | Runs a report, checks it, and shows it as a table, a page, or a chart | No |
| `collect-overdue-invoices` | Ranks who to contact, writes reminders for you to send, and records payments that arrive | Only after you say yes |
| `pay-bills` | Compares bills with the cash available, points out vendor credits, and records payments | Only after you say yes |
| `match-bank-statement` | Compares a bank statement with your books and records what is missing | Only after you say yes |
| `month-end-review` | Checks a month and lists what to fix before you close it | Only after you say yes |

You can ask in your own words, or type a skill's name, such as `/logistify-quickbooks-desktop:pay-bills`. For example:

- What needs my attention in QuickBooks today?
- Who should I chase for payment, and can you write the reminder?
- I have about $500 for bills this week. What should I pay?
- Here is my December bank statement. What is missing from QuickBooks?
- Review last month before I close it.

## What you need

- A Logistify account with your QuickBooks Desktop company file connected. [Talk to Logistify](https://logistify.ai/get-started/) to set this up.
- QuickBooks Desktop and its Web Connector open on the company's Windows computer while you work.
- **Assistant Connectors** turned on for your company in Logistify, under Settings, then Features.

When you connect, sign in with your Logistify login and choose your company. Tick **Allow changes** only if Claude should be able to save records. Without it, Claude can only read. If you already added the Logistify connector in Claude, it uses the same address, so you do not need a second connection.

## What it does not do

- It updates your books. It does not move money at a bank, charge a card, or send email.
- It cannot finish a bank reconciliation, apply a credit to an existing bill or invoice, or set the closing date. Claude tells you when a step has to be done in QuickBooks itself.
- It does not read the QuickBooks bank feed.

## What it connects to and sends

The plugin contains written instructions and one web page template. It runs no programs on your computer and contains no passwords or keys. It connects to one service, `https://mcp.logistify.ai/quickbooks-desktop/mcp`, which is run by Logistify. What Claude reads from QuickBooks through that service is sent to Anthropic so that Claude can answer you. A report page that Claude makes for you holds the figures from that report, so share it with care.

To stop access, remove the plugin in Claude, or disconnect the assistant in Logistify under Settings.

Read the [privacy policy](https://logistify.ai/privacy/) and [terms](https://logistify.ai/terms/), or [get support](https://logistify.ai/support/).

## License and credits

This plugin is available under the [Apache License 2.0](LICENSE). Using it needs a Logistify account, which is a separate paid service.

The approach was adapted from Intuit's open-source plugin for QuickBooks Online. See [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md). QuickBooks is a trademark of Intuit Inc. Logistify AI is an independent company and is not affiliated with or endorsed by Intuit or Anthropic.
