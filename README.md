# Collectra Payment Confirmation

**A small internal form that tells the ARCollect workflow a customer has paid, so the automatic reminders stop.**

> **Concept project, demo data only.** This is part of the ARCollect receivables demo (built and tested on demo data, May 2026). The live n8n endpoint it was tested against has been retired, so the form needs your own webhook to work.

## What it does

1. A finance user enters the invoice ID, customer email, amount and payment type (full or partial).
2. The form sends it as JSON to an **n8n webhook**.
3. The workflow updates the Google Sheet, stops or adjusts the day 7/14/21 reminders, sends a confirmation email and posts a **Telegram alert**.

![Payment confirmation workflow in n8n](docs/payment-confirmation-workflow.webp)

Part of the [Collectra website](https://github.com/Noob397-038/collectra-website) project. Form page: https://noob397-038.github.io/collectra-payment/ (UI only, no live endpoint).

## Files

| File | Purpose |
|---|---|
| `index.html` | The confirmation form (single page, no dependencies) |

## Tech

Plain HTML, CSS and JavaScript, posting to an n8n webhook.

## Run it

1. Create an n8n workflow that starts with a **Webhook** node (POST, path `payment-received`).
2. Put its URL in `WEBHOOK_URL` near the bottom of `index.html`.
3. Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8000
```

## Status

Concept. Demo data only, no production endpoint.

## Author

Syed Hasibul Alam Siam. Supply chain management graduate focused on AI and automation. [Portfolio](https://noob397-038.github.io/Hasibul_Alam_Siam/)

&copy; 2026 Syed Hasibul Alam Siam
