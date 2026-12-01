# DukaanFlow prototype

A self-contained merchant dashboard prototype with a small Node.js API. It uses fictional seed data for Sri Lakshmi Stores and persists order drafts and reminder drafts in `data.json`.
The dashboard includes cashflow guidance, inventory reorder insights, supplier comparisons, customer reminder drafts, and an “Ask My Business” assistant.

## Run locally

Install Node.js 18 or newer, then from this folder run:

```sh
npm install
npm start
```

Open <http://localhost:4173>. Set the `PORT` environment variable to use a different port.

## API

- `GET /api/health` — server status
- `GET /api/dashboard` — merchant summary and decision inputs
- `GET /api/products` and `GET /api/customers` — seeded records
- `GET /api/orders` — saved draft orders
- `GET /api/imports` — imported transaction totals and recent import history
- `POST /api/ask` with `{ "question": "Can I buy ₹20,000 of stock?" }`
- `POST /api/orders` with `{ "productId": "milk-500" }` (uses its suggested quantity)
- `POST /api/reminders/draft` — prepare customer reminder drafts; it does not send messages
- `POST /api/imports` with `{ "type": "transactions|inventory|receivables", "rows": [...] }` — validate and save CSV rows

Use **Import data** in the sidebar to upload a CSV (up to 700 KB and 500 rows). Required headers:

- Transactions: `date,description,amount,type,channel` (`type`: `income` or `expense`; `channel`: `upi`, `bank`, or `cash`)
- Inventory: `productId,stock,dailySales` (IDs must exist in the Inventory view)
- Receivables: `customerId,balance,daysOverdue` (IDs must exist in the Customers view)

Inventory and receivables update the matching local records. Imported transaction rows are summarized separately and do not alter the current cash balance, since a statement may contain historical activity. Data is persisted locally in `data.json`.

The responses use transparent demo rules and local seed data. No bank, UPI, supplier, WhatsApp, or AI model integration is configured.
