# CLAUDE.md — XRP/XRPL Crypto Report Project

## What This Project Is

An MSc FinTech assignment (University of Birmingham, module 39698) requiring a **3,000-word crypto report** on **XRP / XRP Ledger (XRPL)**. The submission is individual, worth 70% of the module grade.

**Deadline:** 11 May 2026, 12pm noon (NOTE: today is 13 May 2026 — check with user on extension/late submission status before treating as urgent vs. done).

**Grading weights:** Presentation 10% | Analysis depth & accuracy 50% | Use of course material 20% | Critical recommendations 20%.

---

## Core Thesis (Do Not Deviate From This)

> XRPL is a high-throughput, low-fee, institutionally aligned payment and tokenization L1 that demonstrably processes large transaction volumes — but XRP the token has extremely weak structural links to protocol cash flows, highly concentrated initial ownership, and governance features that favor institutional safety and surveillance over user autonomy. XRP's long-term valuation is driven more by narrative, derivatives, and macro liquidity than by fundamental value capture from XRPL usage.

Separate cleanly:
- **XRPL** = the blockchain (praise: fast, efficient, institutional-grade)
- **XRP** = the token (critique: weak value capture)
- **Ripple** = the company (critique: structural misalignment with token holders, escrow overhang)

---

## Required Report Structure (from assignment brief)

1. **Crypto ID Card** (page 1, table format — see Bitcoin example in `data/blockchain-assignment.txt`)
2. **Project** — whitepaper summary in plain language
3. **Purpose** — problem solved, differentiation, blockchain vs non-blockchain tradeoff
4. **Financial Analysis** — market cap, supply, volume, volatility, patterns (home of EQS/UGS/FVS)
5. **Monetary Policy** — inflationary/deflationary/stagnant, circulating/total/max supply
6. **Team & Community** — wallets, active addresses, wealth distribution, team credentials, founding %
7. **Investors, Partnerships & Competition** — backers, synergies, competitors
8. **Roadmap** — adoption strategy, track record, execution
9. **PR & Marketing** — narrative strategy, social media, traction
10. **Conclusion** — restate findings, critical implications, recommendations

**3,000 words max, 10 pages max. Title page, ToC, bibliography excluded from word count.**

---

## Key Files Reference

| File | Purpose |
|------|---------|
| `data/blockchain-assignment.txt` | Full assignment brief + marking rubric |
| `data/xrpl-report-plan.md.md` | Detailed section-by-section plan with EQS/UGS/FVS framework |
| `data/XRPL-initial-thoughts.md` | Marxist/neoliberal theoretical framework (deep critique angle) |
| `data/defillama-report.md` | **MOST COMPLETE DATASET** — current market data as of May 13, 2026 |
| `data/resources.txt` | All data sources, API tiers, key endpoints |
| `data/competition.txt` | Competitor analysis table (SWIFT, Stellar, Solana, Ethereum, stablecoins) |
| `data/xrp-v-xrpl.txt` | Distinction between XRP / XRPL / Ripple (critical for terminology) |
| `data/defi.txt` | DefiLlama API docs (free tier, no key needed) |
| `data/ripple-whitepaper.md` | Original 2014 Ripple Protocol Consensus Algorithm paper |
| `data/ripple-whitepaper-pt2.md` | 2018 updated analysis (arXiv:1802.07242) |
| `data/xrpl-to-key.txt` | XRPL.to API key: `sEdSyNXzvCBx8CStyJtsphnNtVadHKL` |
| `.env` | All API keys |

### Root Python files (old project — reference only for EQS/UGS concept)
- `score_calculator.py` — old multi-protocol scorer (SQLAlchemy/DB — do not run)
- `improved_eqs_calculator.py` — old EQS calculator (do not run)

---

## API Keys & MCP Tools Available

| Tool | Key/Config | Use For |
|------|-----------|---------|
| **Dune Analytics MCP** | `DUNE_API_KEY` in .env, MCP pre-configured | XRPL on-chain: fees, tx types, active addresses, DEX volume |
| **CoinGecko MCP** | `CG_API_KEY`, skill `coingecko`, coin_id=`ripple` | Price history, market cap, volume, dev stats |
| **XRPScan MCP** | `mcp__xrpscan__getPage` + `searchDocumentation` | Validators, rich list, metrics, amendments |
| **Bithomp API** | `BITHOMP_API_KEY` | Distribution stats, dApp stats, token issuers |
| **CoinMarketCap** | `CMC_API_KEY` | Historical OHLCV, market rank (1 Feb 2026 snapshot) |
| **DefiLlama** | Free, no key | TVL, fees, DEX volume, stablecoins, RWA |
| **XRPL.to** | Key in `data/xrpl-to-key.txt` | DEX, AMM, NFT, token analytics |
| **Gemini API** | `GEMINI_API_KEY` | Convert news/text to structured markdown |
| **xrpscan REST** | `https://api.xrpscan.com/api/v1/` | Direct: /metrics, /validators, /balances, /amendments |

---

## Data Already Collected (Do Not Re-Fetch Unnecessarily)

From `data/defillama-report.md` (as of May 13, 2026):

**Market:**
- XRP price: $1.4378 | Rank #5 | Market cap: $88.9B
- ATH: $3.65 (Jul 18, 2025) → -60.6% from ATH
- 6M high: $2.35 (Jan 6, 2026) | 6M low: $1.22 (Feb 6, 2026)
- 30d return: +8.52% | 180d return: -38.21%

**XRPL Chain:**
- TVL: $49.9M (range: $45.4M–$52.8M over 90d)
- DEX volume 30d: $148.6M ($6.1M/day avg)
- Chain fees 30d: $19,296 (≈ $0.0002/tx avg)
- App fees 30d: $8,910

**Stablecoins:**
- RLUSD total supply: $1.538B | on XRPL: $386M
- RLUSD = 7.7x larger than entire XRPL DeFi TVL

**RWA:**
- DefiLlama-indexed RWA: $39.6M (OpenEden T-Bills) — substantially undercounts real institutional activity
- XRPL ranks #17 globally for RWA

**Institutional:**
- ETF cumulative inflows: $1.35B | ETF AUM: $1.18B
- Goldman Sachs: $153.8M XRP ETF position (largest single institutional holder)
- ODL volume: $100B+ processed, 40+ corridors

**Supply:**
- Total: 100B XRP (all pre-mined)
- Circulating: ~65.78B
- Ripple escrow: ~33.9B | Direct Ripple holdings: 4.562B
- Burned (fees): 14.2M+ XRP total
- Monthly unlock: up to 1B, 60-80% re-escrowed → net ~200-300M/month

**Validators:**
- 150+ total validators | 35+ on default UNL
- Ripple runs 1 validator
- XRPL Foundation + Ripple co-publish dominant recommended validator list

**Competitors (from `data/competition.txt`):**
| Chain | TVL | DEX Vol 30d | Fees 30d | App Fees 30d |
|-------|-----|-------------|----------|--------------|
| XRPL | $49.9M | $148.6M | $19,296 | $8,910 |
| Stellar | $199M | $26.9M | $21,044 | $491,972 |
| Solana | $6.21B | $44.5B | $15.1M | $165.9M |
| Ethereum | $45.2B | $47.3B | $29.5M | $235.3M |

**Key Risk: Value Capture Gap**
- XRPL DEX dominated by stablecoin pairs (RLUSD/XRP) — XRPL can grow without creating XRP demand
- Ripple's $750M share buyback (Mar 2026) repurchases equity, not XRP → structural misalignment
- Supply overhang: ~$290-430M in potential monthly new XRP at current prices

**Key Roadmap Items:**
- XLS-65 Single Asset Vault (passed Mar 2026)
- XLS-66 Lending Protocol (code merged Jan 2026, amendment voting underway)
- Permissioned DEX (PDEX) — credential-verified pools
- Post-quantum cryptography (target 2028)

**Critical Event (May 6, 2026):**
JPMorgan + Mastercard + Ripple + Ondo Finance completed first live institutional cross-border tokenized Treasury settlement on XRPL — 4.2 seconds, settled in RLUSD, routed fiat via Kinexys to DBS Bank Singapore.

**Security Incident:**
April 22, 2025: xrpl.js npm package compromised (CVE-2025-32965, CVSS 9.3) via phished dev credentials — private key exfiltration. Chain itself was not compromised.

---

## What Still Needs to Be Fetched

Priority order for data gaps (fetch only what's needed for the report):

1. **CoinMarketCap** → XRP rank and price as of **1 Feb 2026 11am** (assignment reference date)
2. **CoinGecko** → 1-year price high/low (for crypto ID card), full price chart, developer stats (GitHub commits, contributors)
3. **XRPScan** → Number of accounts/wallets (total), active daily addresses, validator list details
4. **XRPScan /balances** → Rich list: top N addresses % of supply (wealth concentration)
5. **XRPScan /amendments** → Amendment voting history (governance critique evidence)
6. **Dune** → XRPL fee burns over time (monthly), tx type breakdown (payment vs DEX vs NFT vs escrow)
7. **Dune or XRPScan** → New accounts/month over past 12-24 months (UGS)

Lower priority (we likely have enough without these):
- Competitor developer stats (GitHub) — CoinGecko can pull these
- SWIFT volume context — can cite published figures
- Ripple quarterly escrow reports — covered in defillama-report.md

---

## Analytical Framework

**The scoring framework (EQS/UGS/FVS/SPS) is OPTIONAL — abandon it if it adds friction.**
Use it only if it helps organize data cleanly. Otherwise just embed the insight directly in prose.

The key analytical insight is simply:
- Protocol fees ~$231K/year vs $88.9B market cap → P/F ratio ~383,000x (smoking gun)
- Market cap vs TVL: 1,782x
- RLUSD supply ($1.538B) > XRPL DeFi TVL ($49.9M) by 30x → stablecoins route around XRP
- These numbers speak for themselves without needing a scoring label

---

## Crypto ID Card Data (For Report Page 1)

| Field | Value |
|-------|-------|
| Objective | Real-time gross settlement, cross-border payments, institutional tokenization |
| Founders | David Schwartz, Jed McCaleb, Arthur Britto (2011); Ripple Labs est. 2012 |
| Launch date | June 2012 |
| Role of token | Bridge currency, fee payment (burned), DEX liquidity, reserve asset |
| Ticker Symbol | XRP |
| Market cap/Rank | ~$88.9B / #5 (as of May 2026) |
| Price 1 year high/low | [FETCH from CoinGecko] |
| Number of wallets | [FETCH from XRPScan] |
| Validating Nodes | 150+ validators; ~35 on default UNL |
| Traded on | CEX (Binance, Coinbase) + DEX (XRPL native) + CME futures/options + US spot ETFs |
| Transaction purpose | Moving XRP; token issuance; DEX trades; escrow; NFTs |
| Blockchain type | Public/Permissionless (with permissioned subsets via PDEX) |
| Cryptography | Public key; Elliptic curve (secp256k1 and Ed25519) |
| Address type | Secret-key controlled (classic base58 + X-addresses) |
| Hash function | SHA-512 (half) |
| Consensus algorithm | XRP Ledger Consensus Protocol (FBA-variant; not PoW or PoS) |
| Consensus keepers | Validators (no block rewards; institutional/reputational incentives) |
| Block size | Variable; ledger closes every 3–5 seconds |
| Block mining time | N/A — ledger close time: 3–5 seconds |
| Throughput | 1,500 TPS (theoretical); ~10-50 TPS typical |
| Monetary policy | Mildly deflationary (fixed supply, fees burned); effectively near-stagnant |
| Supply mechanism | Pre-mined at genesis (100B XRP); no new issuance; fees burned |
| Reward for consensus keepers | None (no block rewards; validators operate at cost) |
| Supply cap | 100B XRP (decreasing slowly via burns; ~14.2M burned to date) |

---

## Research Folder Structure to Create

```
research/
  xrp/           — Token-specific data (price, supply, ETF, market)
  xrpl/          — Chain-level data (validators, governance, tech, throughput)
  defi/          — TVL, fees, DEX, AMM, RLUSD
  competition/   — Stellar, Solana, Ethereum, SWIFT comparisons
  news/          — Key news/events
  failure.md     — Risk factors, critiques, weak points
  priority.md    — What still needs to be done
  complete-research.md  — Master synthesis document
  report-draft.md       — The actual 3,000-word report (final output)
```

---

## Execution Plan (Sequential Steps)

### Phase 1: Fetch Missing Data (30-60 min)
1. CoinGecko → price history (1yr high/low), market data as of Feb 1, 2026, dev stats
2. XRPScan → total accounts, active addresses, rich list (top 10 addresses % of supply), amendments
3. Dune → XRPL fees by month (12 months), tx type breakdown

### Phase 2: Compute Key Ratios (15 min)
- P/F ratio (market cap / annualized fees)
- Market cap / TVL
- Wealth concentration (top N wallets % of supply)
- Validator composition analysis

### Phase 3: Create Research Folder + Write Synthesis Files (1-2 hrs)
- research/xrp/ — token data
- research/xrpl/ — chain data
- research/failure.md — all critique points with data backing
- research/complete-research.md — synthesized narrative

### Phase 4: Write Report Draft (2-3 hrs)
- Follow structure exactly (10 sections + ID card)
- Neutral language in main body, critical edge in conclusion
- Every major claim backed by a specific data point or citation
- Stay ≤3,000 words

### Phase 5: Final Polish
- Harvard referencing
- Word count check
- Ensure GenAI usage declaration is prepared

---

## Critical Rules / Constraints

1. **Every major claim must have a verifiable data point.** Cite source inline.
2. **Language**: neutral/academic in analysis sections; critical edge in conclusion. "Surveillance capitalism", "neoliberalism", "institutional capture", "power concentration" are all fine and encouraged. The only terms to avoid are "Marxist/Marxism", "communist/communism", and anything that reads as an explicit political manifesto. The critique is framed as structural/analytical, not ideological.
3. **Terminology**: never conflate XRP / XRPL / Ripple (see `data/xrp-v-xrpl.txt`).
4. **Word count**: 3,000 words max. No padding. Every sentence earns its place.
5. **Harvard referencing** throughout.
6. **GenAI usage** must be declared in cover sheet if submitting.
7. `data/defillama-report.md` is a baseline/starting point only. Fetch FRESH data from all configured APIs — do not just reformat the existing document.
8. **CoinGecko**: use for BOTH market data AND news aggregation (`/coins/ripple/news` or similar endpoint).
9. Scoring labels (EQS/UGS/FVS) are optional scaffolding — use if helpful, drop if not.

---

## Questions Before Starting (ASK USER)

1. **Deadline status**: Deadline was May 11. Is there a late submission / extension in play, or has this already been submitted and this is for post-submission analysis?
2. **Output format**: Word doc, PDF, or markdown draft that user will format?
3. **What specifically needs to be done NOW**: Full report draft? Just data collection? Specific sections?
