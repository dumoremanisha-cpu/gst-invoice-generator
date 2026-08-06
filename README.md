# GST Invoice Generator

A single-page GST invoice generator built for MJ India Ltd. Fill in client and line item details, GST auto-calculates (CGST+SGST or IGST), and download a professional PDF — no login, no database, no backend.

## Features

- **Seller details** — locked to MJ India Ltd's business name, address, GSTIN, and logo
- **Client details** — name, address, GSTIN (validated to the real 15-character GSTIN format)
- **Line items** — add/remove rows, each with Service/Description, HSN/SAC, Qty, Rate, and an auto-calculated Amount
- **GST Settings** — Intra-State (CGST+SGST) or Inter-State (IGST), with a selectable GST rate (0/5/12/18/28%)
- **Auto calculation** — Subtotal, CGST/SGST or IGST, and Grand Total update live as you type
- **Invoice number** — auto-generated per financial year (e.g. `INV-2026-27-001`), editable if needed
- **Invoice date** — auto-filled to today, editable
- **Bank & Payment Details** — saved in your browser (`localStorage`) so you don't retype them each time
- **Notes / Terms & Conditions** — freeform per-invoice notes
- **New Invoice** — resets client details, line items, and notes for the next invoice, without touching your saved bank details
- **PDF download** — one click, renders exactly as shown on screen (₹ symbol included), with validation that blocks the download until required fields are filled in

## Tech Stack

- Single HTML file (HTML + CSS + JS — all in one file, no build step)
- [jsPDF](https://github.com/parallax/jsPDF) + [html2canvas](https://html2canvas.hertzen.com/) (CDN) — used together to render the invoice into a PDF
- Deploy target: [Vercel](https://vercel.com)

## Running locally

This is a static file — no install, no build. Just open it, or serve it locally:

```bash
python -m http.server 8000
```

Then visit `http://localhost:8000/index.html`.

## Deploying to Vercel

**Recommended (auto-deploys on every push):**

1. Push this repo to GitHub.
2. On [vercel.com](https://vercel.com), sign in with GitHub, click **Add New Project**, and import the repo.
3. Vercel auto-detects it as a static site — no build command needed. Click **Deploy**.

**Quick alternative (no GitHub needed):**

```bash
npx vercel login
npx vercel --prod
```

## Notes

- Bank & Payment Details and the invoice-number counter live in your browser's `localStorage` — they're per-browser/device, not synced. Opening the deployed site on a different browser means re-entering bank details once.
- Business identity (name, address, GSTIN, logo) is intentionally hardcoded in `index.html`, not user-editable in the UI — this is a personal tool for MJ India Ltd, not a multi-user product.
