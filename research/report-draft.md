# XRP and the XRP Ledger: A Critical Financial Analysis
**Module 39698 — Blockchain, Financial Applications and Cybersecurity**
**University of Birmingham MSc Financial Technology**
**Reference date: 1 February 2026**

---

## Crypto ID Card

| Field | Value |
|---|---|
| **Asset name** | XRP |
| **Blockchain** | XRP Ledger (XRPL) |
| **Issuing company** | Ripple Labs Inc. (San Francisco, est. 2012) |
| **Consensus mechanism** | XRP Ledger Consensus Protocol (XLCP) — Federated Byzantine Agreement variant |
| **Price (1 Feb 2026)** | $1.6437 |
| **Market capitalisation** | $99.94B |
| **Global rank** | #5 |
| **Circulating supply** | 61.80B XRP (61.8% of max) |
| **Maximum supply** | 100B XRP (hard cap) |
| **Fully diluted valuation** | ~$164.4B |
| **All-time high** | $3.65 (18 July 2025) |
| **1-year high / low** | $3.56 / $1.22 |
| **Annual protocol fees (annualised from on-chain data)** | ~$302,000 |
| **Price-to-Fees (P/F) ratio** | ~333,000× |
| **Chain TVL** | $50.2M |
| **Daily transactions (avg)** | ~2.1M |
| **Daily active addresses (avg)** | ~17,000 |
| **Ledger close time** | 3–5 seconds |
| **Transaction cost** | ~$0.0002 |
| **Founded** | 2012 |
| **SEC case** | Resolved (2024–2025); XRP not a security in secondary markets |

---

## 1. Project

The XRP Ledger was designed to address a specific and narrow problem in distributed systems: achieving low-latency, deterministic consensus among a globally distributed set of validators without requiring either proof of computational work or economic stake. The original consensus protocol, authored by David Schwartz, Noah Youngs, and Arthur Britto (2012) and refined by Chase and MacBrough (2018), introduced what is now termed the XRP Ledger Consensus Protocol (XLCP) — a variant of Federated Byzantine Agreement (FBA). The module's comparative consensus framework classifies fBFT as one of five principal categories in distributed ledger systems — alongside Proof of Work, Proof of Stake, Delegated Proof of Stake, and Practical Byzantine Fault Tolerance — identifying Ripple and Stellar as its primary large-scale implementations (Pierangeli, 2026).

Under XLCP, each participating node maintains a Unique Node List (UNL): a curated set of validators whose opinions it trusts. Consensus proceeds through iterative voting rounds. A transaction is included in the closing ledger only when approximately 80% of a node's trusted validators agree on its inclusion (Schwartz et al., 2012). A new ledger closes every three to five seconds with immediate finality — there are no forks and no block reorganisations. This design enables throughput of up to 1,500 transactions per second and sub-cent transaction costs. Against the blockchain trilemma — the structural constraint that distributed systems cannot simultaneously optimise for security, decentralisation, and scalability — XRPL sits closest to the 'Security' vertex: finality and throughput are prioritised, with decentralisation constrained by the UNL's pre-approved validator set (Pierangeli, 2026).

Several foundational design choices define XRPL's economic architecture. The entire 100 billion XRP supply was created at genesis in 2012 — no new issuance is possible, eliminating the validator reward mechanisms that sustain proof-of-work and proof-of-stake systems. Rather than rewarding validators with fees, all transaction fees are destroyed: burned and permanently removed from circulation. This makes XRPL exceptionally cheap to use (approximately $0.0002 per transaction) but severs the direct link between protocol usage and token value accumulation. Validators operate on institutional and reputational incentives rather than financial ones.

XRPL does not support a general-purpose scripting language such as Ethereum's Solidity. Instead, financial primitives are implemented natively at the protocol layer: a built-in order-book exchange, an Automated Market Maker (AMM), escrow contracts, payment channels, trust lines for IOU issuance, non-fungible token minting, and Multi-Purpose Tokens. This design is faster and more predictable than a Turing-complete smart contract environment, but is fundamentally less flexible. XRP itself functions within this system as a fee medium (destroyed on use), a minimum account reserve, and a bridge currency in the On-Demand Liquidity (ODL) cross-border settlement product.

---

## 2. Purpose

The problem XRPL targets is well-defined and large: global cross-border payment infrastructure is slow, expensive, and fragmented. SWIFT, the dominant interbank messaging network, processes approximately $5 trillion in daily volume (SWIFT, 2025) but typically requires one to five business days for settlement. Correspondent banking pre-funding — where banks hold foreign currency reserves in overseas accounts to facilitate international transfers — locks up an estimated $27 trillion in global liquidity (McKinsey, 2023). XRPL's 3–5 second settlement at $0.0002 per transaction is a technically genuine improvement over this baseline.

The blockchain-specific advantage lies in programmability and transparency. Atomic swaps, smart escrow, and on-chain settlement finality provide capabilities impossible in traditional messaging-based systems. The May 2026 JPMorgan-Mastercard-Ripple live settlement demonstrated this concretely: a cross-border tokenised Treasury transaction cleared in 4.2 seconds on XRPL, denominated in RLUSD, and routed through JPMorgan's Kinexys platform to DBS Bank Singapore (Ripple, 2026). No existing traditional rail could replicate this latency at comparable cost.

However, XRPL's advantage over non-blockchain alternatives is narrowing. SWIFT gpi now achieves same-day settlement on most major corridors, with SWIFT Instant approaching real-time on select routes (SWIFT, 2025). The May 2026 settlement used XRPL for the token leg but fiat settlement still routed through JPMorgan's internal infrastructure — blockchain here is an efficiency layer appended to existing financial architecture, not a replacement for it.

Against its closest blockchain competitor, Stellar (XLM), the differentiation is weaker still. Stellar operates on near-identical consensus architecture, targets the same cross-border payment market, and has superior on-chain DeFi metrics: 4× the total value locked ($199M vs $49.9M), 40× more indexed real-world assets ($1.6B vs $39.6M), and 21× more recent developer commits (86 vs 4 per four weeks) — yet commands only 1/16th of XRP's market capitalisation (DefiLlama, 2026; CoinGecko, 2026). The valuation gap between XRP and Stellar is not explained by on-chain fundamentals.

---

## 3. Financial Analysis

### Market Position and Valuation

At the reference date of 1 February 2026, XRP held a market capitalisation of $99.94B, ranking fifth globally by this measure (CoinGecko, 2026). The price of $1.6437 on this date represented a -55% decline from the all-time high of $3.65 set on 18 July 2025, achieved at the height of US spot ETF launch euphoria. The one-year range — $3.56 high to $1.22 low — spans a factor of nearly three, illustrating volatility inconsistent with a token marketed as settlement infrastructure.

The fully diluted valuation (FDV) of approximately $164.4B at the reference date incorporates the ~38.2B XRP not yet in circulation, held primarily in Ripple's escrow accounts. This distinction between market cap and FDV matters because Ripple releases up to 1 billion XRP monthly from escrow, re-escrowing 60–80% of that amount into new 54-month contracts. The net monthly supply injection of 200–400 million XRP — worth $290–580 million at reference prices — constitutes persistent selling pressure that no retail accumulation can consistently offset.

### The Value Capture Problem

The most analytically significant data point in this report is XRPL's Price-to-Fees (P/F) ratio. On-chain fee burn data from Dune Analytics, covering November 2025 to April 2026, records an average of 15,318 XRP burned per month in transaction fees — annualising to approximately 183,800 XRP, or roughly $302,000 at the February 2026 reference price (Dune Analytics, 2026). All fees are destroyed upon collection; protocol revenue is zero. Against a market capitalisation of $99.94B, this produces a P/F ratio of approximately 333,000×. Ethereum's P/F ratio, a commonly cited benchmark for blockchain valuation, stands at approximately 20–50× (DefiLlama, 2026). Even the most aggressively valued early-stage technology equities rarely sustain P/F ratios above 100×.

This ratio is not merely an academic curiosity. It reveals that XRP's valuation is almost entirely disconnected from the revenue-generating capacity of the protocol it powers. The mechanism is structural, not cyclical: XRPL processes approximately 2.1 million transactions per day (Dune Analytics, 2026) yet each transaction costs only $0.0002 — making XRPL cheap to use while ensuring that no fee income accumulates to the protocol or its token holders. The token's market cap must therefore rest on a different thesis — future bridge currency demand, ODL expansion optionality, or speculative and institutional narrative. All three are contingent and unverifiable claims.

Two module-level valuation frameworks reinforce this assessment. The NVT (Network Value to Transactions) ratio — adapted from the price-to-earnings concept by relating market capitalisation to daily on-chain transaction volume (Pierangeli, 2026) — is structurally distorted by XRPL's automated transaction dominance: the headline 2.1 million daily transactions reflect ODL routing and algorithmic market-making rather than organic economic activity, suppressing the NVT signal. The Metcalfe Ratio, defined as market capitalisation divided by the square of daily active addresses, posits that network value scales with connected users (Pierangeli, 2026); applied to XRPL's ~17,000 genuine daily active participants, it implies a valuation far below the prevailing market capitalisation.

### On-Chain Activity and Its Interpretation

Transaction volume data from Dune Analytics (2026) reveals a second interpretive problem. The average daily transaction count of approximately 2.1 million is accompanied by only ~17,000 daily active addresses — a transactions-per-user ratio of approximately 120:1. Normal retail payment networks exhibit ratios of 2–5 transactions per user per day. A ratio of 120 indicates that XRPL's transaction volume is dominated by automated systems: ODL settlement bots, programmatic DEX market-making, institutional routing, and escrow operations. Transaction count is not a reliable proxy for user adoption.

The transaction type breakdown confirms this interpretation. Dune data (query 7486903) across 81 million sampled transactions shows 54.6% payments and 39.9% DEX activity (OfferCreate and OfferCancel combined), with AMM interactions constituting only 0.05% — despite 29,136 AMM pools existing on the chain (Dune Analytics, 2026). A ratio of 28.7 AMM pools per daily DEX trader indicates that the overwhelming majority of AMM liquidity is either idle or routed by automated systems, not organic retail participants.

### ETF Flows and the Institutional Paradox

Seven US spot XRP ETFs launched in November 2025, accumulating $1.256B in combined assets under management across 861.85 million XRP locked by February 2026 (xrp-insights.com, 2026). Cumulative net inflows reached $1.35B — yet ETF AUM stood at $1.18B, meaning approximately $170M in value was erased by price decline despite persistent institutional accumulation. Goldman Sachs held $153.8M in XRP ETF positions as of Q4 2025 13F filings, the largest single known institutional position (SEC, 2026). The gap between capital inflows and asset value illustrates that ETF flows, however large, have not stabilised XRP's price — speculative unwinding, Ripple escrow releases, and macro crypto sentiment remain dominant price drivers.

---

## 4. Monetary Policy

XRP's monetary policy is fixed by protocol: 100 billion XRP were issued at genesis in 2012, and no mechanism exists to create additional supply. Transaction fees are burned — approximately 183,800 XRP per year at current rates (Dune Analytics, 2026), representing 0.0003% of circulating supply annually. This deflationary mechanic is real but economically negligible; at current burn rates the supply reduction is immaterial over any investment horizon. The tokenomics framework of Won et al. (2021, cited in Pierangeli, 2026) — which evaluates token value through supply structure, demand drivers, and distribution — exposes compounding weaknesses across all three dimensions for XRP.

What matters more is the net supply dynamic. Ripple's escrow releases approximately 300 million XRP per month in net terms after re-locking — adding roughly 3.6 billion XRP to circulating supply annually, or approximately 5.8% of current circulating supply. Fee burns (~184,000 XRP/year) offset less than 0.01% of that figure. XRPL is therefore net inflationary by circulating supply terms, despite the deflationary framing in Ripple's marketing. The "deflationary" narrative is technically accurate for the burn mechanism in isolation and systematically misleading when supply dynamics are considered in full.

The supply that matters is Ripple's escrow. Approximately 33.9 billion XRP are held in time-locked escrow contracts, with an additional approximately 4.56 billion held directly by Ripple — representing roughly 38–42% of total supply under single-entity control (CoinGecko, 2026; XRPScan, 2026). This concentration has no parallel among other major public blockchains. Bitcoin's largest known holder controls a fraction of a percent of supply; Ethereum's supply is distributed across millions of staking positions. Ripple functions, structurally, as a central bank for XRP: it controls the largest source of ongoing supply, manages release schedules, and has the unilateral capability to flood the market with supply at any price level. No cryptographic mechanism prevents this.

XRPL also provides no staking yield. Validators receive zero block rewards, and there is no native protocol mechanism for XRP holders to earn passive returns on their holdings. This eliminates a significant demand driver present in proof-of-stake ecosystems: Ethereum and Solana holders can lock tokens to earn protocol-level yields of 4–8%, creating structural buy-and-hold demand. XRP holders have no equivalent incentive from the base protocol.

---

## 5. Team and Community

### Founders and Leadership

Ripple Labs was founded in 2012 by Chris Larsen, Jed McCaleb, and Arthur Britto, with David Schwartz as Chief Technology Officer and co-architect of the consensus protocol. Jed McCaleb subsequently departed to found Stellar, XRPL's closest direct competitor — a structural conflict that created competing institutional narratives around nearly identical technology. Brad Garlinghouse has served as Ripple CEO since 2015, leading the company through the SEC enforcement action initiated in December 2020 and largely resolved by 2025.

The XRPL Foundation, established in 2020 as an independent non-profit, manages developer grants, maintains the recommended validator list (jointly with Ripple), and coordinates ecosystem development. Its independence from Ripple is formal rather than complete — it was established with Ripple-provided XRP grants and its governance remains closely aligned with Ripple's commercial interests.

### Wealth Distribution

XRP exhibits extreme wealth concentration by any standard metric. XRPScan balance data shows the top 10 addresses controlling approximately 28–30% of total supply, and the top 100 addresses approximately 55–60% (XRPScan, 2026). The Gini coefficient of approximately 0.87 places XRP among the most unequally distributed major assets globally (XRPScan, 2026). Ripple's combined control of 38–42% of total supply represents the dominant concentration force. Critically, much of this was allocated through a pre-mine in 2012 with limited public participation — a distribution model analogous to founder share issuance in a private company, where early insiders receive controlling stakes before public markets are accessible.

### Developer Activity

CoinGecko's GitHub analytics data for the primary rippled repository records only 4 commits over the preceding four-week period, from 62 contributors (CoinGecko, 2026). Stellar's equivalent metric is 86 commits from 84 contributors; Solana's is 171 commits from 411 contributors (CoinGecko, 2026). The 21–43× gap in recent development velocity against direct competitors suggests that XRPL's core protocol is treated as a finished, stable system rather than an actively developed one. This is defensible for a settlement network that values predictability over rapid iteration, but it raises legitimate questions about long-term innovation capacity. The pending amendments SingleAssetVault and LendingProtocol — critical to expanding native DeFi capabilities — currently hold only 9/35 and 8/35 validator votes respectively, far short of the 27–28 required for activation (XRPScan, 2026).

---

## 6. Investors, Partnerships, and Competition

### Institutional Investment

Ripple's confirmed venture capital backers include Andreessen Horowitz (a16z), Pantera Capital, and Blockchain Capital — credible tier-one crypto investment funds (CoinGecko, 2026). SBI Holdings of Japan is a strategic investor and major ODL corridor partner. In March 2026, Ripple executed a $750 million share buyback at an implied company valuation of $50 billion. This corporate success, however, benefits Ripple equity holders — not XRP token holders. Equity value and token value are legally and structurally separate claims.

### Partnership Execution

The May 6, 2026 settlement involving JPMorgan's Kinexys platform, Mastercard's Multi-Token Network, Ripple, and Ondo Finance — clearing a tokenised Treasury transaction in 4.2 seconds with RLUSD on XRPL — represents the most significant demonstrated institutional use case for XRPL as settlement infrastructure (Ripple, 2026). The March 2026 Archax settlement of £100 million in UK gilts in 20 seconds confirms institutional velocity. Ripple's ODL product has surpassed $100 billion in cumulative volume across 40+ corridors (Ripple, 2026). These are real operational milestones, not aspirational claims.

However, a critical distinction applies throughout: of Ripple's 300+ financial institution relationships, a minority use XRP through ODL. Many institutions deploy RippleNet software — a messaging and settlement coordination layer — on fiat rails, without touching XRP. The partnership number systematically overstates XRP adoption relative to XRPL infrastructure adoption. Furthermore, as RLUSD ($401.2M on XRPL) grows as the dominant DEX routing asset, institutional settlement increasingly occurs in stablecoin terms rather than XRP terms. RLUSD on XRPL ($401.2M) already exceeds the entire XRPL DeFi TVL ($50.2M) by a factor of eight — meaning Ripple's own stablecoin has structurally displaced XRP in the ecosystem it was designed to support (DefiLlama, 2026). The module's stablecoin analysis independently confirms RLUSD's scale, listing it as the 42nd largest stablecoin globally at $1.558B market capitalisation (Pierangeli, 2026) — a supply figure 31× larger than XRPL's native DeFi TVL.

### Competitive Landscape

SWIFT processes $5 trillion daily versus ODL's approximately $273 million — a 18× volume gap that makes displacement, rather than replacement, the realistic competitive scenario for XRP in the medium term. JPM Coin (Kinexys) has processed $3 trillion cumulatively with full bank balance sheet backing, representing institutional trust advantages that no public token can easily replicate. The emergence of wholesale CBDC interoperability pilots across multiple jurisdictions — if successful — would address the cross-border payment problem at the sovereign level, eliminating the commercial rationale for private bridge tokens entirely (Pierangeli, 2026).

---

## 7. Roadmap

XRPL's execution record on its amendment roadmap is strong. PermissionedDomains (XLS-80) activated February 4, 2026 (31/34 votes); PermissionedDEX (XLS-81) activated February 18, 2026 (28/34 votes); TokenEscrow activated February 12, 2026 (30/34 votes). All recent amendments have met the 80% threshold and activated on schedule, demonstrating functional governance and validator coordination (XRPScan, 2026). The $100B ODL milestone and the JPMorgan-Mastercard live settlement were delivered as announced.

The pending roadmap items reveal a directional tension. Confidential Transfers (zero-knowledge proof privacy), a post-quantum cryptography transition (targeting 2028), and the CLARITY Act regulatory framework progressing through the US Senate represent meaningful long-term commitments. SingleAssetVault and LendingProtocol — the amendments most directly relevant to expanding DeFi capabilities — remain early in the voting process (9/35 and 8/35 respectively). The roadmap is weighted toward institutional compliance infrastructure: permissioned environments, KYC credential layers, and lending for institutional treasury management. These serve Ripple's commercial client base but do not directly expand XRP's role as a value-capture mechanism for retail holders.

---

## 8. Public Relations and Marketing

Ripple's institutional PR strategy is demonstrably effective. The May 6 JPMorgan-Mastercard settlement generated significant financial press coverage and contributed to April 2026's record ETF inflow month of $83.83 million (xrp-insights.com, 2026). The "Internet of Value" positioning, environmental narrative (no proof-of-work mining), and SEC case resolution have together made XRPL credible to regulators and institutional counterparties in a way few public blockchains have achieved.

The compliance architecture embedded in recent amendments — Credentials for on-chain KYC/AML verification, PermissionedDEX for gated liquidity pools, and integration with Chainalysis for real-time AML monitoring — positions XRPL as what Zuboff (2019) terms surveillance capitalism infrastructure applied to financial settlement: a system where transaction data becomes a governance and compliance resource, embedded at the protocol layer. For institutional actors, this is unambiguously a commercial advantage. For users valuing financial autonomy or censorship-resistance, it represents a fundamental design constraint. XRPL is not neutral infrastructure — it is infrastructure optimised for the regulatory and commercial requirements of the existing financial order.

The "financial inclusion" narrative warrants scrutiny. ODL's $100B volume primarily flows through institutional corridors, not individual remittance senders. The sub-$0.0002 fee advantage is genuine, but on-ramp and off-ramp infrastructure for unbanked populations — the claimed beneficiaries of low-cost payments — remains limited and dependent on regulated intermediaries that reintroduce the friction costs XRPL eliminates at the settlement layer.

The retail "XRP Army" community exhibits 87.85% bullish sentiment (CoinGecko, 2026) and more than 1 million watchlist users. This community, however, often operates on narrative disconnected from on-chain fundamentals: XRP's -42% one-year return against a period of record institutional adoption, ETF launches, and landmark partnership announcements is rarely acknowledged in community discourse.

---

## Conclusion

XRPL is technically credible, institutionally connected, and operationally proven. Its 3–5 second finality, sub-cent transaction costs, and the May 2026 JPMorgan-Mastercard settlement demonstrate that it functions as advertised for its primary use case: fast, cheap, programmable settlement between institutional counterparties. Thirteen years of uninterrupted operation and a consistent amendment execution record confirm genuine engineering stability.

XRP the token is a different analytical object. The Price-to-Fees ratio of approximately 333,000× — derived from six months of on-chain fee burn data annualised to approximately $302,000 per year (Dune Analytics, 2026) — reveals that XRP's $99.94B valuation is not grounded in protocol cash flows, staking yields, or governance rights. It rests on three contingent claims: that ODL volume will grow sufficiently to create XRP bridge demand at scale; that institutional adoption narrative will sustain premium pricing; and that the SEC resolution removes existential regulatory risk. Each claim is plausible but unverifiable. None constitutes a cash-flow-based valuation anchor.

Three structural tensions define XRP's long-term outlook. First, RLUSD's growth — Ripple's own stablecoin, now at $1.553B and growing 263.5% year-on-year — demonstrates that XRPL can expand as a settlement layer while routing value increasingly in stable, non-XRP terms. The stablecoin does not complement XRP's bridge role; it competes with it. Second, Ripple's $50B corporate valuation and $750M share buyback create value for equity holders, not token holders — institutional success and token performance are legally decoupled. Third, the amendment trajectory toward PermissionedDEX and compliance infrastructure serves institutional adoption but progressively narrows the value proposition of XRP for permissionless participation.

**For investors:** XRP should be evaluated as a macro risk asset with an optionality premium on ODL expansion, not as a yield-generating or value-accruing protocol token. Position sizing should account for Ripple's ongoing escrow releases as a structural supply headwind.

**For policymakers:** XRPL represents a template for how private-sector financial infrastructure can incorporate compliance at the protocol layer — effectively privatising aspects of AML and KYC enforcement within a commercially controlled network. This warrants examination of how governance accountability functions when compliance infrastructure is embedded in code maintained by a private company.

**For analysts:** The divergence between XRPL's institutional traction and XRP's token fundamentals is not a temporary market inefficiency. It reflects a structural feature of the protocol's design: a fee model that makes XRPL efficient for users but incapable of accumulating value at the token layer. XRP's current valuation is a bet on narrative sustaining what data cannot.

---

## References

Chase, B. and MacBrough, E. (2018) *Analysis of the XRP Ledger Consensus Protocol*. Ripple Research. Available at: https://arxiv.org/abs/1802.07242 [Accessed 12 May 2026].

CoinGecko (2026) *XRP market data, developer activity, and community statistics*. [Online]. Available at: https://www.coingecko.com/en/coins/ripple [Accessed 13 May 2026].

DefiLlama (2026) *XRPL chain TVL and fee data*. [Online]. Available at: https://defillama.com/chain/xrpl [Accessed 13 May 2026].

DefiLlama (2026) *XRPL protocol fee overview*. [Online]. Available at: https://api.llama.fi/overview/fees/xrpl [Accessed 13 May 2026].

DefiLlama (2026) *RLUSD stablecoin circulating supply*. [Online]. Available at: https://defillama.com/stablecoins [Accessed 13 May 2026].

Dune Analytics (2026) *XRPL transaction type breakdown* (Query 7486903). [Online]. Available at: https://dune.com [Accessed 13 May 2026].

Dune Analytics (2026) *XRPL daily transactions and active addresses* (Query 5306408). [Online]. Available at: https://dune.com [Accessed 13 May 2026].

Dune Analytics (2026) *XRPL XRP fee burn data* (Query 5306503). [Online]. Available at: https://dune.com [Accessed 13 May 2026].

Dune Analytics (2026) *XRPL ecosystem metrics* (Query 5334110). [Online]. Available at: https://dune.com [Accessed 13 May 2026].

Kaiko (2025) *Blockchain Security Rankings: Q3 2025*. Kaiko Research. [Online]. Available at: https://kaiko.com [Accessed 13 May 2026].

McKinsey & Company (2023) *Global Payments Report 2023*. McKinsey & Company. [Online]. Available at: https://www.mckinsey.com [Accessed 12 May 2026].

Pierangeli, F. (2026) *39698 Blockchain, Financial Applications and Cybersecurity: Lecture slides, Weeks 6–7 (Stablecoins, De-Fi and CBDC; Cryptoeconomics and Digital Asset Valuation)*. Birmingham Business School, University of Birmingham.

Ripple (2026) *JPMorgan Kinexys, Mastercard MTN and Ripple complete first live institutional cross-border settlement on XRP Ledger*. Press release, 6 May 2026. [Online]. Available at: https://ripple.com/news [Accessed 13 May 2026].

Schwartz, D., Youngs, N. and Britto, A. (2012) *The Ripple Protocol Consensus Algorithm*. Ripple Labs. Available at: https://ripple.com/files/ripple_consensus_whitepaper.pdf [Accessed 12 May 2026].

Securities and Exchange Commission (2026) *Form 13F institutional investment manager filings: Q4 2025*. SEC EDGAR. [Online]. Available at: https://www.sec.gov/cgi-bin/browse-edgar [Accessed 13 May 2026].

SWIFT (2025) *SWIFT Annual Review 2025: gpi and Instant payment corridors*. SWIFT. [Online]. Available at: https://swift.com [Accessed 12 May 2026].

xrp-insights.com (2026) *XRP ETF tracker: AUM, flows, and holdings*. [Online]. Available at: https://xrp-insights.com [Accessed 13 May 2026].

XRPScan (2026) *XRPL validator network and balance distribution data*. [Online]. Available at: https://xrpscan.com [Accessed 13 May 2026].

Zuboff, S. (2019) *The Age of Surveillance Capitalism: The Fight for a Human Future at the New Frontier of Power*. London: Profile Books.
