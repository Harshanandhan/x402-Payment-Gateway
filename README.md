# x402 Payment Gateway (learning notes)

**Honesty first:** this repository currently contains **documentation only** (`README.md`, `QUICK_START.md`). There is **no** `backend/`, `frontend/`, tests, or runnable payment code in the tree as of the 2026-09-09 evidence pass.

Older README text described a full Node/React card+UPI gateway (PCI DSS, Apple Pay, refunds, analytics, support email). **Those claims were not backed by files in this repo** and have been removed.

## What x402 actually is

[x402](https://www.x402.org/) is Coinbase’s open protocol that uses HTTP **402 Payment Required** for machine-payable APIs/content with stablecoins (often USDC) across chains such as Base — without traditional user accounts. Facilitators verify and settle payments.

This repo is a **placeholder / learning stub** for that topic in a portfolio — not a production payment processor and not PCI-compliant software.

## Evidence (2026-09-09)

```text
gh api .../git/trees/main?recursive=1
→ only README.md, QUICK_START.md
```

**Proven:** docs-only tree.
**Not proven / not present:** REST API, React dashboard, card processing, webhooks, Railway/Vercel deploy, tests.

## Next real build (optional)

If this becomes a real lab later, ship at least:
- a minimal HTTP 402 challenge/response demo
- facilitator integration against a public testnet
- honest README with a recorded curl transcript

Until then, treat this as **notes**, not a product.

## Author

Harsha Nandhan Reddy — https://github.com/Harshanandhan
