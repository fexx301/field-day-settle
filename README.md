# Field-day Settle

**Telegraph Hackathon Season II, Apps entry.** A contractor's fee for weather-dependent field work waits in a Solana devnet escrow. The app buys the recorded day twice through Telegraph (WEATHER_FORECAST_VERIFY_GENERAL, each call paid with Solana devnet x402): once on the ranked route and once from another operator's miner as a cross-check. Code then releases, refunds or holds the fee, and every step is auditable from its transaction and two Telegraph signal hashes.

- Live: <https://oathcastcourt.duckdns.org/field-day-solana/> · saved hold: <https://oathcastcourt.duckdns.org/field-day-solana/?job=fds-f01866a67411>
- Setup guide: [docs/field-day-solana.md](docs/field-day-solana.md) · evidence: [artifacts/field-day-solana](artifacts/field-day-solana)
- Code: `payment-canary/src/field-day-solana.ts`, `payment-canary/src/field-day-solana-page.ts`
- Demo: <https://youtu.be/3HX8RLlP9QE>

This repository is a standalone copy of [fexx301/oathcast](https://github.com/fexx301/oathcast), where OathCast's apps and miners are developed together; it carries the full history. Related apps, each with its own repository: [Field-day review](https://github.com/fexx301/field-day-review), [Field-day Watch](https://github.com/fexx301/field-day-watch), [Gold Rush](https://github.com/fexx301/oathcast).

---

## About this repository

This repository is a full copy of [fexx301/oathcast](https://github.com/fexx301/oathcast), so it also contains
OathCast's Miners and other apps. For this app you only need:

- `payment-canary/src/field-day-solana.ts` (booking, the two paid readings and settlement), `field-day-solana-page.ts` (the page)
- `docs/field-day-solana.md` (setup guide) and `artifacts/field-day-solana/` (all four jobs, transactions and audits)

Run the app's checks (Node 22.5 or later):

```bash
cd payment-canary
npm ci
npm run check   # type-check and the full test suite
```

OathCast's Miners (64173–64176), their evidence and the project history are described in the
[oathcast README](https://github.com/fexx301/oathcast#readme).
