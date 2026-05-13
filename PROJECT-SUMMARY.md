# XRP/XRPL Crypto Report — Project Summary
**Module 39698 — Blockchain, Financial Applications and Cybersecurity**
**University of Birmingham MSc FinTech | Dr Francesco Pierangeli**
**Assignment:** 3,000-word individual crypto report on XRP/XRPL
**Reference date:** 1 February 2026

---

## Final Deliverable

**`research/report-draft.md`** — the 3,000-word report, complete.

Sections: Crypto ID Card (page 1) → Project → Purpose → Financial Analysis → Monetary Policy → Team & Community → Investors/Partnerships/Competition → Roadmap → PR & Marketing → Conclusion → 19 Harvard references.

---

## Directory Structure

```
lm-blockchain/
├── CLAUDE.md                         # Project brief, thesis, data sources, execution plan
├── PROJECT-SUMMARY.md                # This file
├── .env                              # API keys (NOT in git)
│
├── data/                             # Raw data and reference documents
│   ├── blockchain-assignment.txt     # Full assignment brief + marking rubric (from Canvas)
│   ├── defillama-report.md           # PRIMARY DATASET — 1,800-line synthesis of live API data
│   │                                 # fetched May 13 2026: prices, TVL, fees, RLUSD, ETFs, ODL
│   ├── defillama-report.pdf          # PDF version of same
│   ├── competition.txt               # Competitor comparison: XRPL vs Stellar/Solana/ETH/SWIFT
│   ├── xrp-v-xrpl.txt                # Terminology guide: XRP ≠ XRPL ≠ Ripple (critical distinction)
│   ├── ripple-whitepaper.md          # 2012 Ripple Protocol Consensus Algorithm (Schwartz et al.)
│   ├── ripple-whitepaper.pdf         # PDF version
│   ├── ripple-whitepaper-pt2.md      # 2018 updated analysis (Chase & MacBrough, arXiv:1802.07242)
│   ├── xrpl-report-plan.md.md        # Section-by-section report plan with EQS/UGS/FVS scaffold
│   ├── XRPL-initial-thoughts.md      # Theoretical framing: surveillance capitalism, neoliberalism
│   ├── resources.txt                 # All API endpoints, rate limits, key notes
│   ├── defi.txt                      # DefiLlama API documentation (free tier)
│   ├── xrpl-to-key.txt               # XRPL.to API key
│   └── context.md                    # Session context notes
│
├── module-content/                   # Lecture slide PDFs (University of Birmingham)
│   ├── W1 - A Primer on Crypto-6.pdf
│   ├── W2 - Cryptography-4.pdf
│   ├── W3 - Cybersecuirty-7.pdf
│   ├── W4 - Bitcoin, A Deep Dive-4.pdf
│   ├── W5 - The Ethereum Ecosystem-3.pdf
│   ├── Week 6 - Stablecoins, De-Fi and CBDC.pdf   ← RLUSD, TVL, CBDC competition
│   ├── W7 - Cryptoecon & Digital Asset-1.pdf       ← fBFT, trilemma, NVT, Metcalfe, tokenomics
│   └── W8 - Web3, Interoperability and NFTs.pdf
│   └── transcripts/                  # Auto-captioned lecture recordings (8 sessions)
│       ├── Tue Jan 20 2026 ...        # W1
│       ├── Tue Jan 27 2026 ...        # W2
│       ├── Tue Feb 03 2026 ...        # W3
│       ├── Tue Feb 10 2026 ...        # W4
│       ├── Tue Feb 17 2026 ...        # W5
│       ├── Tue Feb 24 2026 ...        # W6 — RLUSD in stablecoins table; stablecoin mechanics
│       ├── Tue Mar 03 2026 ...        # W7 — XRP/Ripple named as fBFT example; assignment guidance
│       └── Tue Mar 10 2026 ...        # W8
│
└── research/                         # All collected data + final report
    ├── report-draft.md               # ★ FINAL 3,000-WORD REPORT
    ├── priority.md                   # Task tracker (complete)
    ├── complete-research.md          # Narrative synthesis of all data
    ├── failure.md                    # Risk factors, critiques, structural weaknesses
    ├── VISUALS-GUIDE.md              # Instructions for all figures/charts/screenshots
    │
    ├── xrp/
    │   └── market-data.md            # CoinGecko live + historical data; supply; ETF flows
    │
    ├── xrpl/
    │   ├── chain-data.md             # DefiLlama: TVL, fees, DEX volume, RLUSD
    │   ├── dune-data.md              # Dune: tx types, fee burns, daily tx/users, ecosystem stats
    │   └── governance.md             # XRPScan: validators, UNL, amendments, rich list
    │
    ├── competition/
    │   └── comparison.md             # Full competitor table: XRPL/Stellar/Solana/ETH/SWIFT
    │
    ├── news/
    │   └── key-events.md             # JPMorgan-Mastercard settlement; SEC; ETFs; Archax
    │
    ├── defi/                         # (empty — defi data folded into chain-data.md)
    │
    └── module-content/               # PDF-to-markdown conversions (via Gemini 2.5 Flash)
        ├── W7 - Cryptoecon & Digital Asset-1.md    ← Most cited: fBFT, trilemma, NVT, Metcalfe
        └── Week 6 - Stablecoins, De-Fi and CBDC.md ← RLUSD rank 42, TVL, CBDC threat
```

---

## Data Sources — What Was Fetched and Used

### CoinGecko API (`CG-*` key in .env)
**Used for:** Price history, 1-yr high/low, ATH, supply, developer stats, sentiment, investor info
**Key calls made:**
- `/coins/ripple` → live snapshot (price, rank, MCap, FDV, supply, dev commits)
- `/coins/ripple/history?date=01-02-2026` → Feb 1 2026 reference price ($1.6437, MCap $99.94B)
- `/coins/ripple?tickers=false&market_data=true&community_data=true&developer_data=true` → dev stats

**Key figures used in report:**
| Metric | Value |
|--------|-------|
| Price (Feb 1 2026) | $1.6437 |
| Market cap (Feb 1 2026) | $99.94B |
| 1-yr high | $3.56 |
| ATH | $3.65 (Jul 18, 2025) |
| 1-yr low | $1.22 |
| Circulating supply | 61.80B XRP |
| XRP dev commits (4 weeks) | 4 |
| Stellar dev commits (4 weeks) | 86 |
| Solana dev commits (4 weeks) | 171 |
| Sentiment bullish | 87.85% |

### Dune Analytics MCP (`DUNE_API_KEY` in .env)
**Used for:** On-chain transaction data — the most reliable source for actual XRPL activity
**Queries executed:**
- Query 7486903 → TX type breakdown (81M sampled transactions)
- Query 5306503 → Monthly XRP fee burns (Nov 2025–Apr 2026)
- Query 5306408 → Daily transactions and active addresses (100-day dataset)
- Query 5334110 → Ecosystem stats (AMM pools, cumulative volumes, DEX traders)

**Key figures used in report:**
| Metric | Value |
|--------|-------|
| Avg daily transactions | ~2.1M |
| Avg daily active addresses | ~17,000 |
| TX/user ratio | ~120:1 |
| TX type: Payments | 54.6% |
| TX type: DEX (OfferCreate+Cancel) | 39.9% |
| TX type: AMM | 0.05% |
| Monthly fee burn avg (6 months) | 15,317 XRP/month |
| Annualised fee burn | ~183,800 XRP/year |
| Fee burn USD value (at Feb $1.64) | ~$302,000/year |
| P/F ratio (MCap/annual fees) | ~333,000× |
| AMM pools | 29,136 |

### DefiLlama (free, no key)
**Used for:** TVL, DEX volume, competitor comparison, RLUSD supply, chain fees overview
**Endpoints:**
- `/v2/chains` → chain TVL
- `/overview/dexs/xrpl` → DEX volume
- `/overview/fees/xrpl` → fee data (CAUTION: only recently started tracking XRPL; incomplete)
- `/stablecoins` → RLUSD supply
- Competitor chains: Stellar, Solana, Ethereum

**CAUTION on DefiLlama fees:** `total1y` = $55,787 for XRPL. This is NOT a full year — DefiLlama only recently began indexing XRPL fees. `totalAllTime == total1y` proves incomplete history. **Do not use this as the annual fee figure.** Use Dune on-chain burn data instead ($302K/year).

**Key figures used in report:**
| Metric | Value |
|--------|-------|
| XRPL TVL | $50.2M |
| XRPL TVL peak (Jul 2025) | ~$105M |
| XRPL DEX volume 30d | $148.6M |
| RLUSD total supply | $1.553B (+263.5% YoY) |
| RLUSD on XRPL | $401.2M |
| RLUSD on Ethereum | $1.152B |
| Stellar TVL | $199M |
| Ethereum TVL | $45.2B |

### XRPScan API (`https://api.xrpscan.com/api/v1/`)
**Used for:** Validator data, balance distribution, amendment voting
**Endpoints called:**
- `/validators` → validator list, UNL composition
- `/balances` (manually analyzed) → top wallet concentration, Gini coefficient
- `/amendments` → amendment voting status

**Key figures used in report:**
| Metric | Value |
|--------|-------|
| Total validators | ~150+ |
| UNL validators | 34–35 |
| Ripple validators on UNL | 1 |
| Top 10 addresses % of supply | 28–30% |
| Top 100 addresses % of supply | 55–60% |
| Gini coefficient | ~0.87 |
| PermissionedDomains (XLS-80) | Activated Feb 4, 2026 (31/34 votes) |
| PermissionedDEX (XLS-81) | Activated Feb 18, 2026 (28/34 votes) |
| TokenEscrow | Activated Feb 12, 2026 (30/34 votes) |
| SingleAssetVault | Pending — 9/35 votes |
| LendingProtocol | Pending — 8/35 votes |

### xrp-insights.com (manual)
**Used for:** XRP ETF tracker data
**Key figures used in report:**
| Metric | Value |
|--------|-------|
| ETF AUM | $1.256B (7 ETFs) |
| XRP locked in ETFs | 861.85M XRP |
| Cumulative net inflows | $1.35B |
| Apr 2026 ETF inflows | $83.83M (record month) |
| Goldman Sachs position | $153.8M (Q4 2025 13F) |

### SEC EDGAR (manual)
**Used for:** Goldman Sachs institutional XRP ETF position from 13F filings (Q4 2025)

### Ripple press releases (ripple.com)
**Used for:** ODL volume ($100B+), JPMorgan-Mastercard May 6 settlement details

### Module lecture slides (Dr F. Pierangeli, Birmingham Business School, 2026)
**Converted to markdown via:** `lm-visualization` Gemini 2.5 Flash pipeline (`run_blockchain_modules.py`)
**Used for:** 6 in-text citations in the report (20% "use of course material" marking criterion)

| Concept cited | Source | Location in report |
|---------------|--------|-------------------|
| fBFT as one of 5 consensus categories; Ripple/Stellar as implementations | W7, slide 20 | Section 1 (Project) |
| Blockchain trilemma — Ripple near 'Security' vertex | W7, slide 24 | Section 1 (Project) |
| NVT ratio framework (MCap/daily tx volume) | W7, slide 57 | Section 3 (Financial Analysis) |
| Metcalfe Ratio (MCap/DAA²) | W7, slide 57 | Section 3 (Financial Analysis) |
| Won et al. (2021) tokenomics: supply/demand/distribution | W7, slides 1196–1273 | Section 4 (Monetary Policy) |
| CBDC competitive threat to private bridge tokens | W6 | Section 6 (Competition) |
| RLUSD ranked 42nd stablecoin at $1.558B | W6, stablecoins table | Section 6 (Competition) |

### data/defillama-report.md (this session's baseline)
**Status:** Reliable — generated from live API calls in this session (May 13, 2026). Used as the primary data source for RLUSD, ETF flows, ODL volume, and competition data.

### ⚠️ REJECTED DATA SOURCE
**`research/xrp-xrpl-research-folder-defillama-pt2.md`** — AI-generated file (footer: "Generated by LlamaAI / DefiLlama"). Contains fabricated data: YTD return +18.22% (actual: -20.67%), annual fees $1.12M (actual: ~$302K from Dune). **Deleted from project.** Not used in the report.

---

## Key Analytical Arguments in the Report

1. **P/F ratio = ~333,000×** — derived from Dune on-chain burn data (183,800 XRP/year ≈ $302K vs $99.94B MCap). Ethereum P/F ≈ 20–50×. This is the "smoking gun" number.

2. **Net inflation, not deflation** — fee burns (-0.0003%/yr of circulating supply) are overwhelmed by Ripple escrow net releases (+5.8%/yr). Marketing framing of "deflationary" is misleading.

3. **RLUSD displacing XRP** — RLUSD ($401.2M on XRPL) is 8× larger than native DeFi TVL ($50.2M). XRPL can grow without creating XRP demand.

4. **Transaction volume is automated** — 2.1M txs/day with only ~17K active addresses = 120:1 ratio. Not organic retail use.

5. **Ripple ≠ XRP** — $750M share buyback benefits equity holders, not token holders. Structural misalignment.

6. **Stellar paradox** — near-identical tech, better DeFi metrics, 1/16th the market cap. Gap is narrative, not fundamentals.

---

## Report Grading Criteria Addressed

| Criterion | Weight | How Addressed |
|-----------|--------|---------------|
| Presentation | 10% | Clean structure, ID card on page 1, 10 sections, Harvard refs, figures |
| Analysis depth & accuracy | 50% | P/F ratio, NVT, Metcalfe, supply inflation math, all data verified |
| Use of course material | 20% | 6 Pierangeli (2026) citations across 5 sections; frameworks from W6+W7 |
| Critical recommendations | 20% | Investor/policymaker/analyst 3-part conclusion |
