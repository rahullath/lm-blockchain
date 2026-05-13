# 39698 Blockchain, Financial Applications and Cybersecurity

# Stablecoins, De-Fi and CBDC

Dr Francesco Pierangeli
f.pierangeli@bham.ac.uk
Birmingham Business School

---

# Overview

1.  Stablecoins
2.  Decentralized finance (De-fi)
3.  Central Bank Digital Currency (CBDC)
4.  Group Assignment

---

# 1. Stablecoins

---

# Context

An important feature of a currency is the **stability of its value**. Investors may not have **risk-tolerance** for volatile assets like BTC or ETH, where **daily drops or spikes of more than 20%** are not uncommon

Variations are observed not only in the exchange rate between cryptocurrencies and fiat money but also between cryptocurrencies (e.g. trading pair BTC/ETH). Those frictions limit participation in crypto markets

Without a stable exchange rate, crypto may be seen only as a **speculative asset**. An entirely new class of cryptocurrencies called “**Stablecoins**” emerged to address this issue

They started to appear in 2017, following the introduction of **tokens standards and smart contracts** (e.g. **ERC-20 fungible tokens on Ethereum**) allowing creation of digital assets without the need of their own blockchain

---

# Stablecoins

**Stablecoins**: digital tokens whose market value is linked to assets considered more stable than crypto

Not suitable for speculative purposes but very helpful for:

1.  Facilitating transactions in crypto markets when pegged to a reserve currency like USD or EUR
2.  Allowing exposure to "off-chain" real assets (e.g. real estate, stocks, equity, commodities)
3.  Serving as a store of value when investors expect market volatility
4.  Providing liquidity to blockchain-based applications (e.g. decentralized finance)

Mechanism by which stablecoins maintain stability varies by implementation, **3 common approaches**:

1.  **Collateralized**: backed by stable assets (e.g. fiat currency or commodity)
2.  **Over-collateralized**: crypto-backed by less volatile cryptoassets (e.g. BTC, ETH)
3.  **Non-collateralized**: algorithmic

---

# Three types of stablecoins

[Image Description: A diagram illustrating three types of stablecoins and their characteristics.
-   A circle labeled "Fiat / Commodity-collateralized" is placed at the top left, connected to "Centralized / Capital Intensive".
-   A circle labeled "Crypto-(over) collateralized" is at the top right, connected to "Decentralized / Very Capital Intensive".
-   These two circles are connected by a line in the middle.
-   A third circle labeled "Non-collateralized / Algorithmic" is at the bottom center, connected to "Decentralized / Capital Efficient High Risk".
-   Lines connect "Fiat / Commodity-collateralized" to "Non-collateralized / Algorithmic", and "Crypto-(over) collateralized" to "Non-collateralized / Algorithmic", forming a triangle.]

---

# Top 5 stablecoins by market cap (2018-2022)

Market cap grew steadily following the hype around cryptocurrencies (increased interest/adoption) and during bear markets (higher risk of holding crypto)

[Image Description: Two charts are displayed side-by-side.

The left chart is a line graph titled "Market cap in billion U.S. dollars" showing the market capitalization of the top 5 stablecoins from 2018 to 2022.
- The y-axis ranges from $0.00 to $80.00 billion.
- The x-axis ranges from 2018 to 2022.
- Tether (blue line) shows the highest and fastest growth, reaching close to $80 billion by 2022.
- USD Coin (orange line) also shows significant growth, though less than Tether.
- Binance USD (green line), TerraUSD (purple line), and Dai (red line) show lower market caps but also upward trends.

The right chart is a table listing the "Top 5 stablecoins by market cap" with the following columns:
-   **#**: Rank
-   **Coin**: Name of the stablecoin with its ticker symbol (e.g., Tether USDT).
-   **Price**: Current price.
-   **Exchanges**: Number of exchanges where it's traded.
-   **Market Capitalization**: Total market cap.

| # | Coin           | Price      | Exchanges | Market Capitalization |
|---|----------------|------------|-----------|-----------------------|
| 1 | Tether USDT    | $0.999866  | 343       | $80,753,136,316       |
| 2 | USD Coin USDC  | $0.998131  | 275       | $52,885,884,604       |
| 3 | Binance USD BUSD | $0.996459  | 102       | $17,818,331,114       |
| 4 | TerraUSD UST   | $1.00      | 36        | $15,294,147,661       |
| 5 | Dai DAI        | $1.00      | 185       | $9,441,461,789        |

Source: coingecko.com]

---

# Top 5 stablecoins by market cap (2018-2024)

Following changes in the regulatory environment (e.g. BUSD & USDC) and colossal failures (e.g. TerraUSD), the landscape for stablecoin changed dramatically over the past few years

[Image Description: Two charts are displayed side-by-side.

The left chart is a line graph titled "Market cap in billion U.S. dollars" showing the market capitalization of several stablecoins from 2018 to 2024.
- The y-axis ranges from $0.0 to $100.00 billion.
- The x-axis ranges from 2018 to 2024.
- Tether (blue line) maintains the highest market cap, showing continued growth.
- USDC (orange line) had significant growth but then shows a decline after 2022.
- Dai (green line) shows moderate growth.
- Frax (purple line), USDD (light blue line), and First Digital USD (dark red line) are smaller in comparison, with First Digital USD showing recent growth.
- TerraUSD is notably absent from the legend, reflecting its failure.

The right chart is a table listing the "Top 5 stablecoins by market cap" with the following columns:
-   **#**: Rank
-   **Coin**: Name of the stablecoin with its ticker symbol (e.g., Tether USDT).
-   **Price**: Current price.
-   **Exchanges**: Number of exchanges where it's traded.
-   **Market Capitalization**: Total market cap.

| # | Coin             | Price    | Exchanges | Market Capitalization |
|---|------------------|----------|-----------|-----------------------|
| 1 | Tether USDT      | $0.9998  | 353       | $97,433,686,514       |
| 2 | USDC USDC        | $1.00    | 331       | $28,065,786,249       |
| 3 | Dai DAI          | $0.999   | 241       | $4,900,728,992        |
| 4 | First Digital USD FDUSD | $0.9943  | 6         | $2,829,403,642        |
| 5 | TrueUSD TUSD     | $0.9733  | 61        | $1,253,764,025        |

Source: coingecko.com]

---

# Top 10 stablecoins by market cap (2026)

[Image Description: A table listing the top stablecoins by market cap, including their price, market cap, and 24-hour volume. The table appears to be a snapshot of data, possibly a projection for 2026, as indicated by the title.

| # | Name                 | Price    | Market Cap         | Volume (24h)        |
|---|----------------------|----------|--------------------|---------------------|
| 3 | Tether USDT          | 0.9997   | $183,571,994,290   | $86,629,890,340 86.65B |
| 6 | USDC USDC            | 0.9999   | $74,747,937,409    | $14,094,871,031 14.09B |
| 14| Ethena USDe USDe     | 0.9989   | $6,100,131,858     | $116,251,560 116.37M |
| 18| Dai DAI              | 0.9998   | $5,364,697,636     | $117,581,855 117.60M |
| 20| World Liberty Financial USD | 0.9991 | $4,729,030,998     | $4,984,324,512 4.98B |
| 21| PayPal USD PYUSD     | 0.9995   | $4,104,462,285     | $268,829,593 268.93M |
| 40| Global Dollar USDG   | 0.9998   | $1,649,143,293     | $39,840,094 39.84M |
| 42| Ripple USD RLUSD     | 0.9999   | $1,558,267,637     | $129,920,281 129.91M |
| 50| USDD USDD            | 0.9996   | $1,115,950,300     | $3,960,775 3.96M |
| 67| United Stables U     | 1.00     | $664,918,226       | $60,324,811 60.31M |

Source: coinmarketcap.com]

---

# No longer niche: Stablecoin-related mentions in SEC filings

[Image Description: A bar chart showing the number of stablecoin-related mentions in SEC filings from 2017 to 2025.
- The y-axis represents the number of mentions, ranging from 0 to 400.
- The x-axis represents the years from 2017 to 2025.
- The number of mentions is very low from 2017 to 2020, then starts to increase in 2021, and shows a significant surge from 2022, peaking in 2025 with mentions exceeding 350.

Overlaid on the chart are three text boxes with quotes and an additional bar chart:
1.  A quote from **VISA** (Q3 2025 earnings call) states: "... we see product market fit for stablecoins in two important areas: one, in emerging markets where the local fiat currency is volatile and/or where consumers do not have easy or affordable access to US dollars; and two, in cross-border money movement, both B2B payments and consumer remittances."
2.  A quote from **PayPal** (Q2 2025 earnings call) states: "[Stablecoins are] a pivotal part of our mission to advance global commerce by directly addressing pain points our customers face today."
3.  A stacked bar chart comparing "Unadjusted" and "Adjusted" values for PayPal, Visa, and Stablecoins, showing:
    -   PayPal: $1.7T
    -   Visa: $16T
    -   Stablecoins: $46T (Unadjusted) and $9T (Adjusted)

Source: a16z]

---

# Fiat-collateralized stablecoins

The largest class of stablecoins. Any issued coin should be backed by an equal amount of fiat currency helping maintaining its value pegged to the one of the underlying asset

Reserves are typically held off-chain, custodied by an entity that should (in theory) keep reserves in segregated accounts and undergo routine audits to verify the collateral's existence

The coin issuer clears transactions centrally and is responsible for the supply and the liquidation of the coin, charging a fee for its services

The largest stablecoin is Tether (USDT) with a market cap of ~$130bn, among the largest crypto assets by market cap, USDT also has the highest trading volume of any cryptocurrency

In 2021, Tether paid a $41M fine to the Commodity Futures Trading Commission for misleading claims that it was fully backed by the USD

---

# Issuing Stablecoins: A general model

[Image Description: Two flow diagrams illustrate the process of issuing and burning fiat-collateralized stablecoins.

**Left Diagram: Issuing Stablecoin**
1.  **Bob's Wallets** (Metamask) sends $100 fiat to **Bank Trust Company**.
2.  **Bank Trust Company** confirms transaction. Fiat Reserve shows a breakdown (Cash 22.4%, US T-bill 77.6%).
3.  **Stablecoin Issuer** (e.g., Circle, Tether) mints 100 stablecoins (USD:USDC is 1:1) and deploys a smart contract on the blockchain.
4.  The smart contract transfers 100 USDC to **Bob's Wallets**.
5.  **Bank Trust Company** and **3rd-Party Auditor** audit the reserve.
6.  A **3rd-Party Auditor** audits USDC circulation.

**Right Diagram: Burning Stablecoin**
1.  **Bob's Wallets** (Metamask) transfers 100 USDC to **Stablecoin Issuer**.
2.  **Stablecoin Issuer** burns 100 stablecoins and deploys a smart contract on the blockchain.
3.  **Bank Trust Company** confirms fiat transaction. Fiat Reserve holds $100.
4.  **Bank Trust Company** transfers $100 fiat to **Bob's Wallets**.
5.  **Bank Trust Company** and **3rd-Party Auditor** audit the reserve.
6.  A **3rd-Party Auditor** audits USDC circulation.

Source: Hua Li, LinkedIn]

---

# Stablecoins among the top 20 holder of U.S. Treasuries in 2025

[Image Description: A horizontal bar chart titled "Stablecoins compared to major foreign holders of U.S. Treasuries¹" shows various countries ranked by their holdings of U.S. Treasuries, along with Tether and Circle's holdings.
- The x-axis represents the amount in U.S. Treasuries, ranging from $0 to $1.25T.
- The y-axis lists countries and stablecoin entities.

Top holders include:
- Japan
- United Kingdom
- China
- Cayman Islands
- Canada
- Belgium
- Luxembourg
- France
- Ireland
- Switzerland
- Taiwan
- Singapore
- Hong Kong
- India
- Brazil
- Norway
- Stablecoins (highlighted with a short blue bar)
- Saudi Arabia
- South Korea
- Israel
- Germany

Two callout boxes specifically highlight stablecoin holdings:
- **Tether**: $127 billion held in U.S. Treasuries²
- **CIRCLE**: $25 billion held in U.S. Treasuries³

The combined holdings of Tether and Circle place "Stablecoins" significantly high among the listed entities, demonstrating their substantial role as holders of U.S. Treasuries.

Source: a16z]

---

# Issuing Tether (USDT)

[Image Description: A flow diagram illustrating the process of issuing and redeeming Tether (USDT).

The diagram shows a central box labeled "Fiat reserves held by Tether Limited". Arrows indicate flows between "Tether user" and the reserves.

**Issuing Process (Left side):**
1.  An arrow points from "Fiat In" (labeled as 1) upwards to "Fiat reserves held by Tether Limited".
2.  From "Fiat reserves held by Tether Limited", an arrow labeled "tethers issued" (2) points to a "Tether user" circle.
    This represents the user depositing fiat and Tether Limited issuing USDT.

**Transfer/Exchange Process (Top center):**
-   Three "Tether user" circles are shown, with arrows labeled "tethers sent" (3) connecting them in a loop.
    This signifies users transferring and exchanging USDT among themselves.

**Redemption Process (Right side):**
1.  An arrow labeled "tethers redeemed" (4) points from a "Tether user" circle to "Fiat reserves held by Tether Limited".
2.  From "Fiat reserves held by Tether Limited", an arrow points downwards to "Fiat Out" (labeled as 5).
    This represents the user depositing USDT for redemption and Tether Limited sending fiat back.

**Textual explanation accompanying the diagram:**
1)  User deposits fiat into Tether Limited's bank account (off-chain)
2)  Thether (issuer) generates USDT and credits user's stablecoin account (i.e. 10k USD = 10k USDT minus fees)
3)  The user can transfer, exchange and store USDT on any supported chain (e.g. Ethereum, Tron etc.).
4)  The user deposits USDT with Tether Limited for redemption into USD
5)  Tether Limited destroys USDTs and sends USD to the user's bank account

Source: Tether white paper]

---

# Fiat-collateralized stablecoins

[Image Description: A screenshot of a Bloomberg article with the headline: "Tether Sees $10 Billion in Net Profits for 2024".
- The article is categorized under "Technology".
- Key points from the article mentioned are:
    - "It invested more than half of net profit this year, CEO says"
    - "Company says it agreed to invest $775 million in Rumble"
The screenshot is from the Bloomberg website, showing navigation elements like "Live TV", "Markets", "Economics", "Industries", "Tech", "Politics", "Businessweek", "Opinion", and "More".]

---

# Fiat-collateralized stablecoins

**Advantages:**

1.  Fiat-collateralized stablecoins **can be used to perform any transaction in the crypto world** without getting exposed to the volatility of crypto markets
2.  It provides **stability** while maintaining the technological advantages of blockchain

**Disadvantages:**

1.  There is a need for a **coin issuer (trusted intermediary)** which is often not required to disclose its reserves or undertake regular checks to ensure is keeping enough reserves
2.  There are **transaction costs involved**, since the issuer will have to be paid for the services offered

---

# Commodity-collateralized stablecoins : PAXG & XAUt

*   **Pax Gold (PAXG)** is a crypto asset backed by gold reserves introduced in 2019 by US company Paxos
*   Each token mirrors the price of an ounce of gold and is fully redeemable for physical bars stored in London vaults by the London Bullion Market Association (LBMA)
*   PAXG can be exchanged 24/7, the company charges fees for creation/destruction of PAXG tokens (0.1-1%), trading (0.02% per transaction) and redemption (varies depending on amount)
*   **Monthly audited** to ensure its supply of PAXG tokens matches the amount of gold the company holds in vaults. Competitor **Tether Gold (XAUt)** works in a similar fashion

[Image Description: A line graph titled "Total Gold-backed Stablecoin Market Cap ($m)" showing the market capitalization of various gold-backed stablecoins from 2020 to 2026.
- The y-axis ranges from $0 to $6 billion.
- The x-axis represents years from 2020 to 2026.
- The graph shows that the market cap for gold-backed stablecoins was low in 2020 and 2021, then started to increase significantly from late 2021 onwards.
- **XAUt** (blue line) and **PAXG** (orange line) are the two dominant stablecoins, with PAXG showing slightly higher market cap than XAUt in later years.
- Other stablecoins like KAU, XAUM, and VRO are present but have negligible market share in comparison.
- The overall trend is a substantial increase in the market cap of gold-backed stablecoins, especially after 2021, reaching close to $6 billion by 2026.

Source: theblock.co]

---

# Crypto-collateralized stablecoins

**Crypto-collateralized stablecoins are backed by other cryptocurrencies**

They need to keep more collateral than the value of the issued tokens to account for **volatility of posted collateral** with respect to the target price of the token (e.g. USD)

The exchange rate does not come directly from the collateral as the price of the coin is pegged to an asset (usually a fiat currency) **distinct** from the posted collateral

**Example: DAI** is a decentralized stablecoin pegged to the USD backed by **baskets of assets locked in the Maker protocol**. Typically, Ethereum-based tokens are used as collateral (e.g. ETH)

---

# Crypto-collateralized stablecoins

**Example**: Bob locks $100 worth of ETH and receives $50 worth of Alice's USD Coin (AUSDC).

If the price of the ETH asset declines by 10%, AUSDC will still keep a stable price, as there is now $90 worth of ETH backing the value of $50 AUSDC

This can go on until a predetermined safe threshold, say $75, is reached at which point an auction-type process is triggered where **Bob's locked ETH are sold on the market to cover the $50 loan**

Once Alice recovers the loan ($50) the remaining amount goes back to Bob ($75 - $50 = $25 assuming no transaction costs)

---

# Crypto-collateralized stablecoins

**Advantages:**

1.  Decentralized structure, **no need to trust the issuer**, collateral is secured within the protocol
2.  **Full transparency** as all transactions and reserves are visible on-chain
3.  **Fast conversion** to other cryptocurrencies

**Disadvantages:**

1.  Underlying assets are volatile, high risk of being liquidated if no sufficient buffer is planned
2.  Excess capital needs to be locked, not efficient structuring
3.  Limited scalability, the user is backing the issuance with an overcollateralized debt position

---

# Fiat-collateralized vs crypto-collateralized

It is tempting to see fiat-backed and crypto-backed coins as similar because they rely on collateralization and are pegged to a fiat currency however there is a tradeoff behind the choice between the two

A fiat-backed coin is more certain to guarantee a stable/constant price while soft pegged crypto-backed coins cannot guarantee this. Crypto-backed stablecoins are more expensive to maintain as they need more collateral than fiat-backed

A fiat-backed coin poses a problem of **trust in the custodian**, collateralization happens off chain, requiring a third party to manage the collateralized asset. For crypto-backed stablecoins custody of the collateral is guaranteed by the smart contract

---

# Non-collateralized/Algorithmic stablecoins

Non-collateralized stablecoins are not backed by any underlying asset, they use **algorithmic expansion and supply contraction to shift the price to the peg**

An algorithm is set up to **mirror the behavior of a central banks to keep the price stable**. A smart contract **burns coins** when the stablecoin price is too low, and **issue new coins** when the stablecoin price is too high

When demand decreases and the price slips below the peg, these platforms issue bonds of some form, which entitle the holder to future expansionary supply before the token holders receive their share

**Risk**: the lack of underlying assets can lead to "**bank runs**", in which many holders are left with large sums of the token that are no longer worth the peg price. Current examples of algorithmic stablecoins include Ampleforth (AMPL)

---

# Non-collateralized/Algorithmic stablecoins: Ampleforth (AMPL)

**Rebasing**: Instead of relying on deposits/issuing/redeeming, the software adjusts the supply of AMPL cryptocurrency every 24 hours

If demand for AMPL tokens is high, and each AMPL token exceeds $1, supply will increase. If demand is low, supply will decrease (innovative approach)

**Decentralized Governance**: Ampleforth protocol is governed by its users. They decide the protocol's parameters like target price and supply adjustments

AMPL is an example of a cryptocurrency that is elastic and non-dilutive, meaning that as the supply changes, users retain the same proportion of the overall supply. **Example**: if you held 1% of all AMPL tokens before a rebasing event, you would hold the same % of coins rebasing

[Image Description: A line graph showing the "Price of AMPL (2020-2026)".
- The y-axis ranges from 1.0 to 2.0007.
- The x-axis represents years from 2020 to 2026.
- The price of Ampleforth (AMPL) is shown with fluctuations. It often hovers around 1.0, but there are periods of significant spikes and drops, indicating its elastic nature. For instance, in 2020-2021, the price briefly went above 2.0 before returning to around 1.0, then showing smaller fluctuations.
- The graph indicates that the price is adjusted over time.

Source: CoinMarketCap]

---

# Stablecoins as a key component of the Decentralized Finance

**Stablecoins are attractive for trading** at exchanges, as using them allow buyers and sellers of cryptocurrencies to anchor their transactions to less volatile and risky asset

**Stablecoins are the only types of cryptocurrencies that could potentially be directly used as a mean of payment** although regulatory hurdles may change this in the future

**Decentralized stablecoins** that both scale efficiently and are resistant to collapse during contractions are yet to be developed

**Stablecoins are an important component of the Decentralized Finance (De-Fi) infrastructure** as they allow users to benefit from blockchain functionality without volatility risk

---

# 2. Decentralized finance (De-fi)

---

# The problems with Centralized Finance, according to De-Fi

Central banks control money supply, trading is done via supervised intermediaries, borrowing and lending activities are conducted through banking, **the financial system presents four main problems**:

1.  **Centralized Control**: The four largest US commercial banks hold 44% of insured deposits in 2018 vs 15% in 1984, higher in European countries (Corbae and D'Erasmo, 2020). They control deposits, influence rates and fees
2.  **Limited Access**: Banks may not want to provide credit to small businesses or lower income individuals (risky, tedious to manage and often not very profitable). In 2024, World Bank estimates that **1.4 bn people worldwide are unbanked** limiting their participation in the economy

---

# The problems with Centralized Finance, according to De-Fi

3.  **Inefficiency**: Remittance fees are expensive (up to 7%), cross boarder transactions or settlement of a stock can take days, various transaction fees are often hidden, switching cost is high
4.  **Lack of transparency**: Customers have little understanding of the financial health of their bank and rely on government insurance on their deposits, difficult to compare rates and fees across banks

**De-Fi proponents claim that there is a widespread perception that the current system favors the wealthy** (more likely to obtain access to cheap capital).
These issues hurt the avg consumer and exacerbate inequality

---

# The advent of Decentralized Finance

**De-Fi seeks to address these problems** by offering similar services (e.g. currency exchange, credit, lending, derivatives) on decentralized platforms **without relying on intermediaries, at a fraction of the cost**

The open nature of public blockchain **allows users to scrutinize De-fi projects in real time, transactions are treated identically**

**Building blocks of De-Fi are stablecoins** (provide price stability and collateral) and **smart contracts** (enable automated execution of financial agreements on blockchain networks)

---

# TVL by financial activity (2020-26)

**Total value locked (TVL)**: Metric used to determine the tot USD value of digital assets locked on blockchain networks via De-Fi platforms or dApps

Important indicator of adoption, liquidity and interest in the corresponding collection of smart contracts (similar to number of deposits in TradFi)

**TVL first peaked in Dec 2021 at almost $200bn**, investors' appetite for risk faded due to **collapses of high-profile projects** (e.g. Terra) along with interest-rate-tightening, making safer assets more attractive

[Image Description: A stacked area chart titled "TVL by financial activity (2020-26)" shows the Total Value Locked (TVL) in DeFi platforms over time, categorized by financial activity.
- The y-axis represents TVL in billions of U.S. dollars, ranging from $0 to $300 billion.
- The x-axis represents years from 2020 to 2026.
- The chart shows a significant increase in TVL from 2020, peaking around late 2021/early 2022 with values approaching $300 billion.
- After this peak, TVL declined throughout 2022 and 2023, but shows a recovery trend towards 2026.
- The legend indicates various financial activities:
    - **Lending** (blue): Consistently a large portion of TVL.
    - **Restaking** (orange): Shows a growing share towards 2026.
    - **Liquid Staking** (red): Also a significant and growing component.
    - **RWA** (purple): Real World Assets, a smaller but present component.
    - **Dexs** (light orange): Decentralized Exchanges, also a component of TVL.
    - **54 Others** (green): Represents a collection of smaller activities.
- Lending and Liquid Staking appear to be the largest contributors to TVL.

Source: Theblock.co, DeFi Lama]

---

# TVL by blockchain (2020-25)

The Ethereum network is still the most popular venue for De-fi apps (Solidity captures >80% share of TVL by Smart Contract Language) but innovation is also occurring on Solana, Tron, XRPL and BSC

[Image Description: A stacked area chart titled "TVL by blockchain (2020-25)" showing the Total Value Locked (TVL) in DeFi platforms over time, categorized by the underlying blockchain.
- The y-axis represents TVL in billions of U.S. dollars, ranging from $0 to $200 billion.
- The x-axis represents years from 2020 to 2026.
- The chart shows a strong growth in TVL from 2020, peaking around late 2021/early 2022 with values reaching over $150 billion. After this peak, TVL declined but shows signs of recovery towards 2026.
- The legend indicates various blockchains:
    - **Ethereum** (blue): Dominates the TVL, representing the largest portion throughout the period.
    - **Solana** (orange): Shows significant, though much smaller, contributions, with a noticeable rise and fall.
    - **BSC** (red): Binance Smart Chain also contributes, with a similar pattern to Solana.
    - **Bitcoin** (purple), **Tron** (light orange), and **10 Others** (green) contribute smaller amounts to the overall TVL.
- The chart clearly illustrates Ethereum's continued dominance in the DeFi space in terms of TVL.

Source: Theblock.co, DeFi Lama]

---

# The DeFi universe map by verticals (2024)

[Image Description: A diagram titled "The DeFi universe map by verticals (2024)" categorizing various DeFi protocols and projects into different verticals (Issuance, Liquidity, Trading, Other) and sub-categories within them. Each protocol is represented by its logo.

**Issuance: Synthetic Assets**
*   m, X, Y (Synthetix, Mirror Protocol, UMA, etc.)

**Liquidity: Lending**
*   AAVE, Compound, Euler, Maker (MKR), Kava, Liquity, Morpho, Radiant Capital, Venus Protocol

**Liquidity: Restaking**
*   EigenLayer, Kelp DAO, Puffer Finance, Swell, Ether.fi, Renzo, Rocket Pool

**Options/Structured Products**
*   Lyra, Ribbon Finance, Dopex, Opyn, Hegic

**Yield**
*   Yearn.finance, Curve, Convex Finance, Balancer, Beefy Finance, PancakeSwap, Aura Finance

**Liquid Staking**
*   Lido, Jito, Rocket Pool, Frax, Marinade, Stader Labs, Lido, Ankr

**Collateralized Debt Position ("CDP")**
*   MakerDAO (DAI), Liquity, Alchemix, Reflexer Finance, Aave, Venus Protocol

**Trading: Decentralized Exchange ("DEX")**
*   Uniswap, Curve, PancakeSwap, Balancer, Sushiswap, 1inch, GMX, Trader Joe, Osmosis, Jupiter, THORChain, Velodrome Finance

**Trading: Prediction Market**
*   Augur, Gnosis

**Trading: Derivatives**
*   dYdX, GMX, Perpetual Protocol, Kwenta, Synthetix, ApolloX

**Other: Security Analytics**
*   Nansen, Token Terminal, Arkham Intelligence, DeBank, Dune Analytics, Footprint Analytics, Messari, The Graph

**Other: Launchpad**
*   DAO Maker, Polkastarter, Seedify, GameFi

**Other: Insurance**
*   Nexus Mutual, InsurAce, Bridge Mutual, Unslashed Finance

**Special Callout Boxes:**
*   **Uniswap**: "Uniswap is the largest DEX by volume, allowing users to swap, earn, and build on its platform."
*   **MakerDAO**: "MakerDAO enables the generation of the largest decentralized stablecoin DAI against crypto collateral assets."

Source: Binance Research]

---

# Top 10 De-fi projects by TVL & market cap (2026)

[Image Description: Two tables presenting data on DeFi projects, one by Total Value Locked (TVL) and the other by market capitalization, possibly projections for 2026.

**Left Table: Top 10 De-fi projects by TVL**
This table lists projects by their Total Value Locked (TVL).
| Name             | Category         | TVL        |
|------------------|------------------|------------|
| 1 Aave           |                  | $25.65b    |
| 2 Lido           | Liquid Staking   | $17.204b   |
| 3 EigenCloud     | Restaking        | $8.323b    |
| 4 Ethena         |                  | $6.85b     |
| 5 Binance staked ETH | Liquid Staking   | $6.687b    |
| 6 Sky            |                  | $5.468b    |
| 7 Morpho         | Lending          | $5.455b    |
| 8 ether.fi       |                  | $5.145b    |
| 9 Spark          |                  | $5.092b    |
| 10 Tether Gold   | RWA              | $3.706b    |

**Right Table: Market Cap (2026)**
This table lists various cryptocurrencies with their price, market cap, and 24-hour volume.
| # | Name                 | Price    | Market Cap         | Volume (24h)        |
|---|----------------------|----------|--------------------|---------------------|
| 13| Hyperliquid HYP      | $26.32   | $6,811,421,158     | $252,396,979 9.57M  |
| 17| Chainlink LINK       | $8.14    | $5,764,394,515     | $686,978,742 84.40M |
| 18| Dai DAI              | $0.9999  | $5,365,023,211     | $117,229,112 117.24M|
| 19| Stellar XLM          | $0.1491  | $4,900,871,173     | $105,235,645 705.47M|
| 30| World Liberty Financial | $0.1070  | $2,959,727,520     | $197,010,301 1.84B  |
| 33| Uniswap UNI          | $3.31    | $2,103,209,856     | $245,260,289 73.90M |
| 34| Polkadot DOT         | $1.24    | $2,072,124,968     | $136,721,205 110.16M|
| 38| Aave AAVE            | $112.84  | $1,729,849,544     | $395,409,396 3.49M  |
| 39| Aster ASTER          | $0.6942  | $1,719,059,679     | $122,112,454 175.91M|
| 46| Sky SKY              | $0.06316 | $1,454,981,058     | $17,131,771 271.15M |

Source: DeFi Lama]

---

# MakerDAO, Maker (MKR) & Stablecoin DAI

**MakerDAO**: Decentralized autonomous organization (collection of smart contracts) launched in 2017 using a two-token model. A governance token **Maker (MKR)** grants voting rights on key aspects of a second token called **DAI**

[Image Description: A diagram illustrating the relationship between Maker (MKR), MakerDAO, and DAI.
- A "MAKER (MKR)" token icon is shown on the left. An arrow labeled "Voting rights" points from MKR to a central entity labeled "MakerDAO" (with a large 'M' logo) and "Maker Protocol" below it.
- From "MakerDAO", an arrow labeled "Creates & maintains" points to a "DAI" token icon on the right (represented by a 'D' with a double horizontal line).
- This visually explains that MKR holders have voting rights within MakerDAO, which in turn creates and maintains DAI.]

**DAI**: Crypto-collateralized stablecoin. It is **soft pegged** with economic mechanisms that incentivize supply and demand to drive the price to $1. Some attribute the name DAI to the Chinese character 貸 translated as "to lend or to provide capital for a loan"

---

# MakerDAO rebranded to Sky in Sept 2024

[Image Description: A diagram illustrating the rebrand of MakerDAO to Sky, involving the stablecoin DAI and the governance token MKR.

**Left side: DAI to USDS**
- The DAI token logo is shown on the left.
- An arrow with "> > >" points from DAI to a large 'S' logo, representing "USDS".
- Text below explains: "USDS. Designed to scale. The USDS stablecoin powers the open Sky ecosystem. It is the upgraded version of DAI, providing new ways for you to have more rewarding crypto experiences."

**Right side: MKR to SKY**
- The MAKER (MKR) token logo is shown on the left.
- An arrow with "> > >" points from MKR to a circular, multi-colored wheel design with a central 'S' logo, representing "SKY".
- Text below explains: "SKY. The upgrade of MKR. SKY joins MKR as a Sky ecosystem governance token, representing an evolution in accessibility, user experience and scalability."

Source: Sky.money]

---

# Sky Protocol, MKR, SKY & Stablecoin USDS (formerly DAI)

**Both legacy tokens (DAI, MKR) remain in circulation**

[Image Description: A branding and ecosystem overview for Sky Protocol, detailing the roles of DAI, USDS, MKR, and SKY, and related entities like Sky.money and Sky Stars.

**Top Left: MMAKER is now Sky**
- A logo showing "M MAKER is now Sky" with a small cloud icon.
- **Sky Protocol**: "Sky Protocol, formerly known as the Maker Protocol, is a decentralized protocol with the Sky stablecoin USDS at its core."

**Top Middle: DAI**
- Logo for DAI.
- "DAI is a widely used decentralized stablecoin generated by users through the Maker Protocol. Eligible users holding DAI can upgrade it to the USDS stablecoin, which powers the Sky ecosystem. DAI remains functional in the Sky ecosystem."

**Top Right: USDS**
- Logo for USDS with arrows ">> S".
- "USDS is the decentralized stablecoin that gives access to native token rewards within the Sky ecosystem, without having to take additional risks with external protocols or give up control. USDS is the upgraded version of DAI."

**Middle Left: MKR**
- Logo for MKR.
- "MKR is the native governance token of the Maker Protocol. MKR is now a governance token of the Sky Protocol, formerly the Maker Protocol. Holders use the token to vote on governance proposals."

**Middle Right: SKY**
- Logo for SKY with arrows ">>".
- "SKY is the native governance token of the decentralized Sky ecosystem and the upgraded version of MKR, the Maker's legacy governance token. Optionally, MKR can be natively upgraded to SKY at the rate of 1:24,000 via the Sky Protocol."

**Bottom Left: Sky.money**
- Logo for Sky.money.
- "Sky.money provides eligible users with access to Sky Protocol features. Sky.money is one of many non-custodial and permissionless gateways to the Sky Protocol."

**Bottom Right: Sky Stars**
- Logo for Sky Stars.
- "Sky Stars are independent decentralized projects within the Sky ecosystem. They are designed to enable focused, fast-moving innovation and expansion, and serve as gateways to the Sky Protocol."

Source: coindesk.com]

---

# MakerDAO, Maker (MKR) & Stablecoin DAI

A borrower sends ETH to a smart contract (1) who held them in escrow until the issued DAI tokens have been returned with interest (2a). Crypto-collateralized stablecoins are **overcollateralized debt positions**

If the value of the collateral declines below a certain ratio, the loan is **liquidated by the smart contract (2b), no grace period in case of margin call**. If the value of collateral increases, additional DAI can be borrowed

[Image Description: A three-panel diagram illustrating the mechanics of MakerDAO for borrowing and managing DAI, specifically focusing on initial debt position, normal debt repayment, and liquidation.

**Panel 1: 1. Initial Debt Position**
- **Borrower** provides **1 ETH = $2,000** collateral.
- **Loan Issued**: 1,000 DAI Loan.
- The collateral is locked in a vault represented by a 'M' logo.

**Panel 2: 2a. Normal Debt Repayment**
- **Borrower** repays debt by returning **1,000 DAI Loan + 20 DAI Interest**.
- **Collateral Returned**: 1 ETH.
- The vault (M logo) returns the collateral.

**Panel 3: 2b. Liquidation of Collateral**
- This panel shows what happens if the collateral value drops.
- **Borrower**'s collateral is now **1 ETH = $1,400**.
- A "Below 1.5 Collateral / Debt Threshold" indicator suggests undercollateralization.
- An **Auction** process is triggered.
- **Collateral Auctioned**: 1 ETH.
- **Proceeds of Auction Used to Repay Loan**: 1,000 DAI Loan + 20 DAI Interest + 133 DAI Penalty.
- **Remaining Collateral Returned** to Borrower: 0.176 ETH.
- The vault (M logo) is involved in this process.

Source: Messari.io]

---

# Example: The mechanics of stablecoin DAI

**Main objective of the smart contract**: 1 DAI ≈ $1

[Image Description: A diagram illustrating the mechanics of DAI stablecoin issuance, appreciation, and depreciation scenarios.

**Top Left: Initial Setup**
-   **5 ETH** (1 ETH = $200) are deposited as collateral into a **VAULT** (smart contract).
-   This generates a **loan to mint 500 DAI** (1 DAI = $1).
-   **VALUE of COLLATERAL (5 ETH) = $1,000**.
-   A bar graph shows: 333 (over collateralization buffer), 167 (space between buffer and actual loan), 500 (actual loan).
-   **Collateralization factor**: 150%.
-   **Maximum loan**: 1,000/1.5 = 667 DAI.
-   **Actual loan**: 500 DAI.
-   **500 DAI minted**.

**Middle Right: Scenario 1 - ETH appreciates 50% ($200 → $300)**
-   **VALUE of COLLATERAL (5 ETH) = $1,500**.
-   A bar graph shows: 500 (over collateralization), 250 (new buffer), 250 (additional loan), 500 (previously minted).
-   **Collateralization factor**: 150%.
-   **Maximum loan**: 1,500/1.5 = 1,000 DAI.
-   **Actual loan**: 500 DAI (ratio now 300%).
-   **Additional loan**: 250 DAI.
-   **New loan**: 750 DAI (ratio 200%).

**Bottom Right: Scenario 2 - ETH depreciates 25% ($200 → $150)**
-   **VALUE of COLLATERAL (5 ETH) = $750**.
-   A bar graph shows: 250 (over collateralization), 500 (previously minted).
-   **Collateralization factor**: 150%.
-   **Maximum loan**: 750/1.5 = 500 DAI.
-   **Actual loan**: 500 DAI (ratio now 150%).
-   **Liquidation**:
    -   Keeper sells 3.33 ETH = 500 DAI (pays off loan).
    -   Keeper gets 0.2 ETH (incentive fee for doing liquidation).
    -   Vault holder ends up with: 1.47 ETH = $220, 500 DAI = $500, Total $720*.
    -   *Gas fees and interest on the loan not included for simplicity.

Source: Derived from Harvey et al, 2021]

---

# Some risk parameters controlled by MakerDAO (MKR holders)

**Debt Ceiling**: Max amount of debt that can be created by a single collateral type, ensuring diversification in the Maker Protocol's collateral portfolio

**Stability Fee**: % charged on the amount of DAI generated from a Vault's collateral, sent to Maker Buffer

**Liquidation Ratio**: A low Liquidation Ratio means Maker governance expects low volatility of collateral

**Liquidation Penalty**: A fee added to a Vault's total outstanding generated DAI if a liquidation occurs to encourage Vault owners to keep appropriate collateral levels

**Auction Bid Duration**: Time before an individual bid expires and the auction closes during liquidation of under-collateralized Vaults

---

# Problems that MakerDAO aims to solve

| Traditional Finance Problem             | MakerDAO Solution                                                                                                                                                                                                                                                            | Inefficiency: Acquiring a loan involves costs of time and money.             | Instant liquidity at the push of a button with minimal transaction costs.                                        |
|-----------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------|
| **Centralized control**: Interest rates are influenced by the U.S. Federal Reserve and access to loan products controlled by regulation and institutional policies. | MakerDAO platform is openly controlled by the MKR holders.                                                                                                                                                                     | **Lack of interoperability**: Cannot trustlessly use USD or USD-collateralized token in smart contract agreements. | Issuance of DAI, a permissionless USD-tracking stablecoin backed by cryptocurrency. DAI can be used in any smart contract or DeFi application. |
| **Limited access**: Obtaining loans is difficult for a large majority of the population.         | Open ability to take out DAI liquidity against an overcollateralized position in any supported ERC-20 token. Access to a competitive USD-denominated return in the DSR. | **Opacity**: Unclear collateralization of lending institutions.            | Transparent collateralization ratios of vaults visible to entire ecosystem.                                    |

Source: Harvey et al. 2021

---

# Was DAI successful?

[Image Description: A line graph titled "DAI price (2020-2025)" showing the price of DAI over time, with a DAI token logo on the top right.
- The y-axis represents the price of DAI, ranging from $0.96 to $1.06.
- The x-axis represents years from January 1, 2021, to January 1, 2024 (implied to 2025 by title).
- The line graph shows that DAI's price generally hovers very close to $1.00, demonstrating its stability as a stablecoin.
- There are minor fluctuations, occasionally dipping slightly below $1.00 (e.g., around late 2022) or rising slightly above it, but it consistently returns to the $1.00 peg.
- This indicates that DAI has largely been successful in maintaining its peg to the US dollar.

Source: Kraken]

---

# DeFi Peer-to-Pool Model

[Image Description: A diagram illustrating the "DeFi Peer-to-Pool Model" structured into two main components: Incentive Mechanisms and Pricing Mechanisms, and how various participants interact with DeFi Protocols.

**Left Side: Incentive Mechanisms**
-   A roof-like structure represents "Incentive Mechanisms."
-   **Governance Users**: Have "Control Parameters" and "Earn Fees" from the "DeFi Protocol."
-   **DeFi Users (Capital Providers)**: "Lock Capital" into the "DeFi Protocol" and "Earn Fees."
-   The "DeFi Protocol" is central to this interaction, managing capital and fees based on governance and user contributions.

**Right Side: Pricing Mechanisms**
-   A similar roof-like structure represents "Pricing Mechanisms."
-   **DeFi Users (Service Customers)**: "Exploit Services" and "Pay Fees" to the "DeFi Protocol."
-   **Keepers/Arbitrageurs/Oracle Operators**: "Trigger State Updates" and "Earn Fees" from the "DeFi Protocol."
-   The "DeFi Protocol" processes these services, fees, and state updates.

Both sides show a continuous flow of interactions, highlighting the decentralized nature where users, capital providers, and operators interact directly with the protocol via predefined rules, rather than traditional intermediaries.

Source: Auer et al, 2023]

---

# Decentralized exchanges (DEXs), liquidity pools and Uniswap

Having exchanges available and operational 24/7 is essential for DeFi applications. **DEXs enable P2P transactions with no counterparty risk where users retain full custody of funds until the trade is completed**

**Matching mechanisms** used by DEXs: Order Book or **Liquidity Pool (LP)**. Liquidity Pools are collections of paired tokens stored in smart contracts, ready to be exchanged. **Anyone can become a Liquidity Provider by supplying assets to both sides of the market**

**Uniswap**: launched in 2018 on Ethereum, it supports the exchange of many ERC-20 tokens, **charges a fee for every trade (~0.3%) which is (mostly) paid back to the liquidity providers based on their contribution to the liquidity pool**

[Image Description: A flow diagram illustrating how a Liquidity Provider (LP) earns fees in a DEX like Uniswap, and how a Liquidity Taker interacts with the pool.

**Left Side: Liquidity Provider**
1.  A "Liquidity-provider" supplies assets to a pool.
2.  The pool is shown as a circle split into two halves: "30,000 units of Tether ($30,000)" and "10 units of ETH ($30,000)". This indicates the initial balance or contribution.
3.  The liquidity provider receives a "10% of Total Trading fee".
4.  The output from the liquidity provider is "3,000 units of Tether" and "1 unit of ETH" (indicating a specific contribution ratio).
5.  Text "10% of Total Liquidity" is also shown at the bottom.

**Right Side: Liquidity Taker**
1.  A "Liquidity-taker" interacts with the pool.
2.  The pool shows an input of "3,000 units of Tether + Transaction fee" (presumably from the liquidity taker wanting to swap Tether for ETH).
3.  The pool then outputs "1 unit of ETH" to the liquidity taker.
4.  The visual implies that the liquidity provider benefits from the transaction fees generated by liquidity takers interacting with the pool.

Source: Derived from Aramonte et al. (2021)]

---

# How is the exchange price determined in a LP-based DEX?

**Automated Market Makers (AMMs)** are price mechanisms used by liquidity pools. These algorithms adjust prices dynamically, making it more expensive to purchase an asset from the trading pair as the ratio of that asset to the others in the pool decreases

Several AMMs formulas exist, with the **Constant Product Market Maker (CPMM) K = x \* y** being one of the most used

**First introduced by Uniswap V1**, the exchange price is determined by the ratio of tokens in the pool and ensures that the price of the assets remains the one specified by the AMM

The exchange price adjusts based on supply and demand. Emptying a token reserve is infinitely costly, ensuring perpetual liquidity

[Image Description: A graph illustrating a "Bonding Curve of a CPMM" (Constant Product Market Maker) and how the exchange price is determined in a Liquidity Pool (LP)-based Decentralized Exchange (DEX).

- The x-axis is "Reserve of Y" and the y-axis is "Reserve of X".
- A hyperbolic curve, the bonding curve, is shown, representing the constant product `K = X * Y`. The curve approaches the axes but never touches them, implying that emptying a token reserve is infinitely costly.
- Two points are marked on the curve:
    - **Point 0**: (Y0, X0) with a slope `P0 = Y0 / X0`.
    - **Point 1**: (Y1, X1) with a slope `P1 = Y1 / X1`.
- An arrow indicates a trade: `X1 = (X0 - ΔX0)`, where a certain amount of X (ΔX0) is removed from the pool.
- Correspondingly, `Y1 = (Y0 + ΔY0)`, where ΔY0 is added to the pool.
- The text "To purchase Δx Token X, Δy Token Y needs to be added for K to remain constant" explains the fundamental mechanism of AMMs.

Source: BIS, Aquilina et al. (2024)]

---

# Example: The Mechanics of an CPMM AMM

[Image Description: A two-scenario diagram explaining the mechanics of a Constant Product Market Maker (CPMM) in Uniswap for USDC/DAI. The core formula is K = x * y.

**Top Section: Instantaneous Exchange Rate (Initial State)**
- Shows 4 DAI and 4 USDC.
- Invariant (K) = 4 x 4 = 16.
- Exchange rate = 4/4 = 1.

**Scenario A: Low Liquidity**
- **Contract has low liquidity, 4 DAI, 4 USDC.**
- Initial state: 4 DAI, 4 USDC.
- User exchanges 4 DAI.
- Invariant = K = 8 x 2 = 16 (new state after transaction).
- User receives 2 USDC for their 4 DAI.
- New exchange rate = 4/2 = 2 vs 1 (previous).
- **Low market liquidity means high slippage.**

**Scenario B: More Liquidity**
- **Contract has more liquidity, 100 DAI, 100 USDC.**
- Initial state: 100 DAI, 100 USDC.
- User exchanges 4 DAI.
- New state: 104 DAI, 96.15 USDC (calculated to maintain K = 10,000, as (100+4)*(100-3.85) = 10,000).
- User receives 3.85 USDC for their 4 DAI.
- New exchange rate = 4/3.85 = 1.04 vs 1 (old).
- **Deep liquidity minimizes slippage.**

**Price slippage**: Difference between expected price vs price when trade is executed. A trader can set slippage tolerance, the lower (<1%) the better.

Source: derived from Harvey et al, 2021]

---

# Uniswap V1-V4 & the role of UNI token

*   **2018 - V1** (Constant Product Market Maker, CPMM)
*   **2020 - V2** (Generalized ERC-20 trading pairs allowed)
*   **2021 - V3** (Concentrated liquidity)
*   **2024 - V4** (Further pool customization and efficiency)

**UNI token**: Allow holders to **vote on protocol governance** (e.g. incentives to specific pools, whether a % fees generated by pools should be distributed among token holders, protocol upgrade)

It also **incentivizes liquidity providers** (UNI tokens can be used as additional reward other than transaction fees) and **supports the broader Uniswap ecosystem** (research, innovation)

[Image Description: Two charts and a large logo explaining Uniswap versions and the UNI token.

**Left Chart: Bonding Curve (Conceptual)**
- A simple graph with y and x axes, labeled.
- A curve is shown approaching but not touching the axes.
- Text on the graph says: "trades can happen at any point on the curve," and "reserves cannot go to 0 since k doesn't touch the axes." This illustrates the constant product formula (k = x*y) where k is constant, and liquidity is always available.

**Right Chart: Price Curve**
- A graph with y and x axes, labeled.
- A curve illustrating price behavior.

**Bottom Right: UNI Logo**
- A large, colorful Uniswap (UNI) logo.

Source: uniswap.org]

---

# Problems that Uniswap aims to solve

| Traditional Finance Problem             | Uniswap Solution                                                                                                                                                                                                                                                                                                                                                          | Inefficiency: Trades generally require two parties to clear.             | An AMM that allows constant access for trading against the contract.                                            |
|-----------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------|
| **Centralized control**: Exchanges that control which trading pairs are supported. | Allows anyone to create a new trading pair if it does not already exist and automatically routes trades through the most efficient path if no direct pair exists.                                                                                                                                                                     | **Lack of interoperability**: Ability to exchange assets on one exchange is not easily used within another financial application. | Any token swap needed for a DeFi application can utilize Uniswap as an embedded feature.                       |
| **Limited access**: The best investment opportunities and returns from liquidity providing are restricted to large institutions.         | Anyone can become a liquidity provider and earn fees for doing so. Any project can list its token on Uniswap to give anyone access to an investor. | **Opacity**: Unknown if the exchange truly owns all user's entire balance.            | Transparent liquidity levels in the platform and algorithmic pricing. |

Source: Harvey et al. 2021

---

# Have DEXs and Uniswap been successful?

[Image Description: Two line graphs showing the success metrics for DeFi revenue and Uniswap fees.

**Left Graph: Cumulative DeFi revenue (2020-2026)**
- A stacked area chart showing cumulative DeFi revenue in billions of U.S. dollars.
- The y-axis ranges from $0 to $6 billion.
- The x-axis represents years from 2020 to 2026.
- The graph shows a steady and significant increase in cumulative DeFi revenue, starting low in 2020 and rising sharply from 2023, projected to reach over $6 billion by 2026.

**Right Graph: Monthly Uniswap fees (2020-2025)**
- A bar chart showing monthly Uniswap fees in millions of U.S. dollars.
- The y-axis ranges from $0 to $300 million.
- The x-axis represents years from 2019 to 2026.
- The graph shows that Uniswap fees were initially low in 2019-2020, then experienced several spikes, particularly a large one reaching almost $250 million in late 2021.
- After a downturn in 2022, fees show recovery and consistent activity, indicating ongoing usage and revenue generation.

Source: Theblock.co, DeFi Lama]

---

# De-Fi risks

De-Fi proposes innovative products/services while reproducing a decentralized version of the traditional financial system, introducing new risks:

1.  **Smart contracts** in DeFi are vulnerable to bugs, hacks, and exploitation (e.g. rug pulls). Solutions like auditing are emerging to address these issues
2.  **Governance risks** arise when attackers accumulate tokens to manipulate protocol decisions, such as minting stablecoins fraudulently, though visibility on chain and tokens supply help mitigate those risks
3.  **Oracle risks** threaten DeFi by providing insecure data; solutions like Schelling-point oracles, API-based oracles, and custom application-specific oracles are being developed to improve security
4.  **Scaling issues** in DeFi arise from blockchains struggling to handle large numbers of financial transactions. Solutions like Layer 2 or building on more performant chains (e.g. XRPL, Solana) aim to address throughput limitations

---

# De-Fi risks

5.  **DEXs** eliminate counterparty risk and offer non-custodial platforms, but introduces issues like impermanent loss (due to price fluctuations within the pool)
6.  **Environmental concerns** exist with PoW blockchains due to high electricity usage, while PoS systems are much more sustainable
7.  **Custody risks** in DeFi include losing private keys in self-custody or hacks in third-party custody. Solutions like hardware modules, forms of insurance, and partial custody aim to mitigate these risks
8.  **Regulation** with increasing pressure for KYC/AML compliance and scrutiny of governance tokens. Excessive regulation could drive innovation elsewhere, while lax regulation could lead to exploitation

---

# Tokenization: Wrapped BTC

*   **Wrapped bitcoin (wBTC)**: ERC-20 version of BTC, backed 1:1 by proven BTC reserves. Launched in Jan 2019, **allows BTC integration on Ethereum**, increasing liquidy for dApps
*   Users **deposit BTC with selected merchants and custodians**, newly minted **wBTC are created and transferred back to users**. BTCs reserves are audited and verifiable on-chain
*   **How merchants and custodians enter and leave the network is controlled by the wBTC DAO**. This DAO does not have a governance token
*   The contract has around **30 members (mainly large crypto firms)** with 11 needed to invoke a change. The numbers of members/quorum can change over time. Having a group of issuers is **more decentralized than allowing a single custodian to control all wBTC supply**

---

# From DeFi to “institutional" DeFi

[Image Description: A table comparing "Institutional DeFi" and "Native DeFi" across several categories: Asset custody, Investors, Investor/asset protection, and Jurisdiction.

|                   | Institutional DeFi                                                                       | Native DeFi                                                                           |
|-------------------|------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------|
| **Asset custody** | Custody of underlying assets held by licensed digital asset custodians and/or licensed banks | Custody of underlying assets held by smart contracts                                  |
| **Investors**     | Investors would have been KYC'd by licensed financial institutions. Digital identities are created | Investors may not be KYC'd or may be KYC-ed by non-regulated institutions or non-standardised accepted standards |
| **Investor/asset protection** | Investor suitability tests. Non-cash assets protected according to terms and conditions | No investor suitability tests. No standardised terms and conditions governing asset protection |
| **Jurisdiction**  | DeFi structure sponsored and established by a licensed organisation                        | Established by "borderless” DAO                                                       |

Source: Deutsche Bank]

---

# 3. Central Bank Digital Currency (CBDC)

---

# Introducing CBDC

**CBDC**: Form of digital money, denominated in the national unit of account, which is a direct liability of the central bank

[Image Description: A Venn diagram illustrating the concept of Central Bank Digital Currency (CBDC) in relation to central bank money.

- The outermost circle is labeled "Central bank money" and contains a '$' symbol.
- Inside this, three overlapping circles represent different forms of money:
    -   **"Notes and coins"** on the left.
    -   **"Bank reserve"** on the right.
    -   **"Bank deposits"** at the bottom.
- The intersection of "Notes and coins", "Bank reserve", and "Bank deposits" contains **"CBDC"** at its center.
- Arrows and labels indicate additional characteristics:
    -   A large arrow from "CBDC" points to "Accessible to all".
    -   A large arrow from "CBDC" points to "Electronic form".
- A text box at the bottom states: "Equipped with new features and functions (e.g., smart contracts and cryptography) depending on design and technical feasibility".

Sources: BCG 2024]

---

# CBDC projects and status (2026)

[Image Description: A world map illustrating the status of Central Bank Digital Currency (CBDC) projects across different countries, color-coded by development stage. The legend defines the colors:
-   **Cancelled** (Red): Countries that have ceased their CBDC projects.
-   **Research** (Light Blue/Teal): Countries in the early research phase.
-   **Proof of concept** (Purple): Countries developing prototypes or proofs of concept.
-   **Pilot** (Orange): Countries conducting pilot programs.
-   **Launched** (Green): Countries that have officially launched their CBDC.

**Observations from the map:**
-   A significant number of countries are in the **Research** and **Proof of concept** phases (e.g., much of North America, South America, parts of Europe, Asia, and Africa).
-   Many countries, especially in Europe, appear to be in the **Pilot** phase.
-   A few countries, notably Nigeria, are marked as **Launched**.
-   Some regions (e.g., parts of Africa and the Middle East) show a mix of research and pilot stages.
-   Australia and parts of Southeast Asia are in the pilot phase.
-   A few countries, such as Russia, are shown in the Proof of Concept phase.
-   No countries are marked as "Cancelled" on the visible map.

Sources: cbdctracker.org]

---

# Introducing CBDC

**Two types of CBDC:**

*   **Wholesale**: Designed to circulate among financial institutions, not going to affect ordinary people
*   **Retail**: Intended for the general public (households and businesses), may have a profound impact on society

CBDCs can be either **account-based**, relying on some form of identification, or **token-based**, allowing for partial anonymity in payments. CBDCs can be based on DLT or other technological infrastructures

Over 90 central banks have communicated their research or development effort while some have already launched CBDCs or are conducting pilots.

There is no consensus on the need for CBDC issuance and its implications.
Questions on cross-border and privacy use of CBDCs remain unresolved

---

# Survey on CBDCs

[Image Description: Three bar/line graphs showing results from a survey on Central Bank Digital Currencies (CBDCs) as a percentage of respondents.

**Graph A: Engagement in CBDC work** (Line graph)
-   Y-axis: 60 to 100%
-   X-axis: Years 17 to 23 (2017-2023)
-   A single line shows "Share of central banks working on a CBDC" increasing steadily from around 65% in 2017 to over 90% in 2023.

**Graph B: Focus of work²** (Stacked bar chart)
-   Y-axis: 0 to 100%
-   X-axis: Years 18 to 23 (2018-2023)
-   Each bar represents a year, stacked by focus:
    -   **Retail** (Red): A significant portion, slightly decreasing over time but remaining dominant.
    -   **Wholesale** (Blue): A smaller, somewhat stable portion.
    -   **Both** (Light Blue): A small portion, also stable.
- The chart indicates that central banks primarily focus on retail CBDCs.

**Graph C: Type of work²** (Line graph)
-   Y-axis: 0 to 100%
-   X-axis: Years 18 to 23 (2018-2023)
-   Multiple lines show different stages of CBDC work:
    -   **Research/study** (Blue): Starts high, then declines, suggesting progress to later stages.
    -   **Experiment/proof of concept** (Orange): Rises, then stabilizes, indicating ongoing exploration.
    -   **Pilot** (Purple): Shows a clear upward trend, especially after 2020.
    -   **Working on a live CBDC** (Green dashed): Remains very low, almost negligible.
    -   **A live CBDC has been issued** (Black dotted): Also remains very low, indicating few countries have launched.
- This graph highlights the progression from research to pilots, with live CBDCs still rare.

Sources: BIS 2024]

---

# Global trends behind CBDC research & development

CBDCs can be seen in the context of the digitalization of economies which relates to **four global trends**:

1.  **Rise of Bitcoin and cryptocurrencies** to compete with traditional forms of money. However, these are more speculative assets rather than credible means of payment given their volatility
2.  **Advent of private sector-issued stablecoins**: Designed to maintain a stable value through backing of real assets. They are as good as the governance (and regulatory framework) behind the backing
3.  **Entry of big tech into payments**: Apple, Google, Amazon and Facebook have been actively investing in payments and the fintech landscape over the past few years

---

# Motivations for issuing a CBDC

In **advanced economies (blue)**: CBDC is seen as a tool to **promote financial safety and robustness** while increasing domestic **payments efficiency**

In **emerging market economies (red)**: The focus is on **financial inclusion** and access to payment services for the unbanked, demonstrating that motivations behind CBDC differ across jurisdictions

[Image Description: Two bar charts, side-by-side, illustrating the motivations for issuing a CBDC, broken down by General Purpose (Retail) and Wholesale CBDC, and distinguishing between Advanced Economies (AEs) and Emerging Market Economies (EMEs).

**Left Chart: General purpose (retail) CBDC**
-   Y-axis represents importance from 0 to 3 (1=not so important, 2=somewhat important, 3=important, 4=very important - though only 0-3 shown).
-   X-axis shows motivations: Payment safety/robustness, Payment efficiency (domestic), Financial stability, Monetary policy implementation, Payment efficiency (cross-border), Financial inclusion.
-   **AEs (blue bars)** generally rate Payment safety/robustness and Payment efficiency (domestic) higher.
-   **EMEs (red bars)** rate Financial inclusion and Payment efficiency (cross-border) higher.

**Right Chart: Wholesale CBDC**
-   Similar axes and categories as the retail chart.
-   **AEs (blue bars)** show high importance for Payment safety/robustness and Financial stability.
-   **EMEs (red bars)** also show high importance for Payment safety/robustness and Financial stability, but Financial inclusion remains a significant factor as well.

Overall, the charts demonstrate that advanced economies prioritize stability and efficiency, while emerging market economies place more emphasis on financial inclusion and cross-border payments.

Source: BIS survey, 2020]

---

# Motivations for issuing a CBDC

[Image Description: Two multi-line graphs showing the average importance (on a scale of 1 to 4, where 1 is not so important and 4 is very important) of different motivations for issuing a CBDC, broken down by retail and wholesale CBDC, and distinguishing between Advanced Economies (AEs) and Emerging Market Economies (EMEs) from 2018 to 2023.

**Top Graph: Retail CBDC**
-   Y-axis: Importance from 1 to 4.
-   X-axis: Years 18 to 23 for each motivation category.
-   Motivation categories: Financial stability, Monetary policy implementation, Financial inclusion, Payments efficiency (domestic), Payments efficiency (cross-border), Payments safety/robustness.
-   **AEs (blue diamonds)** generally rate financial stability, domestic payments efficiency, and payments safety/robustness higher (often above 3).
-   **EMEs (red circles)** consistently rate financial inclusion and cross-border payments efficiency higher than AEs, and their ratings for these categories tend to be stable or increase over time, often above 3.

**Bottom Graph: Wholesale CBDC**
-   Similar axes and categories as the retail graph.
-   **AEs (blue diamonds)** show consistently high importance for payments safety/robustness, financial stability, and domestic payments efficiency.
-   **EMEs (red circles)** also rate payments safety/robustness and financial stability high, but financial inclusion, while less emphasized than in retail CBDC, still shows significant importance. Payments efficiency (cross-border) also remains a key driver for EMEs.

The graphs highlight distinct priorities between AEs and EMEs in their CBDC considerations over the years, with EMEs generally more focused on inclusion and cross-border aspects, and AEs on stability and domestic efficiency.

Source: BIS survey, 2024]

---

# Measuring CBDC activity

CBDCs are more advanced in more **digitised economies** (measured by mobile cellular subscriptions) and in countries with a **high capacity for innovation** (measured by WIPO innovation output score)

**Retail CBDC** is more advanced where the informal economy is larger as this may help to formalise informal activities

**Wholesale CBDC** is more advanced in markets with greater financial development, as the system may receive higher demand for efficient clearing and settlement services

CBDC issuance might also lead to an **intensification of the competition between global currencies**, and the need for central banks to respond (or not) to CBDC issuance in other jurisdictions

CBDC work may be driven by domestic motives but questions such as "**Could CBDCs promote digital dollarisation?**” or the impact of CBDCs on cross-border transactions are current area of debate

---

# The monetary system with a retail CBDC

[Image Description: Two diagrams illustrate the monetary system, with the top diagram showing the direct retail CBDC model and the bottom diagram showing an intermediated retail CBDC model.

**Top Diagram: Direct Retail CBDC**
-   **Central Bank** block contains "Securities, gold, foreign reserves", "Coins and banknotes", "CBDC", and "Reserves".
-   "Issuance" flows from "Central Bank" to "Payment System" and "User Device", with "Legal claim" indicated.
-   "Direct claim" arrows connect "Central Bank" (Reserves) and "CBDC" to "Retail CBDC" (a separate block).
-   "Retail CBDC" is defined as "a central bank liability, a form of 'digital cash'".
-   "Consumer's bank deposits" are linked via "Claim" to "Commercial bank" which holds "Reserves", "Deposits", "Loans (risky)", and "Equity".
-   "Cash" is shown separately, also with "Legal claim".

**Bottom Diagram: Intermediated Retail CBDC**
-   This section shows two levels of "Private Institutions" and "Central Bank".
-   **Central Bank** "Issuance" flows to "Distribution" and "Payment System" before reaching "User Device".
-   **Private Institutions** also have "Issuance" flowing to "Distribution" and "Payment System" before reaching "User Device".
-   This highlights a system where central bank issues to private institutions, which then distribute to users.

The diagram visualizes the flow of money and claims in a system incorporating a retail CBDC, distinguishing between central bank and commercial bank liabilities and functions.

Source: Auer and Böhme (2021)]

---

# Direct retail CBDC architecture

The central bank handles all retail payments and digital wallets while **intermediaries only perform KYC/AML checks**. A single-tier system where payments are recorded in real time is undesirable and very complex to execute for a single entity

All central banks considering CBDC assume the private sector will play an important role in providing financial services to households and businesses (credit cards, loans, digital wallets etc.)

[Image Description: A flow diagram illustrating a "Direct retail CBDC architecture" where the central bank manages all retail payments.

**Left Block: Single-tier retail CBDC**
-   Labeled "Direct CBDC".
-   Shows "Assets 600".
-   Inside, "CBDC" is divided into "A: 200", "B: 100", "C: 300".

**Right Block: Central bank interactions**
-   Three separate flows (A, B, C) originate from the CBDC allocations.
-   Each flow goes through an "Intermediary or central bank onboard (KYC)" step before reaching the "Central bank handles retail payments".

**Legend:**
-   **Legal claim**: Lines represent legal claims.
-   **Communications during payment: Real-time**: Lines with single arrows represent real-time communications.
-   **Person or pseudonym**: Icons representing individuals.
-   **Merchant**: Icons representing merchants.

**Key points:**
-   "CBDC is a claim on central bank."
-   "Intermediaries or central bank onboard (KYC)."
-   "Central bank handles retail payments."

Source: Auer and Böhme (2021)]

---

# Hybrid retail CBDC architecture

**Two-tier structure with direct claims on the central bank while payments and/or allocation are handled by intermediaries such as payment service providers (PSP)**

If a PSP fails, the central bank must be able to honour claims which means it has to retain a copy of all retail CBDC holdings. This may not be ideal due to concerns about privacy and data security

[Image Description: A flow diagram illustrating a "Hybrid retail CBDC architecture," which is a two-tier system.

**Left Block: Two-tier retail CBDC**
-   Labeled "Hybrid CBDC".
-   Shows "Assets 600".
-   Inside, "CBDC" is divided into "A: 200", "B: 100", "C: 300".

**Middle Block: Central bank records retail balances**
-   A section for "Central bank records retail balances" and "Central bank".
-   Two "CBDC-PSP" entities are shown: "CBDC-PSP X" and "CBDC-PSP Y".

**Right Block: Interactions and claims**
-   From CBDC-PSP X, flows go to "A" and "B" (representing intermediaries).
-   From CBDC-PSP Y, a flow goes to "C" (representing another intermediary).
-   **Key points:**
    -   "CBDC is a claim on central bank."
    -   "Intermediaries onboard (KYC) and handle retail payments."
    -   "Central bank periodically (e.g. hourly) records retail balances."

**Legend:**
-   **Legal claim**: Lines represent legal claims.
-   **Communications during payment: Real-time**: Lines with single arrows represent real-time communications.
-   **Deferred**: Dashed lines with single arrows.
-   **Person or pseudonym**: Icons representing individuals.
-   **CBDC payment service provider (PSP)**: Icons representing PSPs.
-   **Merchant**: Icons representing merchants.

The diagram shows that PSPs handle payments, but the central bank retains periodic records of retail balances to honor claims if a PSP fails.

Source: Auer and Böhme (2021)]

---

# Intermediated retail CBDC architecture

The central bank has only information of **wholesale balances** of the PSPs and **no information/direct visibility on retail transactions** but still needs to honour claims of which it has no direct record

Thus PSPs would need to be **closely supervised** to ensure that the wholesale holdings they communicate to the central bank add up to the sum of all retail accounts

[Image Description: A flow diagram illustrating an "Intermediated retail CBDC architecture," a two-tier system where the central bank focuses on wholesale balances.

**Left Block: Two-tier retail CBDC**
-   Labeled "Intermediated CBDC".
-   Shows "Assets 600".
-   Inside, "CBDC" is divided into "X: 300" and "Y: 300". A magnifying glass icon is over this section, suggesting the central bank only sees aggregates.

**Middle Block: Central bank records wholesale balances**
-   A section for "Central bank records wholesale balances" and "Central bank".
-   Two "CBDC-PSP" entities are shown: "CBDC-PSP X" and "CBDC-PSP Y".
-   "CBDC-PSP X" receives "X: 300" from the central bank's CBDC.
-   "CBDC-PSP Y" receives "Y: 300" from the central bank's CBDC.

**Right Block: Interactions and claims**
-   From CBDC-PSP X, flows go to "A" and "B" (representing intermediaries).
-   From CBDC-PSP Y, a flow goes to "C" (representing another intermediary).
-   **Key points:**
    -   "CBDC is a claim on central bank."
    -   "Intermediaries onboard clients (KYC) and execute retail payments."
    -   "Central bank processes wholesale payments."

**Legend:**
-   **Legal claim**: Lines represent legal claims.
-   **Communications during payment: Real-time**: Lines with single arrows represent real-time communications.
-   **Deferred**: Dashed lines with single arrows.
-   **Person or pseudonym**: Icons representing individuals.
-   **CBDC payment service provider (PSP)**: Icons representing PSPs.
-   **Merchant**: Icons representing merchants.

The diagram emphasizes that the central bank manages wholesale balances with PSPs, and PSPs handle retail payments, meaning the central bank does not have direct visibility into individual retail transactions.

Source: Auer and Böhme (2021)]

---

# Major CBDC projects in Latin America and the Caribbean

|                      | Ecuador       | Uruguay         | The Bahamas              | East Caribbean                  | Jamaica                  |
|----------------------|---------------|-----------------|--------------------------|---------------------------------|---------------------------|
| **Architecture**     | Direct¹       | Hybrid          | Hybrid²                  | Hybrid³                         | Hybrid⁴                   |
| **Infrastructure**   | Centralised   | Centralised     | DLT and Centralised      | DLT                             | Centralised               |
| **Cross-border use** | National use only | National use only | National use only        | Use by EC residents only        | National use only         |
| **Offline use**      | Available     | Available       | Possible⁵                | Possible⁶                       | Possible                  |
| **Users' personal data** | Held on the central bank platform | Anonymous but traceable | Can be accessed only by user's wallet provider | Can be accessed only by user's financial institution | Can be accessed only by user's wallet provider |
| **Transaction registry** | Held on the central bank platform | Managed by a private company | Central bank keeps the ledger of all individual transactions and holdings | Held on the blockchain          | Central bank can access retail ledger but not the user's identity |
| **Current status**   | Operated between 2014 and 2018 | Pilot concluded in April 2018 | Live CBDC                | Live CBDC                 | Pilot concluded in December 2021. Rollout planned for 2022 |

Source: Alfonso, Kamin and Zampolli (2022)

---

# Technology & system security

Central banks are considering **permissioned DLT** (networks of known and vetted validators). There is a debate on whether a centralized operational design is superior to a permissioned DLT

Cash has value to consumers because it is anonymous, protecting individuals' privacy. A fully anonymous CBDC could facilitate illicit transactions, money laundering, terrorism and tax evasion

**Multiple issues with maintaining a full record of transactions attached to users' identities**:

1.  The central bank becomes an **attractive honeypot of data to hackers**
2.  The CBDC may favor **state surveillance** allowing authorities to track individuals and block access to payments at their will

A proposal for **cash-like privacy** for users while addressing regulatory constraints include the adoption of **zero-knowledge proof**

---

# CBDC Implications

1)  **Effect on commercial banks**: CBDC may adversely impact lending and investment if commercial banks need to make their deposits attractive (compete), increasing costs of funds for commercial banks

    CBDCs could also modify the structure of the banking system, leading to a more concentrated banking sector where few banks have access to large funding markets (network effect)

2)  **Effects on financial stability**: CBDCs can alert the central bank as to whether a bank run is under way. With real-time data, the central bank can react quickly preventing a situation from deteriorating

    Central bank deposits are guaranteed however, citizens can “run” on the CBDC by getting rid of it for alternative assets if they believe CBDC will lose its purchasing power in the future

    Achieve allocation efficiency, financial stability and price stability all at once will be hard for most central banks

---

# CBDC Implications

3)  **Sharpen monetary policy**: Promptly act in case of emergency

    Calibrate interest rate establishing optimal inflation targets in all stages of the business cycle and eliminate the presence of liquidity traps

    Enables information-specific monetary transfers to those who need it the most vs helicopter money, which affects all households in the same way

    Directly implement policy rather than relying on the indirect and imperfect banking channel. Transfers and interest rates can be conditioned on data or the stage of the business cycle

    CBDCs could be designed to preclude or limit their use outside the issuing country, e.g. through limits on non-resident holdings or fees on very large or frequent cross-border transactions

---

# Cross-border payments

Cross-border payments are costly, often slow, suffer from low traceability/transparency and are not widely accessible. The **G20 has made enhancing cross-border payments a priority**

Faster, cheaper, more transparent and more inclusive cross-border payment services would **support economic growth, international trade and financial inclusion**

Frictions are rooted in differences between domestic payment systems (e.g. opening hours, technical standards, data requirements). **Coordination on CBDC designs**, would address legacy systems issues

Most CBDC projects focus on domestic use cases however **interoperable features to reduce frictions in cross-border payments are in development**

**Cross-border CBDC** could allow a more diverse group of banks and non-banks to access to central bank money for settling payments, leading to a greater variety of front-end cross-border payment services

---

# A list of cross-border CBDC projects

| Experiment design   |              | Jura                    | Dunbar                    | mBridge                     | Icebreaker                   | Mariana                           |
|---------------------|--------------|-------------------------|---------------------------|-----------------------------|------------------------------|-----------------------------------|
|                     | BISIH centres | CH                      | SG                        | HK                          | SE                           | EU, SG, CH                        |
|                     | Central banks | BdF, SNB                | MAS, SARB, RBA, BNM       | HKMA, BoT, PBOC, CBUAE      | CBs of SE, NO and IS         | BdF, MAS, SNB                     |
|                     | Output       | Prototype               | Prototype                 | Pilot                       | PoC                          | PoC                               |
|                     | Type of CBDC | Wholesale, Intraday     | Wholesale, O/N w/o interest | Wholesale, Intraday & O/N   | Retail                       | Wholesale                         |
|                     | Currencies   | EUR, CHF                | AUD, MYR, SGD, SAR        | HKD, CNY, THB, AED          | ILS, NOK, SEK                | EUR, SGD, CHF                     |
|                     | Transaction type | Real value              | Simulated                 | Real value                  | Simulated                    | Simulated                         |
|                     | Interoperability model | Common plat. w subnetworks | Common platform           | Common platform             | Hub and spoke                | Common platform for FX            |
|                     | DLT          | Corda                   | Corda, Quorum             | mBridge Ledger              | Corda, Hyperledger Besu, Ethereum Quorum | Ethereum                          |
|                     | Operator     | Private                 | Central banks             | Central banks               | Central banks                | Central banks                     |
|                     | Extra use cases | PvP¹, DvP², offshore  | PvP¹, offshore            | PvP                         | PvPvP                        | FX trading, PvP                   |

Source: BIS, 2023

---

# 4. Group Assignment

---

# Group assignment (30%)

**12-minute video and in class presentation**

**Topic**: Students will investigate the development in central bank digital currency (CBDC) happening in a country/central bank of their choice (e.g. EU(ECB), USA, China, Japan, Canada, Israel etc.). As an example, students can refer to the Bank of England CBDC strategy presented in class by the lecturer

**Format**: Groups of max 5 students, create a 12-minute video recording and a 12 slides presentation in which the CBDC strategy and its results are analyzed. In the first slide you should state clearly the title, group members with their institutional email addresses, date and name of the module

**Deadline**: The video and presentation need to be submitted by one member of the group by **12 noon, 23 Mar 2026**. More details on the submission process will be provided closer to date

**Evaluation**: You will be given **15 minutes (12 minutes presentation + 3 minutes Q&A session)** to present the group assignment during **week 10** and the work will be evaluated based on the content and quality of both presentation and video

---

# Group assignment: guidance

## Presentation Structure:

| Considerations                  | Description                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
|---------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **1. Objectives**               | Central bank identifies the needs and problem(s) that a retail CBDC would address, and the full array of possible (other) solutions. Central bank assesses cash and non-cash use and trends                                                                                                                                                                                                                                                                                                             |
| **2. Implementation & Infrastructure** | Central bank identifies project management approach and involves key stakeholders. Central bank assesses CBDC design features based on policy objectives (point 1) and country circumstances, including aspects of cybersecurity, user-centricity, flexibility, and financial integrity.                                                                                                                                                                                                             |
| **3. Legal Framework**          | Central bank identifies constraints posed by legal framework, including legal tender definition.                                                                                                                                                                                                                                                                                                                                                                                                    |
| **4. Governance, Organization, Risk Management** | Central bank identifies decision-making structure relevant for CBDC, organization structure (including innovation hub and/or sandbox), and operational risks (including outsourcing/cloud computing). |

## CBDC Central Bank Internal Organization Analysis:

*   What central bank objectives and/or functions will the CBDC serve?
*   What are the technical requirements for CBDC?
*   What are the internal organization requirements?
*   What are the domestic legal requirements and limitations to CBDC?
*   How will transparency and accountability over the CBDC be shaped?

Source: IMF 2020

---

# Technical specifications for CBDC

| Requirement                   | Summary                                                                  |
|-------------------------------|--------------------------------------------------------------------------|
| Anonymous or pseudonymous     | Transactable without revealing parties' identities                       |
| Secure                        | Secure against cyber and physical attacks                                |
| Divisible                     | Subdivisable as needed                                                   |
| Future-proof                  | Capable of upgrading without impacting operations                        |
| High-throughput capable       | Capable of 20,000 transactions per second                                |
| Innovation-ready              | Capable of handling innovative features and services                     |
| Instantaneous and final       | Near-instantaneous, real-time, with settlement finality                  |
| Interoperable                 | Interoperable with traditional payment systems and other CBDCs           |
| Non-reproducible              | Cannot be copied and reused                                              |
| Usable online                 | Securely usable online                                                   |
| Usable offline                | Securely usable offline                                                  |
| Resilient                     | 99.9999% operational availability 24/7/365                               |
| Transferrable                 | Transferrable to others                                                  |

---

# Summary

**Asset-backed cryptocurrencies can serve as a counterpoint for fiat**. They allow traders to anchor their transactions to less volatile and risky asset

**De-fi aims to be an alternative to traditional finance**. Decentralization, access, efficiency, interoperability and transparency are all positive developments. However, it introduces **new types of risks** including smart contract, governance, oracle, scaling, DEXs, custodial, environmental and regulatory

Some risks will never be eliminated but experience will inform best practices. In the long run only **De-fi protocols with strong liquidity and utility will thrive**

If properly designed, **CBDC presents an opportunity for a modern digital payment system** providing finality, liquidity and integrity. Aligning regulatory, supervisory and oversight frameworks is challenging and the effects on the banking industry are still unclear

---

# Next lecture

*   Cryptoeconomics, integrity and consensus
*   Digital assets
*   Tokenomics & Valuation