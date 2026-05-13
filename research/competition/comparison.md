# Competitive Analysis
**Sources:** DefiLlama, CoinGecko, data/competition.txt, data/defillama-report.md
**Date:** May 13, 2026

---

## Chain-Level Comparison (DefiLlama — May 2026)

| Metric | XRPL | Stellar | Solana | Ethereum |
|--------|------|---------|--------|----------|
| Chain TVL | $49.9M | $199.0M | $6.21B | $45.2B |
| TVL 30d growth | +7.2% | +15.0% | +7.0% | -16.4% |
| DEX Volume 30d | $148.6M | $26.9M | $44.5B | $47.3B |
| Chain Fees 30d | $19,296 | $21,044 | $15.1M | $29.5M |
| App Fees 30d | $8,910 | $491,972 | $165.9M | $235.3M |
| RWA (indexed) | $39.6M | $1.6B | $1.9B | $17.5B |
| Market Cap | $89.5B | $5.5B | $55.1B | ~$210B+ |

## Developer Activity Comparison (CoinGecko)

| Project | Commits (4wk) | Contributors | Forks | Stars | Market Cap |
|---------|--------------|--------------|-------|-------|-----------|
| XRP (rippled) | **4** | 62 | 1,525 | 4,384 | $89.5B |
| Stellar (XLM) | 86 | 84 | 969 | 3,118 | $5.5B |
| Solana (SOL) | 171 | 411 | 3,516 | 11,071 | $55.1B |
| Ethereum | (not compared) | — | — | — | ~$210B |

**Key insight:** XRP has the highest market cap of any payment-focused L1, yet the lowest developer velocity. Stellar — its closest direct competitor — has 21.5× more commits per 4 weeks with 1/16th the market cap. This valuation gap is not driven by technical superiority.

---

## Key Analytical Insights from Comparison

### 1. XRPL DEX Volume Anomaly
XRPL's $148.6M DEX volume vs $49.9M TVL = 12.2× monthly turnover. Stellar's $26.9M DEX on $199M TVL = only 0.7× monthly turnover.

**Interpretation:** XRPL's DEX is used for rapid stablecoin routing and settlement — not for yield farming or liquidity provision. The high turnover reflects institutional settlement efficiency, not organic DeFi activity. This reinforces the thesis that XRPL is infrastructure rails, not a DeFi ecosystem.

### 2. App-Layer Revenue Gap
Stellar's app fees ($491,972/30d) are **55× higher** than XRPL's ($8,910/30d) despite Stellar having 4× less TVL. Stellar's app ecosystem (Aquarius AMM, Phoenix DeFi Hub, WisdomTree) generates meaningful revenue. XRPL's application layer is nearly empty — value flows through the chain without being captured at the application layer either.

### 3. RWA Reality Check
- DefiLlama indexes only $39.6M in XRPL RWAs (OpenEden T-Bills, TBILL)
- This is down 51% from $81.1M peak (Nov 2025)
- Stellar has $1.6B in indexed RWAs — 40× more
- BUT: The big-ticket institutional deals (JPMorgan, Mastercard, Archax) are NOT yet indexed by DefiLlama
- Archax committed to $1B on-chain by mid-2026 — if delivered, this transforms the picture

### 4. The Stablecoin Substitution Threat
Both XRPL and Stellar face the same existential question: as USDC, USDT, and native stablecoins (RLUSD on XRPL, USDC on Stellar) become the preferred settlement layer, what role remains for the volatile native token?

- On XRPL: RLUSD ($386M on-chain) already dominates DEX routing. XRP is increasingly a residual reserve asset and fee token rather than a bridge currency.
- On Stellar: USDC is deeply integrated. XLM is even less central to its ecosystem than XRP is to XRPL.

---

## Ripple (Company) vs SWIFT

| Metric | Ripple ODL | SWIFT |
|--------|-----------|-------|
| Daily volume | ~$273M/day (at $100B/yr) | ~$5 trillion/day |
| Settlement time | Seconds | 1–5 days (gpi: same day) |
| Cost reduction | ~60% vs SWIFT (Japan pilot) | Baseline |
| Corridors | 40+ | 200+ countries |
| Market share | ~0.005% of daily SWIFT vol | ~85%+ of institutional FX |

**Reality check:** Ripple's $100B ODL annual volume is impressive for a fintech startup — but represents approximately 5 days of SWIFT's global flow. SWIFT gpi (Instant) also offers same-day settlement, narrowing Ripple's speed advantage on many corridors.

---

## Competitor Positioning Summary

| Competitor | Threat Type | Threat Level | Context |
|-----------|------------|-------------|---------|
| SWIFT gpi / Instant | Payments settlement | HIGH | Dominant institutional trust; improving speed |
| USDC / USDT (stablecoins) | Bridge currency | HIGH | No volatility; XRP's core utility is threatened |
| RLUSD (Ripple's own!) | Bridge on XRPL | MEDIUM-HIGH | Ripple's stablecoin competes with XRP for routing |
| Stellar (XLM) | Blockchain layer | MEDIUM | More developer activity; better RWA indexing |
| Solana | DeFi/tokenization | MEDIUM | Dominates DeFi; more developer ecosystem |
| JPM Coin / Kinexys | Institutional settlement | HIGH | Bank-native rails; $3T cumulative processed |
| CBDCs (pilot phase) | Cross-border payments | MEDIUM (growing) | Could eliminate private bridge tokens entirely |
| Ethereum + L2s | Smart contracts / RWA | MEDIUM | Deeper DeFi; better smart contract composability |

**The core competitive vulnerability:** XRP's value proposition (fast, cheap bridge currency) is being eroded from both sides — SWIFT is getting faster, and stablecoins eliminate volatility risk. XRP sits in an increasingly narrow window.
