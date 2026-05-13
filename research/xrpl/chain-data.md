# XRPL Chain Data
**Sources:** Dune Analytics, DefiLlama, XRPScan API, data/defillama-report.md
**Date:** May 13, 2026

---

## Network Overview

| Metric | Value | Source |
|--------|-------|--------|
| Chain TVL | $49.83M | DefiLlama |
| Daily transactions | ~2.8M/day (avg) | Dune |
| Daily active addresses | ~17,500/day (avg) | Dune |
| 24h DEX volume | $3.63M | DefiLlama |
| 30d DEX volume | $148.6M | DefiLlama |
| Ledger close time | 3–5 seconds | XRPL docs |
| Max throughput | ~1,500 TPS (theoretical) | XRPL docs |
| Avg fee per transaction | ~$0.0002 | XRPL docs / DefiLlama |
| Total XRP burned (fees, all-time) | ~14.2M XRP | defillama-report.md |

---

## Daily Transaction Volume (Dune Analytics — Last 30 Days)

| Date | Daily Transactions | Active Addresses |
|------|-------------------|-----------------|
| 2026-05-12 | 2,601,024 | 16,576 |
| 2026-05-11 | 2,832,408 | 17,464 |
| 2026-05-10 | 2,690,787 | 16,136 |
| 2026-05-09 | 2,648,163 | 15,769 |
| 2026-05-08 | 2,836,806 | 17,086 |
| 2026-05-07 | 2,779,525 | 18,157 |
| 2026-05-06 | 3,042,513 | 18,962 |
| 2026-05-05 | 2,794,144 | 17,606 |
| 2026-05-04 | 3,234,136 | 18,186 |
| 2026-05-03 | 3,091,804 | 15,776 |
| 2026-05-02 | 2,587,304 | 15,635 |
| 2026-05-01 | 2,864,917 | 17,788 |
| 2026-04-30 | 2,829,165 | 21,453 |
| 2026-04-29 | 3,400,214 | 19,753 |

**30-day average (Apr 13 – May 12):** ~2,800,000 transactions/day
**30-day average active addresses:** ~17,500/day
**Note:** High tx count relative to active addresses suggests automated/institutional routing and programmatic trading bots rather than discrete retail users.

---

## Fee & Revenue Data (DefiLlama — CRITICAL)
**Source:** `https://api.llama.fi/overview/fees/xrpl` (verified slug)

| Period | Protocol Fees |
|--------|--------------|
| 24h | $1,883 |
| 7d | $9,120 |
| 30d | $37,737 |
| 1-year total | **$442,430** |
| All-time (DL-indexed) | ~$443,703 |
| Protocol **revenue** | $0 (all fees burned, none retained) |

### The Value Capture Gap

| Ratio | Value (at Feb 1 2026 $99.94B MCap) |
|-------|-------------------------------------|
| **Market Cap / Annual Fees** | **~226,000×** |
| Market Cap / 30d Fees (annualized) | ~221,000× |
| Market Cap / TVL | ~2,005× |
| Annual DEX Volume | $2.158B (1yr, DefiLlama) |
| Market Cap / Annual DEX Volume | ~46× |
| RLUSD on XRPL / XRPL DeFi TVL | 7.7× (stablecoin dwarfs DeFi) |

**Interpretation:** For every dollar of annual protocol fee revenue, XRP commands ~$226,000 in market capitalization. Ethereum's P/F ratio is approximately 20–50×. The gap is not a valuation premium in any conventional sense — it reflects that XRPL's fee model deliberately makes fees negligible, severing any link between network usage and token value accumulation.

### TVL Historical Trend (DefiLlama, `historicalChainTvl/xrpl`)

| Month | TVL |
|-------|-----|
| May 2025 | $71.6M |
| Jun 2025 | $75.6M |
| Jul 2025 | **$105.0M** ← peak (XRP ATH same month) |
| Aug 2025 | $94.6M |
| Sep 2025 | $97.9M |
| Oct 2025 | $84.4M |
| Nov 2025 | $76.0M |
| Dec 2025 | $63.3M |
| Jan 2026 | $59.7M |
| Feb 2026 | $46.7M |
| Mar 2026 | $45.4M |
| Apr 2026 | $47.6M |
| May 2026 | $50.2M |

**Key insight:** XRPL TVL has fallen **52% from its Jul 2025 peak** ($105M → $50M) during the same period that institutional announcements have accelerated (JPMorgan, Mastercard, Archax, ODL $100B). The chain is transitioning from open DeFi to institutional settlement rails — and its DeFi ecosystem is contracting as a result. The institutional narrative and the on-chain DeFi reality are moving in opposite directions.

---

## DEX / DeFi Ecosystem

| Protocol | 30d DEX Volume | TVL |
|---------|---------------|-----|
| XRPL Native DEX | $148.1M | $38.7M |
| Sologenic | $0.58M | small |
| **XRPL Total** | **$148.6M** | **$49.83M** |

**Volume-to-TVL ratio:** 12.2× per month — extraordinarily high capital turnover. This indicates settlement/stablecoin routing efficiency rather than yield-seeking DeFi. Users are moving stablecoins through XRPL for speed, not farming yields.

**Competitor DEX volume (30d):**
- Solana: $44.5B
- Ethereum: $47.3B
- XRPL: $148.6M (0.3% of Ethereum's DEX volume)

---

## RLUSD (Ripple's USD Stablecoin)

| Metric | Value |
|--------|-------|
| Total circulating supply | $1.538B |
| Supply on XRPL | $386M |
| Supply on Ethereum | $1.15B+ |
| RLUSD / XRPL DeFi TVL ratio | 7.7× |

**Strategic implication:** RLUSD's $386M on XRPL already exceeds the entire DeFi TVL ($49.83M) by 7.7×. As RLUSD routing grows, XRPL can expand significantly without creating proportional demand for XRP. Stablecoins increasingly bypass XRP as the bridge asset — a direct threat to XRP's core utility thesis.

**RLUSD growth:** From $1.33B (end-2025) to $1.6B ATH (April 2026). Third-largest US-regulated stablecoin. Issued under NY DFS Trust Charter, BNY Mellon custody.

---

## Technology Architecture

**Consensus Protocol:** XRP Ledger Consensus Protocol (XLCP) — variant of Federated Byzantine Agreement (FBA). Not PoW, not PoS.

**How it works:**
1. Validators maintain Unique Node Lists (UNLs) — trusted validator sets
2. Each ledger round: validators propose a transaction set, vote, and require ~80% agreement to close
3. Ledger closes every 3–5 seconds with finality (no forks, no reorgs)
4. No block rewards; validators operate on institutional/reputational incentives

**Cryptography:** Elliptic curve (secp256k1 and Ed25519); SHA-512 (half) for hashing

**Native features (no smart contract language needed):**
- Built-in DEX (order book)
- AMM (Automated Market Maker)
- Escrow
- Payment channels
- Trust lines (IOU issuance)
- NFT minting
- Multi-Purpose Tokens (MPT)

**Post-quantum roadmap:** 4-phase plan targeting 2028. Phase 2 (H1 2026): testing NIST-recommended defenses.

---

## Recent Protocol Upgrades (Amendments)

| Amendment | Status | Vote | Date |
|-----------|--------|------|------|
| PermissionedDEX | ✅ Active | 28/34 | Feb 18, 2026 |
| TokenEscrow | ✅ Active | 30/34 | Feb 12, 2026 |
| PermissionedDomains | ✅ Active | 31/34 | Feb 4, 2026 |
| fixPriceOracleOrder et al | ✅ Active | 33/34 | Jan 27, 2026 |
| fixCleanup3_1_3 | ⏳ Pending | 28/28 (unanimous) | — |
| SingleAssetVault | ⏳ Pending | 9/35 | — |
| LendingProtocol | ⏳ Pending | 8/35 | — |

**Note:** PermissionedDEX and PermissionedDomains represent the institutionalization of XRPL — creating KYC/AML-compliant gated trading venues within the protocol. This is a fundamental design choice prioritizing institutional safety over permissionless access.

**SingleAssetVault and LendingProtocol** are still early in voting — expected to enable native DeFi primitives (pooled lending, yield generation) without smart contracts.

---

## Key Institutional Events (2026)

- **May 6, 2026:** JPMorgan + Mastercard + Ripple + Ondo Finance — first live institutional cross-border tokenized Treasury settlement on XRPL. Settlement in 4.2 seconds in RLUSD, routed via JPMorgan Kinexys to DBS Bank Singapore.
- **March 2026:** Ripple + Archax — £100M tokenized UK gilts settled on XRPL in 20 seconds.
- **ODL:** $100B+ cumulative volume, 40+ corridors (up from 3 in 2018).
- **RLUSD:** OKX opens spot trading across 280+ pairs.

---

## Security Incident

**April 22, 2025:** xrpl.js npm package (140K+ weekly downloads) compromised via phished developer credentials. Malicious code inserted to steal private keys. CVE-2025-32965 (CVSS 9.3 Critical). Chain itself was not compromised — developer tooling supply chain attack. Highlights single-point-of-failure in npm maintenance chain.
