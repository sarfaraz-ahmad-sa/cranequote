<div align="center">

# CraneQuote

### Free crane &amp; machinery rental quotation generator

**Equipment rates → mobilisation → tax → margin → polished PDF quotation. In under a minute.**

[![License: MIT](https://img.shields.io/badge/license-MIT-F59E0B.svg)](LICENSE)
[![No dependencies](https://img.shields.io/badge/dependencies-0-059669.svg)](#)
[![Works offline](https://img.shields.io/badge/works-offline-0F172A.svg)](#)

**🌐 Live tool:** <https://sarfaraz-ahmad-sa.github.io/cranequote/>  
**💻 Source:** <https://github.com/sarfaraz-ahmad-sa/cranequote>

*Made by [Sarfarazahmad](https://github.com/sarfaraz-ahmad-sa)*

</div>

## What is CraneQuote?

CraneQuote is a single-file web tool for crane hire companies, heavy-equipment rental businesses and contractors. It turns a site enquiry into a clean, professional **rental quotation** — with all the numbers a rental manager actually cares about.

No signup, no server, no installation. Everything runs in the browser.

![CraneQuote screenshot](screenshot.png)

## Features

- **Multi-line equipment list** — description, quantity, rate per day and number of days per line
- **Built-in sample catalog** — 50T / 100T / 180T cranes, tower crane, boom lift, generator, hydra, forklift; picking a catalog item auto-fills its sample rate
- **Full rental cost structure** — mobilisation/transport, operator/crew charges, custom "other" charge, discount, tax/GST/WHT (%), advance %
- **Auto totals** — equipment total, subtotal, tax, grand total, advance due, balance on completion
- **Amount in words** — Lakh/Crore numbering with paisa, e.g. *Rupees Nineteen Lakh Seventeen Thousand Six Hundred Twenty Five Only*
- **Private margin insight (on screen only)** — enter your internal cost per equipment-day and see estimated profit &amp; margin in real time. **Never printed** on the client quotation
- **Client-ready A4 quotation** — company header, quote no., date, validity, client &amp; project/site block, commercial terms, equipment table, scope notes, signature line and terms &amp; conditions
- **7 currencies** — Rs (PKR), $ (USD), AED, SAR, ₹ (INR), £ (GBP), € (EUR)
- **Print / Save PDF** — dedicated print stylesheet; only the clean quotation is printed
- **Copy summary** — WhatsApp-friendly text summary of the quote in one click
- **100% private** — no account, no analytics, no network calls; quote data never leaves the browser
- **Works offline** on phone, tablet or desktop

## Quick start

```bash
git clone https://github.com/sarfaraz-ahmad-sa/cranequote.git
cd cranequote
open index.html          # or just double-click the file
```

Or serve locally:

```bash
python3 -m http.server 8000
# http://localhost:8000
```

## How to use it

1. Open the live page on your laptop or phone.
2. Click **Load sample** to see a complete example, then edit any field — or **Clear** and start fresh.
3. Add equipment lines with **+ Add equipment line** or pick from the catalog list. Enter quantity, rate/day and days.
4. Add mobilisation, operator, other charges, discount, tax % and advance %.
5. (Optional) Type your **internal cost / equipment-day** — the top insight strip shows estimated profit &amp; margin. It stays on your screen and is never printed.
6. Click **Print / Save PDF** → choose a printer or *Save as PDF*. Send it to the client on WhatsApp/email.

## How the maths works

```
Equipment total   = Σ (quantity × rate per day × days)
Gross             = Equipment total + mobilisation + operator + other charges
Subtotal          = Gross − discount
Tax               = Subtotal × tax rate %
Total quotation   = Subtotal + tax
Advance required  = Total × advance %
Balance           = Total − advance
Estimated profit  = Subtotal − Σ (quantity × internal cost per day × days)
Margin            = Estimated profit ÷ Subtotal × 100
```

## Files

| File | Purpose |
|---|---|
| `index.html` | The entire app: UI, quotation template, print CSS, JavaScript |
| `favicon.svg` | App icon |
| `screenshot.png` | Preview used in this README |
| `og-card.png` | 1200×630 social share card |
| `LICENSE` | MIT licence |

## Customisation

- **Colours:** change the CSS variables in `:root` at the top of `index.html` (`--brand`, `--blue`, `--ink`, …).
- **Equipment catalog:** edit the `CATALOG` array near the top of the script (names + suggestive rates). Add your own cranes and rates.
- **Default sample:** edit the `SAMPLE` object to match your company and a typical package.
- **Terms:** edit default terms text in `SAMPLE.terms` or type directly in the UI.

## Need the full system?

CraneQuote is the free lead-generation tool. The complete open-source **SEEF Ops** machinery sales CRM — leads, pipeline, follow-ups, distribution, quotations, equipment catalog, team performance, HR &amp; payroll — is live here:

**👉 <https://sarfaraz-ahmad-sa.github.io/seefops-crm/>**

Want a custom branded version, an on-premise setup or a full rental management system for your business? Reach out to [Sarfarazahmad](https://github.com/sarfaraz-ahmad-sa).

## Credits

- Designed and built by **Sarfarazahmad** — © 2026 Sarfarazahmad
- Released under the [MIT License](LICENSE) — please keep this notice so credit travels with the code.

<div align="center"><sub>Free tool by Sarfarazahmad · If CraneQuote helped you win a job, share it with another rental company.</sub></div>
