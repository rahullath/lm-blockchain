# Priority Status
**Last updated:** May 13, 2026 — 4am. Deadline 5pm today.

---

## DONE ✅

### Data Collection
- [x] XRP market data — CoinGecko live: price, MCap, 1yr high/low, ATH, supply, FDV
- [x] XRP Feb 1 2026 reference data — $1.64, MCap $99.94B
- [x] XRPL chain fees — DefiLlama: $542/day, $1.03M/yr, P/F ratio ~86,700×
- [x] XRPL TVL — DefiLlama: $49.83M
- [x] XRPL DEX volume — 30d $148.6M, 24h $3.63M
- [x] Daily transactions — Dune: ~2.1M avg/day (100-day dataset)
- [x] Daily active users — Dune: ~17K avg/day (100-day dataset)
- [x] Validator data — XRPScan API: 185 total, ~34-35 UNL
- [x] Amendment data — XRPScan API: PermissionedDEX active, SingleAssetVault pending
- [x] Rich list / wealth distribution — XRPScan: Gini ~0.87, top 10 = 28-30%
- [x] Competitor comparison — Stellar, Solana, Ethereum (DefiLlama + CoinGecko)
- [x] Developer activity comparison — 4 vs 86 vs 171 commits/4wk
- [x] RLUSD data — $1.538B total, $386M on XRPL (defillama-report.md)
- [x] ETF flows — $1.35B cumulative, Goldman Sachs $153.8M (defillama-report.md)
- [x] Investor list — a16z, Pantera Capital, Blockchain Capital (CoinGecko)
- [x] Institutional events — JPMorgan+Mastercard May 6, Archax £100M, ODL $100B

### Research Files
- [x] research/xrp/market-data.md
- [x] research/xrpl/chain-data.md
- [x] research/xrpl/governance.md
- [x] research/competition/comparison.md
- [x] research/failure.md
- [x] research/news/key-events.md

---

## DONE ✅ (continued)

### Report
- [x] research/report-draft.md — ~3,000-word report COMPLETE

### Report Sections Checklist (all 8 required + ID card)
- [x] Crypto ID Card (table — page 1)
- [x] 1. Project (whitepaper summary)
- [x] 2. Purpose (problem, differentiation)
- [x] 3. Financial Analysis (fees, P/F ratio, market data, decoupling)
- [x] 4. Monetary Policy (supply, burns, escrow)
- [x] 5. Team & Community (founders, accounts, wealth dist, developer activity)
- [x] 6. Investors, Partnerships & Competition
- [x] 7. Roadmap (amendments, execution track record)
- [x] 8. PR & Marketing
- [x] Conclusion (critical findings, recommendations)
- [x] Harvard references

## TODO 🔲
- [ ] Review draft, adjust word count if needed, submit

---

## New Data Added (May 13 update)

| Metric | Value | Source |
|--------|-------|--------|
| TX type: Payments | 54.55% | Dune 7486903 |
| TX type: DEX (OfferCreate+Cancel) | 39.91% | Dune 7486903 |
| TX type: AMM | 0.05% | Dune 7486903 |
| Monthly XRP fee burn avg | ~15,317 XRP/mo (~$22K) | Dune 5306503 |
| XRPL total tokens ever | 2,443,822 | Dune 5334110 |
| Cumulative payment volume | 2.876 trillion XRP | Dune 5334110 |
| Daily DEX traders | ~1,000–2,000 | Dune 5334110 |
| AMM pools | 29,136 | Dune 5334110 |
| ETF total AUM | $1,256.3M (7 ETFs) | xrp-insights.com |
| ETF XRP locked | 861.85M XRP | xrp-insights.com |
| RLUSD total | $1.553B (+263.5% in 12mo) | DefiLlama |
| RLUSD on XRPL | $401.2M (25.8%) | DefiLlama |
| RLUSD on Ethereum | $1.152B (74.2%) | DefiLlama |
| XRPL TVL peak | $105M (Jul 2025) | DefiLlama |
| XRPL TVL now | $50.2M (-52% from peak) | DefiLlama |
| DEX annual volume | $2.158B | DefiLlama |

## Data I Decided NOT to Fetch (and why)

- XRPScan /metrics current totals → endpoint returns 2013-era time series; insufficient time to paginate to latest entries; we have equivalent data from Dune and defillama-report.md
- Bithomp specific endpoints → returned 404; data adequately covered by XRPScan balances
- CoinGecko news → /news endpoint returned 0 items; covered by defillama-report.md synthesis
- Dune gas fees by type → queries timed out; chain-level fee data from DefiLlama is sufficient
- SWIFT volume raw API → public-facing stats cited directly from published reports ($5T/day)
- Token Terminal → limited XRPL coverage; DefiLlama is primary source

---

## Key Numbers to Use in Report (Quick Reference)

| Metric | Value | Source |
|--------|-------|--------|
| XRP price (reference Feb 1 2026) | $1.644 | CoinGecko |
| Market cap (Feb 1 2026) | $99.94B | CoinGecko |
| Global rank | #5 | CoinGecko |
| 1yr high / low | $3.56 / $1.22 | CoinGecko |
| ATH | $3.65 (Jul 18, 2025) | CoinGecko |
| Circulating supply | 61.80B XRP | CoinGecko |
| Max supply | 100B XRP | CoinGecko |
| Ripple-controlled | ~38–42B XRP | Multiple |
| Annual fees (1yr) | $442,430 | DefiLlama /overview/fees/xrpl |
| P/F ratio | ~226,000× (at Feb 1 MCap) | Calculated |
| DEX annual volume | $2.158B | DefiLlama /overview/dexs/xrpl |
| XRPL TVL peak (Jul 2025) | $105M | DefiLlama historical |
| XRPL TVL current | $50.2M (-52% from peak) | DefiLlama historical |
| Chain TVL | $49.83M | DefiLlama |
| DEX volume 30d | $148.6M | DefiLlama |
| Daily transactions (avg) | ~2.1M | Dune |
| Daily users (avg) | ~17,000 | Dune |
| TX/user ratio | ~120× | Calculated → bot signal |
| Validators (UNL) | 34–35 | XRPScan |
| Total validators | ~185 | XRPScan |
| RLUSD supply | $1.538B | defillama-report |
| ETF inflows | $1.35B | defillama-report |
| ODL volume | $100B+ | defillama-report |
| XRP dev commits 4wk | 4 | CoinGecko |
| Stellar dev commits 4wk | 86 | CoinGecko |
| Solana dev commits 4wk | 171 | CoinGecko |
| Gini coefficient | ~0.87 | XRPScan balances |
