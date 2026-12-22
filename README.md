# Logistify for QuickBooks Desktop

Do everyday bookkeeping in a QuickBooks Desktop company file by asking Claude. Made for accountants, bookkeepers, and business owners.

## What you can ask for

| Job | What Claude does | Changes QuickBooks? |
|---|---|---|
| Daily overview | Shows cash, late invoices, bills, undeposited payments, and low stock | No |
| Reports | Shows a report as a table, a page, or a chart | No |
| Overdue invoices | Ranks who to contact, writes reminders for you to send, and records payments that arrive | Only after you say yes |
| Bills | Compares bills with the cash available, points out vendor credits, and records payments | Only after you say yes |
| Bank statements | Compares a statement with your books and records what is missing | Only after you say yes |
| Month-end review | Checks a month and lists what to fix before you close it | Only after you say yes |

For example:

- What needs my attention in QuickBooks today?
- Who should I chase for payment, and can you write the reminder?
- I have about 500 dollars for bills this week. What should I pay?
- Here is my December bank statement. What is missing from QuickBooks?
- Review last month before I close it.

## Limits

- It updates your books. It does not move money at a bank, charge a card, or send email.
- It cannot finish a bank reconciliation, apply a credit to an existing bill or invoice, or set the closing date. Claude tells you when a step has to be done in QuickBooks itself.
- It does not read the QuickBooks bank feed.

## Your data

Claude reads and saves QuickBooks records through a service run by Logistify, for companies that are Logistify customers. Logistify is a separate paid service. What Claude reads is sent to Anthropic so that Claude can answer you. A report page holds the figures from that report, so share it with care.

## Credits

Available under the Apache License 2.0. The approach was adapted from Intuit's skills for QuickBooks Online, as the third-party notices explain. QuickBooks is a trademark of Intuit Inc. Logistify AI is an independent company and is not affiliated with or endorsed by Intuit or Anthropic.
