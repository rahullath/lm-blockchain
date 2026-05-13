# XRPL On-Chain Data — Dune Analytics
**Sources:** Dune queries 7486903, 5306503, 5334110, 5306408
**Date fetched:** May 13, 2026

---

## Transaction Type Breakdown (ALL-TIME, ~81M txs sampled)

| Transaction Type | % of Total | Count |
|-----------------|-----------|-------|
| **Payment** | **54.55%** | 44,332,482 |
| **OfferCreate** (DEX) | **34.42%** | 27,971,824 |
| **OfferCancel** (DEX) | **5.49%** | 4,465,094 |
| AccountSet | 1.62% | 1,319,045 |
| TrustSet | 1.08% | 881,538 |
| NFTokenCreateOffer | 0.83% | 678,371 |
| CheckCash | 0.58% | 473,120 |
| TicketCreate | 0.41% | 331,831 |
| OracleSet | 0.39% | 313,540 |
| EscrowFinish | 0.26% | 208,102 |
| NFTokenCancelOffer | 0.09% | 70,011 |
| NFTokenAcceptOffer | 0.07% | 56,303 |
| NFTokenMint | 0.06% | 47,287 |
| AMMDeposit | 0.03% | 25,998 |
| Other AMM/Escrow/etc | <0.01% each | — |

### Grouped Summary
| Category | % of Total |
|---------|-----------|
| **Payments** | **54.6%** |
| **DEX (OfferCreate + OfferCancel)** | **39.9%** |
| Account management (AccountSet, TrustSet, SetRegularKey) | 2.7% |
| NFT activity (all NFT types combined) | ~1.1% |
| Oracle updates (OracleSet) | 0.4% |
| AMM (all AMM types combined) | ~0.05% |
| Escrow | ~0.3% |

**Key insight:** XRPL is roughly a 55/40 split between payments and DEX trading by transaction count. Despite all the DeFi narrative, AMM activity is only 0.05% of transactions — the AMM is very new and still being adopted. The 40% DEX share shows XRPL is as much a decentralized exchange as a payment network.

---

## Fee Burn Data (Monthly — Dune query 5306503)

| Month | XRP Burned | USD Value (at ~$1.45) |
|-------|-----------|----------------------|
| Nov 2025 | 16,994 XRP | ~$24,641 |
| Dec 2025 | 15,467 XRP | ~$22,427 |
| Jan 2026 | 14,051 XRP | ~$20,374 |
| Feb 2026 | 13,983 XRP | ~$20,276 |
| Mar 2026 | 18,882 XRP | ~$27,378 |
| Apr 2026 | 12,528 XRP | ~$18,166 |
| May 2026 (partial) | 5,643 XRP | ~$8,182 |

**Annualized burn rate (6-month avg):** ~15,317 XRP/month × 12 = **~183,800 XRP/year**
**USD value at $1.45:** ~**$266,500/year** in XRP burned
**Median fee per transaction:** ~0.000012 XRP ($0.0000174 at $1.45)

---

## XRPL Daily Transaction Volume (Dune query 5306408/5306555)

| Date | Transactions | 7-Day Avg |
|------|-------------|----------|
| 2026-05-12 | 1,928,525 | 2,030,394 |
| 2026-05-11 | 2,121,195 | 2,038,298 |
| 2026-05-10 | 1,996,256 | 2,062,323 |
| 2026-05-09 | 1,890,038 | — |
| 2026-05-08 | 2,065,654 | — |
| 2026-05-07 | 2,065,048 | — |

**Cumulative all-time transactions:** **4,415,995,397** (~4.4 billion)

---

## XRPL Ecosystem Metrics (Dune query 5334110 — May 11, 2026)

### Cumulative / All-Time
| Metric | Value |
|--------|-------|
| Total tokens ever created | **2,443,822** |
| Total issuers ever | **2,068,313** |
| Cumulative payment volume | **2.876 trillion XRP** |
| Cumulative DEX XRP-pair volume | **86.4 billion XRP** |
| Cumulative AMM volume | **953 million XRP** |
| Total transactions | ~4.4 billion |

### Daily (Recent — May 11, 2026)
| Metric | Value | Notes |
|--------|-------|-------|
| New tokens created | 1,424/day | Avg ~1,500/day |
| New issuers | 1,293/day | Many likely meme/junk tokens |
| DEX traders | 1,016 | LOW relative to volume |
| DEX pairs active | 320 | |
| DEX tokens traded | 299 | |
| AMM users | 1,829 | |
| AMM pools total | 29,136 | |
| AMM XRP pools | 22,165 | |
| AMM TVL | 27.98M XRP (~$40.6M) | |
| Payment volume | 584.9M XRP (~$848M) | Heavily institutional |

**Critical ratio:** 29,136 AMM pools / 1,016 daily DEX traders = **28.7 pools per daily trader**. This indicates almost all AMM liquidity is idle or routed by bots, not organic retail activity.

---

## ETF Data (xrp-insights.com — May 13, 2026)

| ETF Ticker | Issuer | AUM | XRP Locked |
|-----------|--------|-----|-----------|
| XRP | Bitwise | $354.3M | 240.2M XRP |
| XRPC | Canary Capital | $307.4M | 208.4M XRP |
| XRPZ | Franklin Templeton | $273.2M | 194.4M XRP |
| TOXR | 21Shares | $159.3M | 108.0M XRP |
| GXRP | Grayscale | $71.4M | 48.3M XRP |
| XRPR | REX-Osprey | $56.5M | 39.4M XRP |
| BITW | Bitwise Index Fund | $790.9M total (4.31% XRP) | 23.1M XRP |
| **TOTAL** | **7 ETFs** | **$1,256.3M AUM** | **861.85M XRP** |

**XRP locked in ETFs:** 861.85M XRP = **1.40% of circulating supply** (0.86% of total supply)
**Daily ETF trading volume:** $15.68M

---

## RLUSD Stablecoin (DefiLlama confirmed)

| Chain | Circulating | Share |
|-------|------------|-------|
| Ethereum | $1.152B | 74.2% |
| XRPL | $401.2M | 25.8% |
| **Total** | **$1.553B** | 100% |

**12-month growth:**
| Month | Total Supply |
|-------|-------------|
| May 2025 | $309M |
| Jul 2025 | $578M |
| Sep 2025 | $790M |
| Nov 2025 | $1.26B |
| Jan 2026 | $1.36B |
| Mar 2026 | $1.42B |
| Apr 2026 (peak) | $1.59B |
| May 2026 | $1.55B |

**+263.5% growth in 12 months.** RLUSD is now the third-largest US-regulated stablecoin.

**Structural implication:** RLUSD on XRPL ($401.2M) is **8× larger** than XRPL's DeFi TVL ($50.2M). The stablecoin economy on XRPL is rapidly outpacing its native DeFi ecosystem — the chain is becoming a settlement layer for RLUSD, not a DeFi platform for XRP.
