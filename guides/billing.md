# Billing

One pool of minutes for every service, and how each request is counted.

PlotWeaver plans are a pool of **minutes** shared by every service, in the app, the API and the MCP alike. Current prices are always on the [pricing page](https://www.plotweaver.app/pricing).

## How a request is counted

| Service | Counted as | Weight |
|---|---|---|
| Text to speech, streaming or not | Minutes of audio produced | 1x |
| Speech in a cloned voice | Minutes of audio produced | 1x |
| Speech to text, file or real time | Minutes of audio sent | 0.05x |
| Translation | Each 1,000 characters of source text is one minute | 1.5x |
| Dubbing | Minutes of video or recording, once, when the dub is finished | 3x |
| Voice isolation | Minutes of recording, once, when it is finished | 1x |
| Documents (`POST /v1/documents/text`) | Free | |
| Creating a cloned voice | A one-time fee per voice | |

Each request is measured to the second and rounded up to the next second. At 0.05x, one minute from your plan transcribes 20 minutes of audio. A dub or voice isolation job that fails costs nothing.

## Plans

Choose a plan in the app under **Billing**. Paid plans include a monthly pool of minutes, with extra minutes charged at the plan's rate; Pay as you go is prepaid. Payment is by card through Stripe, and receipts are under **Billing > Manage billing**.

| Plan | Price | Minutes included | Extra minutes | Requests per minute |
|---|---|---|---|---|
| Pay as you go | US$0.06 a minute, prepaid from US$10 | none | US$0.06 each | 60 |
| Starter | US$49 a month | 1,000 | US$0.055 each | 300 |
| Growth | US$149 a month | 5,000 | US$0.045 each | 1,000 |
| Business | US$495 a month | 20,000 | US$0.035 each | 2,000 |
| Enterprise | committed use, from US$1,500 a month | agreed | agreed | agreed |

Annual plans are 10% off, paid yearly. Every account starts with a free trial of 100 minutes over 7 days (card on file, nothing charged).

- **Upgrades** take effect immediately, prorated.
- **Downgrades and cancellation** take effect at the end of the billing month.
- **Mid-month charges:** when unbilled usage passes a threshold mid-month, it is charged straight away and taken off the month-end bill.

## When a payment fails

The API keeps working for **7 days** while the card is retried. After that, calls are refused with `402` and `detail.code: "payment_overdue"` until the invoice is paid. With no active plan and no credit left, calls get `402` with `billing_setup_required`.

## Seeing your usage

The app shows usage by service, language, model, day and API key. The same data is available to your code:

```bash
curl "https://api.plotweaver.app/v1/usage/summary?start=2026-11-01&end=2026-11-30" \
  -H "X-API-Key: $PLOTWEAVER_API_KEY"
```

It returns totals (requests, failed requests, characters, audio seconds, voices cloned, cost, languages used) and breakdowns `by_product`, `by_service`, `by_model`, `by_language`, `by_day` and `by_key`. `GET /v1/usage/report.pdf` with the same query downloads it as a PDF.

## Enterprise

Committed volume, dedicated capacity, custom voices and invoicing on terms: write to [info@plotweaver.app](mailto:info@plotweaver.app).
