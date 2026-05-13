# 39698 Blockchain, Financial Applications and Cybersecurity

# Cryptoeconomics and Digital Asset Valuation

Dr Francesco Pierangeli
f.pierangeli@bham.ac.uk
Birmingham Business School

[Image Description: A white background with a dark blue banner at the top containing the course code and title. Below the main title "Cryptoeconomics and Digital Asset Valuation", the presenter's name, email, and institution are listed. In the bottom right corner, there's a light grey network diagram with interconnected nodes, some highlighted in blue and red, suggesting a decentralized or networked structure.]

# Overview

1. Cryptoeconomics, integrity and consensus
2. Digital assets
3. Tokenomics & Valuation
4. Individual Assignment

Dr Francesco Pierangeli
39698 Blockchain, Financial Applications and Cybersecurity
1

# 1. Cryptoeconomics, integrity and consensus

Dr Francesco Pierangeli
39698 Blockchain, Financial Applications and Cybersecurity
2

# Satisfaction with the current financial system

[Image Description: A bar chart and two donut charts showing perceptions of the current financial system by different generations.

**Top Section:**
*   **GenZ's perception of current financial system:** A donut chart shows 6% satisfied (blue slice) and 94% unsatisfied (dark blue).
*   **Millennials' perception of current financial system:** A donut chart shows 9% satisfied (blue slice) and 91% unsatisfied (dark blue).

**Bottom Section: Financial system perception by generation (Gen Z, Millennial, Gen X, Boomer) across three statements.**
*   **Financial system is designed to benefit corporation over consumers:**
    *   Gen Z: 57%
    *   Millennial: 44%
    *   Gen X: 42%
    *   Boomer: 50%
*   **Financial system is run by people who are out of touch with most Americans:**
    *   Gen Z: 57%
    *   Millennial: 45%
    *   Gen X: 38%
    *   Boomer: 43%
*   **Financial system works better for older generation than younger generation:**
    *   Gen Z: 39%
    *   Millennial: 25%
    *   Gen X: 15%
    *   Boomer: 11%

The bars are colored turquoise, light green, light blue, and dark blue for Gen Z, Millennial, Gen X, and Boomer, respectively. The source is Coinbase, Bernstein analysis.]

Dr Francesco Pierangeli
39698 Blockchain, Financial Applications and Cybersecurity
3

# A multi-chain world

[Image Description: A complex diagram illustrating a "multi-chain world" centered around the Ethereum ecosystem and Bitcoin ecosystem, connected by centralized and decentralized bridges.

**Central Element:**
*   At the center, a stylized Ethereum logo (diamond shape) is connected to various categories.

**Around Ethereum Ecosystem:**
*   **Stablecoins:** Represented by icons like a dollar sign ($), a "D" (presumably Dai), and a "T" (presumably Tether).
*   **DeFi (Decentralized Finance):** Represented by stylized letters "A" and a unicorn head (Uniswap).
*   **NFTs (Non-Fungible Tokens):** Represented by icons like "CryptoPunks" and "Bored Ape Yacht Club" logos.

**Bitcoin Ecosystem (left side):**
*   Represented by a large "B" in an orange circle.
*   **Bitcoin Ecosystem description:**
    *   **Use Case:** Non-Sovereign, store of value reserve asset
    *   **Protocol Emphasis:** Decentralization, security, monetary policy
    *   **Tradeoff:** Base Layer Scalability, Speed and Functionality

**Ethereum Ecosystem (top right side):**
*   **Ethereum Ecosystem description:**
    *   **Use Case:** Allow for complex financial transactions via smart contracts
    *   **Protocol Emphasis:** Speed and Functionality
    *   **Tradeoff:** Less Decentralized

**Connecting element:**
*   A dashed line labeled "Centralized and Decentralized Bridges and Intermediaries to connect multiple ecosystems" extends from the central Ethereum logo towards the Bitcoin "B" and other components.

The diagram shows a network of interconnected cryptocurrency concepts and platforms. Source: Fidelity.]

Dr Francesco Pierangeli
39698 Blockchain, Financial Applications and Cybersecurity
4

# System integrity

The goal of a blockchain is to achieve system integrity without central authority

Blockchain differs from other decentralized P2P networks as it provides users **economic incentives** to participate, **rewards** to maintain the system while **punishing** those who do not act ethically

**Cryptoeconomics systems** regulate the **distribution of efforts** while preserving information security

Some questions arise:
Are users willing to **adopt** the platform?
Do users contribute the required resources to the **community**?
Do users **participate in the governance** that allows the platform to adapt and survive?

Dr Francesco Pierangeli
39698 Blockchain, Financial Applications and Cybersecurity
5

# Defining Cryptoeconomics

**Cryptoeconomics:** Study of **incentives** and **mechanisms** that secure and govern blockchain networks. Inspired by how economic incentives are used in the Bitcoin protocol

➢ **Interdisciplinary field** that draws on concepts from monetary economics, cryptography and game theory in the design of P2P systems

➢ Economic incentives **increases the complexity of the system**, leading to an **increased attack surface** and variety of **vulnerabilities**

➢ **Incentive alignment** among network participants is a key to **reaching consensus** (e.g. Bitcoin mining is designed to be more profitable to contribute to the network than attack it)

Dr Francesco Pierangeli
39698 Blockchain, Financial Applications and Cybersecurity
6

# Link with different fields in economics

**Contract theory:** How economic actors construct arrangements under **asymmetric information** to align their interests (e.g. transactional terms, dispute resolution, escrow)

**Market design:** How to design **well-functioning markets** for goods and services, including pricing mechanisms, searching costs, matching and negotiation. It employs algorithms and experiments

**Economics of information:** How **information asymmetries affects markets** (adverse selection, moral hazard). This includes reputation, signaling and the communication infrastructure that supports a platform

**Monetary economics:** Who is allowed to issue tokerns, how the issuance is regulated and structured. The role of money in the system (medium of exchange, store of value and unit of account)

**Social choice:** How a system can reach **optimal collective decisions**, analysis of group decision-making, combining individual preferences and heterogenous interests

Dr Francesco Pierangeli
39698 Blockchain, Financial Applications and Cybersecurity
7

# Consensus and distributed systems

**Cryptoeconomics is embedded into several layers:**

**Consensus Layer** refers to **information security** of a **network** (e.g. methods for creating new blocks and processing transactions thus achieving consensus)

**Incentive Layer** refers to the **native token**, market or mechanism capacities offered by platforms

**Contract Layer** entails the creation of **digital assets** (e.g. Stablecoins, NFTs, DeFi tokens) using agreed upon standards (e.g. ERC-20, ERC-721)

**Tokens** incentivize different behaviors and coordination (utility vs governance vs security tokens)

[Image Description: A diagram titled "Cryptoeconomics is embedded into several layers" showing a stack of five layers in a blockchain system, each with bullet points describing its function. The "Consensus Layer" and its description are highlighted with a yellow box, indicating its connection to the adjacent text.

*   **Application Layer**
    *   Wallets, exchanges
*   **Contract Layer**
    *   Script code and smart contracts
*   **Incentive Layer**
    *   Issuance and distribution mechanism
*   **Consensus Layer**
    *   PoW, PoS, DPoS, pBFT, IBFT, DiemBFT, PoET
*   **Network Layer**
    *   P2P protocol, communication mechanism

The diagram uses an icon resembling a data center rack for each layer. Source: FinTech notes, IMF, 2022.]

Dr Francesco Pierangeli
39698 Blockchain, Financial Applications and Cybersecurity
8

# Consensus layer

**Consensus mechanism** determines how nodes can come to an agreement on the state of the network **independently of interested party**, as there is no central authority to assume responsibility

Certain algorithms focus on **security and decentralization** (**good for record keeping**), while others encourage **greater speed** to support a larger number of transactions per second (**good for payments**)

Some work best as **public/permissionless networks** (PoW, PoS) while others perform better in **private/permissioned environments** (BFT, PoA)

Dr Francesco Pierangeli
39698 Blockchain, Financial Applications and Cybersecurity
9

# Incentive sets

**Two sets of incentives that participants in the blockchain confront:**

**Incentive Set #1**

➢ **Cryptocurrency:** Actors who actively participate, support and contribute to the system often **get compensated for their efforts with a token**

➢ **Privileges:** Users **get decision-making rights** (e.g. BTC miners decide which transactions go in the new block)

**Incentive Set #2**

➢ **Rewards:** Good actors get a **monetary reward or decision-making responsibility** for providing their contribution

➢ **Punishments:** Bad actors **pay a monetary fine or have their rights taken away** for behaving not in the interest of the system

Dr Francesco Pierangeli
39698 Blockchain, Financial Applications and Cybersecurity
10

# Consensus mechanism algorithms

**Different consensus mechanisms have been implemented by various crypto projects:**

1) **Proof-of-Work (PoW)** – Bitcoin, Litecoin, DOGE
2) **Proof-of-Stake (PoS)** – Ethereum, Polkadot, Solana
3) **Delegated Proof-of-Stake (DPoS)** – EOS, Tezos
4) **Practical Byzantine Fault Tolerance (pBFT) / Proof-of-Authority (PoA)** – Hyperledger Fabric
5) **Federated Byzantine Fault Tolerance (fBFT)** – Ripple, Stellar
6) **Direct Acyclic Graph (DAG)** – Hedera Hashgraph, IOTA

Dr Francesco Pierangeli
39698 Blockchain, Financial Applications and Cybersecurity
11

# 1) Proof-of-Work (PoW) – Bitcoin, Litecoin, Ethereum PoW

PoW involves miners **solving computationally expensive puzzle** (guessing one nonce by brute force) to **produce new blocks**. Anyone can become a miner and compete to generate blocks

**Difficulty** is based on the **hash rate capacity of the network**, to maintain the production of new blocks stable over time. Puzzles are hard to solve but easy for the network to verify

If different miners solve the puzzle at the same time, nodes will **converge on the longest chain**, **reward** include newly minted coins + transaction fees

PoW is a **secure validation methods** but to solve the puzzles nodes require "brute force" **consuming considerable energy**. Its lack of speed, scalability and settlement finality makes it not fit for some applications

Dr Francesco Pierangeli
39698 Blockchain, Financial Applications and Cybersecurity
12

# 2) Proof-of-Stake (PoS) – Ethereum PoS, Polkadot, Solana

Users **lock (stake) their holdings** in the system to become validators (forging new blocks), **no energy-intensive operations are required**

PoS algorithm **randomly selects a validator** for the new block based on the amount staked. Once a block is proposed, it is verified by a set of other validators before being finalized

The validator receives newly created crypto + transaction fees for its service. Users can stake and delegate their vote rights to a third party in exchange for passive income, typically **4-8% per year**

Dr Francesco Pierangeli
39698 Blockchain, Financial Applications and Cybersecurity
13

# 2) Proof-of-Stake (PoS) – Ethereum PoS, Polkadot, Solana

**Attacking a PoS systems requires ownership of at least 51% of the existing coins (costly)**, if the attack is successful the staked coins would be worth nothing

PoS provides **greater transaction throughput** however large token holders have a greater chance of being selected (and rewarded) which may lead to **more centralization and inequality where rich get richer**

PoS is **inefficient in the use of network-native resources** as tokens need to be locked up for staking purposes, limiting the circulating supply (liquid staking have been proposed as a solution)

Dr Francesco Pierangeli
39698 Blockchain, Financial Applications and Cybersecurity
14

# 3) Delegated Proof-of-Stake (DPoS) - EOS, Tezos

DPoS is considered **more efficient and democratic than PoS** as those who lock (stake) funds **elect certain nodes** (called delegates or witnesses) to validate blocks and achieve consensus

Every delegated node gets a turn at block production, **if it misbehaves or does not work efficiently, it is expelled and replaced by another**. Delegates are motivated to be honest and efficient, or they are **voted out**

**Rewards collected by the delegates are shared with their respective electors**. The voting power is proportional to the number of coins each user holds

A **lower number of validators** (delegated nodes) **increases transactions per second (TPS)** compared to PoW and PoS. DPoS can be delivered in both permissionless and permissioned settings

Dr Francesco Pierangeli
39698 Blockchain, Financial Applications and Cybersecurity
15

# 4) Byzantine Fault Tolerance (BFT)

**BFT-based consensus tolerates dishonest or faulty validators, as long as they account for >1/3 of the total**. BFT is a key tool for dealing with hardware failures in computer science

Based on the **Byzantine Generals Problem (BGP)**, a game theory problem developed in 1982, describing the difficulty in reaching consensus without relying on a trusted central party in a decentralized setting

**Question:** In a network where none can verify the identity/intentions of others, how can they collectively agree on something?

**Example:** Assume generals are attacking a city from separate camps. To be successful, they must act together. Some generals are loyal, some are not. **It is not known in advance**

Generals communicate via **messengers**, some might send false messages (**traitors**). It is necessary to **design an algorithm to ensure that all loyal generals reach consensus and act in unison**

Dr Francesco Pierangeli
39698 Blockchain, Financial Applications and Cybersecurity
16

# 4) Byzantine Generals Problem (>1/3 of nodes dishonest)

**Solving the BGP problem and achieving BFT- based consensus is impossible if the number of traitors is over one-third of the total**

**Left:** Lieutenant L1 receives **conflicting messages**, A (advance) from the general, and R (retreat) from lieutenant L2, he **cannot decide what to do**

**Right:** General G is the **traitor** while lieutenants L1 and L2 are loyal. Lieutenants receive conflicting orders and **cannot decide how to proceed**

[Image Description: Two diagrams illustrating the Byzantine Generals Problem with four nodes: a General (G) and three Lieutenants (L1, L2, L3) for context, although the diagrams only show G, L1, and L2. The nodes are connected by dashed lines representing communication paths.

**Left Diagram:**
*   Labeled "Loyal" at the top and "Loyal" at the bottom right.
*   General G is at the top, a castle icon in the middle. L1, L2, L3 are arranged below.
*   Arrows indicate messages: G sends "A" to L1, G sends "R" to L2. L1 sends "A" to L2, L2 sends "R" to L1.
*   L1 receives conflicting messages (A from G, R from L2).
*   A text box below L1 says "Conflicting Message".
*   This scenario represents the inability to decide due to conflicting information when a lieutenant might be a traitor.

**Right Diagram:**
*   Labeled "Traitor" at the top and "Loyal" at the bottom right.
*   General G at the top is marked as "Traitor".
*   G sends "A" to L1 and "R" to L2.
*   L1 and L2 are loyal.
*   L1 and L2 receive conflicting orders (L1 from G, R from G for L2, and vice-versa from each other depending on the path).
*   Text boxes above L1 and L2 also show conflicting messages (A and R).
*   This scenario shows how a traitorous general can create conflicting orders for loyal lieutenants, making consensus difficult.

The diagrams visually represent the challenge of achieving consensus when more than one-third of the nodes (in this case, General G) are dishonest or faulty.]

Dr Francesco Pierangeli
39698 Blockchain, Financial Applications and Cybersecurity
17

# 4) Byzantine Generals Problem (<1/3 of nodes dishonest)

**Solving the BGP problem and achieving BFT- based consensus is possible if the number of traitors is less than one-third**

**Left:** General G, lieutenants L1 and L3 are loyal while **lieutenant L2 is traitor**. Lieutenants L1, L3 receive two A messages, and one R message. They **decide to advance, together with G**

**Right:** General G is a **traitor**, while lieutenants L1, L2, L3 are loyal. Lieutenants L1, L2, L3 receive two A messages, and one R message. They **decide to advance, together without G**

[Image Description: Two diagrams illustrating scenarios in the Byzantine Generals Problem where consensus is possible because the number of traitors is less than one-third. Each diagram shows a General (G) and three Lieutenants (L1, L2, L3), with communication paths indicated by arrows.

**Left Diagram:**
*   General G is "Loyal". Lieutenants L1 and L3 are "Loyal", but L2 is a "Traitor".
*   G sends command "A" (Advance) to all lieutenants.
*   L2, being a traitor, sends "R" (Retreat) to L1 and L3, but L1 and L3 send "A" to each other and to L2.
*   L1 and L3 receive two "A" messages (from G and each other) and one "R" message (from L2).
*   They decide to advance based on the majority rule (two "A"s against one "R").

**Right Diagram:**
*   General G is a "Traitor". Lieutenants L1, L2, L3 are all "Loyal".
*   G, as a traitor, sends conflicting messages: "A" to L1 and L2, and "R" to L3.
*   The loyal lieutenants (L1, L2, L3) communicate their received orders to each other.
*   Each loyal lieutenant ends up receiving two "A" messages and one "R" message (e.g., L1 gets "A" from G, "A" from L2, "R" from L3).
*   They all decide to advance based on the majority rule.

These diagrams demonstrate that if the proportion of traitors is below one-third, loyal nodes can reach a consensus despite the presence of dishonest actors.]

Dr Francesco Pierangeli
39698 Blockchain, Financial Applications and Cybersecurity
18

# 4) Practical Byzantine Fault Tolerance (pBFT)/ Proof-of-Authority (PoA)

In pBFT nodes **“stake” their identity and reputation**, as opposed to a token/financial stake (PoS/DPoS) or computational resources (PoW). Example: Corda, Hyperledger Fabric and ConsenSys Quorum

Nodes in pBFT **constantly communicate to keep network throughput high** (helpful in enterprise blockchain). Production of blocks is regular even if there are no actions or transactions

If some nodes (**less than 1/3**) are **fraudulent** this will not prevent the honest majority to achieve consensus as all nodes in the network communicate with ach other. **Malicious nodes can be removed or replaced**

Security increases with the number of (honest) nodes in the network. The main advantage of pBFT is that there are no forks as settlement is immediate (**speed + finality + little energy consumption**)

In **Permissioned systems**, the identity of participants is known, trust in some central entity or group of entities is required, **pBFT works best where network participants are at least partially trusted**

Dr Francesco Pierangeli
39698 Blockchain, Financial Applications and Cybersecurity
19

# 5) Federated Byzantine Fault Tolerance (fBFT) – Ripple, Stellar

**Decentralized version** of the original BFT-based **consensus** (no central entity at system level)

fBFT mixes **known and unknown participants**. Typically, **nodes choose other nodes they trust** for information

Nodes are divided into **overlapping quorums**. **Consensus** is reached by voting first inside quorums and then amongst them (figure shows five quorums)

**Only a subset of nodes is needed for agreement**. **Overlap between quorums is necessary to achieve global consensus**

[Image Description: A diagram titled "Federated Byzantine Fault Tolerance (fBFT) – Ripple, Stellar" depicting a network of several servers (represented by identical icons) grouped into overlapping dashed-line circles, each circle representing a "quorum".

*   There are multiple server icons distributed across the space.
*   Five distinct quorums are shown, labeled A, B, C, D, E.
*   Quorum A consists of servers A, B, D.
*   Quorum B consists of servers A, B.
*   Quorum C consists of servers B, C.
*   Quorum D consists of servers D, E.
*   Quorum E consists of servers B, E.

The overlapping nature of these quorums is evident, with some servers belonging to multiple quorums. For instance, server A is in quorums A and B. Server B is in quorums A, B, C, E. Server D is in quorums A and D. Server E is in quorums D and E. Server C is only in quorum C. The visual emphasizes the concept of nodes choosing who to trust and forming interconnected groups to reach consensus.]

Dr Francesco Pierangeli
39698 Blockchain, Financial Applications and Cybersecurity
20

# Comparison of Different Consensus Mechanisms

|                        | **PoW**         | **PoS/DPoS**    | **pBFT**        | **fBFT** |
| :--------------------- | :-------------- | :-------------- | :-------------- | :------- |
| **Blockchain Type**    | Permissionless  | Permissionless  | Permissioned    | Both     |
| **Settlement Finality**| Probabilistic   | Probabilistic   | Immediate       | Immediate|
| **Transaction Rate**   | Low             | High            | High            | High     |
| **Scalability**        | High<sup>27</sup> | High            | Low             | High     |
| **Contestability**     | High            | High            | Low             | Medium   |
| **Environmental Impact**| High            | Medium          | Low             | Low      |
| **Security**           | High            | High            | Medium          | Medium   |

Source: FinTech notes, IMF, 2022

Dr Francesco Pierangeli
39698 Blockchain, Financial Applications and Cybersecurity
21

# Comparison of 3 Consensus Mechanisms

|                          | **Bitcoin**                                      | **Ethereum**                                                      | **Solana**                                                    |
| :----------------------- | :----------------------------------------------- | :---------------------------------------------------------------- | :------------------------------------------------------------ |
| **Consensus Mechanism**  | Proof-of-Work                                    | Proof-of-Stake                                                    | Proof-of-Stake (transactions sequenced using Proof-of-History) |
| **Settlement Finality**  | Probabilistic (Nakamoto Consensus)             | Probabilistic (Nakamoto + BFT)                                    | Probabilistic (BFT)                                         |
| **Layer 1 Transactions Per Second (TPS)** | Circa 5 TPS (YTD)                                | Circa 15 TPS (YTD)                                                | Circa 4000 TPS (YTD) (including validator votes)             |
| **Layer 1 Average Transaction Fee (USD)** | $1 - $2.5 (YTD)                                  | $0.3 - $6 (YTD)                                                   | $0.00025 (estimated)                                         |
| **Operational Resilience (estimated)** | ~ 99.99%+ lifetime uptime                        | ~ 99.8%+ lifetime uptime (minor protocol-level incidents)       | ~ 99.6%+ lifetime uptime (frequent short historical outages) |
| **Strengths and Opportunities** | • Security<br>• Consistency<br>• Longevity<br>• Largest circulating crypto token by market cap (Bitcoin) | • Security<br>• Longevity and ecosystem maturity<br>• Decentralized developer activity<br>• Most stablecoins deployed<br>• Token standard dominance | • Fast growing network with potential consumer facing applications<br>• Popular network for defi protocols<br>• Quick transaction throughput<br>• Lower fees |
| **Market Integrity Risks** | • Mining pool concentration<br>• Selfish mining  | • Maximal extractable value<br>• Liquid staking and rehypothecation (including leverage)<br>• Large validator influence | • Relatively centralized validator list<br>• Limited slashing penalties |
| **Other Considerations** | • Energy and computational costs<br>• Settlement finality | • Potential locked liquidity and fragmentation across protocols and L2s<br>• Settlement finality | • Some operational downtime<br>• Less well established |

Source: FinTech notes, IMF, 2025

Dr Francesco Pierangeli
39698 Blockchain, Financial Applications and Cybersecurity
22

# 6) Direct Acyclic Graph (DAG) - Hashgraph, IOTA

**DAG algorithms reject blockchain topology in favor of tangle. It has no validators and uses no blocks**

To add a new transaction to the tangle, a participant needs to validate two previous transactions

Transactions receive direct and indirect approval from peers. **TX A is directly approved by TX C, and indirectly by TX E** (via E— >C->A or E—>D->A)

The **cumulative number of approvals determines whether a transaction is confirmed**

**Only TXs with a set number of cumulative transactions survive, the rest are disregarded making a double-spend attempt unlikely**

[Image Description: A diagram illustrating a Direct Acyclic Graph (DAG) for transaction validation, referred to as a "tangle," which is an alternative to blockchain topology. Various transactions (TX A, TX B, TX C, etc.) are represented as nodes, connected by directed arrows indicating approval.

*   **TX J has only being approved by itself** (highlighted box). It is a "Tip," meaning it is a new transaction awaiting more approvals.
*   **TX G has only 3 approvals** (highlighted box). It is connected to other transactions.
*   Each transaction node shows its identifier (e.g., A, D, C) and a fraction representing "current approvals / total required approvals" or "approvals / self-approvals". For example, TX A is labeled "A 11/1", TX C "C 4/1", TX D "D 9/1", TX B "B 10/1", TX F "F 5/1", TX G "G 3/1", TX H "H 2/1", TX K "K 1/1", TX L "L 1/1", TX J "J 1/1".
*   Arrows illustrate the approval process. For instance, TX C approves TX A, TX D approves TX A. TX E approves TX C and TX D.
*   There are three colored boxes at the bottom:
    *   **Confirmed:** Underneath TX A, B, D, C, F, E.
    *   **Unconfirmed:** Underneath TX G, H.
    *   **Tip:** Underneath TX J, K, L.

The diagram visually explains how transactions are linked and confirmed through cumulative approvals in a DAG structure, rather than blocks.]

Dr Francesco Pierangeli
39698 Blockchain, Financial Applications and Cybersecurity
23

# The Blockchain Trilemma

[Image Description: A diagram illustrating "The Blockchain Trilemma," which posits that a blockchain system can only achieve two out of three desirable properties: Decentralization, Security, and Scalability.

*   The diagram is a triangle with "Security" at the top vertex, "Decentralisation" at the bottom-left vertex, and "Scalability" at the bottom-right vertex.
*   Inside the triangle, there's a smaller, rotating circular arrow graphic labeled "THE BLOCKCHAIN TRILEMMA", with segments pointing towards "Decentralization," "Security," and "Scalability," indicating the inherent trade-offs.
*   Around the vertices of the large triangle, logos of various blockchain projects are placed, seemingly to indicate which properties they emphasize or aim for:
    *   **Near Security vertex:** Ripple, Hyperledger.
    *   **Near Scalability vertex:** EOS, Stellar, IOTA.
    *   **Near Decentralisation vertex:** Bitcoin, Ethereum, Nano, Vechain.

The arrangement suggests that different projects prioritize different aspects of the trilemma. Source: Fidelity.]

Dr Francesco Pierangeli
39698 Blockchain, Financial Applications and Cybersecurity
24

# 2. Digital assets

Dr Francesco Pierangeli
39698 Blockchain, Financial Applications and Cybersecurity
25

# Digital Assets

**Blockchain allows the creation of digital assets.** They can represent a currency, a digital representation of a real asset such as fiat currency, commodity, title deed or contract between parties

The ability to represent assets and execute transactions on a digital permissionless system is **creating new markets, reducing counterparty risk and transaction costs**

**Digital assets can be exchanged 24/7 (P2P) without the need for intermediaries**, disrupting traditional trading, settlement and custody models

**Examples of digital assets:** cryptocurrencies, asset-backed tokens (i.e. stablecoins) and non-fungible tokens (NFTs)

Dr Francesco Pierangeli
39698 Blockchain, Financial Applications and Cybersecurity
26

# A global race: Tokenization of real-world assets

*   Q3 2023 survey by Calastone with **141 large asset managers and service providers**
*   Around **30% of asset managers are currently using DLT** (Distributed Ledger Tech)
*   **Over 90% of asset managers expect to launch tokenised products within 3 years**
*   **Key motivations:** cost savings, enhanced liquidity, personalised investment offering, access to new asset classes and wider audience

**Tokenisation Offering Expected**

[Image Description: A bar chart titled "Tokenisation Offering Expected" showing the percentage of asset managers planning to launch tokenized products, broken down by region (APAC, UK & Europe, US) and timeframe.

**Legend:**
*   No Plans (dark blue)
*   Within Next 12 Months (turquoise)
*   Within Next 3 Years (light green)
*   Within Next 5 Years (medium blue)

**Data:**
*   **APAC:**
    *   No Plans: 0%
    *   Within Next 12 Months: 6%
    *   Within Next 3 Years: 35%
    *   Within Next 5 Years: 61% (Overall 61% expect to launch within 5 years)
*   **UK & Europe:**
    *   No Plans: 3%
    *   Within Next 12 Months: 44%
    *   Within Next 3 Years: 47%
    *   Within Next 5 Years: 0% (Implied within 3 years is 47%, total within 5 years is higher. The bar chart appears to be stacked, but the percentages shown on top of the bars seem to be cumulative or maximums for a category, not necessarily individual segments. The 47% and 44% likely refer to segments *within* the total bar.)
    *   *Correction based on visual:* The segments *within* the bar sum up to the total. For UK & Europe, the yellow segment (Within Next 3 Years) is 47%, the green (Within Next 12 Months) is 44%, and the total for 'Within Next 5 Years' is 0% as a separate category, meaning all expectations fall within 3 years.
*   **US:**
    *   No Plans: 0%
    *   Within Next 12 Months: 11%
    *   Within Next 3 Years: 22%
    *   Within Next 5 Years: 67% (Overall 67% expect to launch within 5 years)

The source is Calastone, 2023.]

Dr Francesco Pierangeli
39698 Blockchain, Financial Applications and Cybersecurity
27

# Estimated Growth in Tokenization per asset class

**Per asset class in USD trillion**

[Image Description: A stacked bar chart showing the estimated growth in tokenization per asset class in USD trillion from 2025 to 2033, with an upward trend indicated by an arrow and "+53%" growth.

**X-axis:** Years from 2025 to 2033.
**Y-axis:** Value in USD trillion.

**Data points (total tokenized value for each year):**
*   2025: 0.6
*   2026: 1.0
*   2027: 1.6
*   2028: 2.7
*   2029: 4.6
*   2030: 9.4
*   2031: 13.4
*   2032: 16.5
*   2033: 18.9

**Legend (asset classes, from bottom to top of each stack):**
*   Alternative investments (PE, Hedge Funds) (dark blue)
*   Derivatives (navy blue)
*   Treasury & liquidity (light blue)
*   Lending & credit (medium blue)
*   Stablecoins (purple)
*   Deposits (dark purple)
*   Other alternative investments and RWA (light purple)
*   Real Estate (pink)
*   Equities (light grey)
*   Fixed Income (medium grey)
*   Funds (dark grey)

**Scenarios:**
*   Optimistic scenario: 23.4
*   Conservative scenario: 12.5

The chart projects significant growth in tokenization across various asset classes over the decade. Source: BCG, Ripple 2025.]

Dr Francesco Pierangeli
39698 Blockchain, Financial Applications and Cybersecurity
28

# Tokenization waves by asset cap potential and adoption drivers

| Wave | **2030 tokenized asset market capitalization base case, $ trillion** | **Examples of use cases driving adoption** |
| :-- | :----------------------------------------------------------------- | :----------------------------------------- |
|     | Cash and deposits¹                                                 | 24/7 business-to-business payments         |
|     | Mutual funds and ETFs²                                             | Money market fund distribution             |
| 1   | Loans and securitization³                                          | Streamlined warehouse lending              |
|     | Bonds and exchange-traded notes⁴                                   | Intraday repo/collateral mobility          |
|     | Alternative funds⁵                                                 | Distribution and investor onboarding       |
|     | Alternative assets⁶                                                | Liquid secondary market                    |
| 2   | Unlisted equities⁷                                                 | Liquid private markets for secondary sales |
|     | Precious metals⁸                                                   | Collateral in decentralized finance        |
|     | Publicly listed equities⁹                                          | Clearing and settlement efficiencies       |
| 3   | Intangible assets¹⁰                                                | Real-time distribution of royalties        |
|     | Derivatives¹¹                                                      | Clearing and settlement efficiencies       |
|     | **Total value tokenized in 2030**                                  |                                            |

[Image Description: A table showing the projected tokenized asset market capitalization by 2030 for various asset classes, categorized into three "waves," along with examples of driving adoption use cases. The market cap values are presented with a horizontal bar chart where longer bars indicate higher value, and the "Excluded from total" section on the left signifies that the bar represents the value itself.

**Market Capitalization values:**
*   Cash and deposits¹: ~1.1 trillion
*   Mutual funds and ETFs²: ~0.4 trillion
*   Loans and securitization³: ~0.3 trillion
*   Bonds and exchange-traded notes⁴: ~0.3 trillion
*   Alternative funds⁵: ~0.2 trillion
*   Alternative assets⁶: ~0.1 trillion
*   Unlisted equities⁷: ~0.1 trillion
*   Precious metals⁸: ~0.1 trillion (highlighted in yellow)
*   Publicly listed equities⁹: <0.1 trillion
*   Intangible assets¹⁰: <0.1 trillion
*   Derivatives¹¹: <0.1 trillion
*   Total value tokenized in 2030: ~1.9 trillion

**Examples of use cases driving adoption:**
*   Cash and deposits: 24/7 business-to-business payments
*   Mutual funds and ETFs: Money market fund distribution
*   Loans and securitization: Streamlined warehouse lending
*   Bonds and exchange-traded notes: Intraday repo/collateral mobility
*   Alternative funds: Distribution and investor onboarding
*   Alternative assets: Liquid secondary market
*   Unlisted equities: Liquid private markets for secondary sales
*   Precious metals: Collateral in decentralized finance
*   Publicly listed equities: Clearing and settlement efficiencies
*   Intangible assets: Real-time distribution of royalties
*   Derivatives: Clearing and settlement efficiencies

Source: McKinsey 2024.]

Dr Francesco Pierangeli
39698 Blockchain, Financial Applications and Cybersecurity
29

# Tokenization & traditional banks

"In addition to the **demand for native digital assets**, we are seeing an **appetite for tokenization solutions that can maintain a link to specific real-world use cases, such as gold**"
– John O'Neill, HSBC head of digital assets, 2023

*   **Nov 2023: HSBC launched tokenized ownership of physical gold held in its London vault**, using DLT to trade the asset
*   **Tokens can be traded between HSBC and institutional investors** through the Evolve platform (1 token = 0.001 troy ounce)
*   **Gold tokens are authenticated and verifiable in real-time**, a more **efficient and cost-effective** way for tracking ownership
*   **Mar 2024: HSBC Gold Token was introduced to retail customers** in Hong Kong via HSBC online banking and mobile app
*   **Sept 2024: HSBC pilots the first application of quantum-secure technology** for buying and selling tokenised physical gold

[Image Description: On the right side of the slide, there is an image of a Bloomberg article headline and a HSBC branded credit card.

*   **Bloomberg Headline:** "HSBC Takes Stab at Using Blockchain to Modernize London's Antiquated Gold Market"
*   **HSBC Credit Card:** The image shows a gold-colored HSBC VISA credit card with typical card numbers (4966 0400 8888 8888), a "VALID THRU 12/27" date, and a generic name "VICIPLEE". The HSBC lion logo is visible on the card.

This visual reinforces the text discussing HSBC's foray into tokenizing gold and modernizing the gold market using blockchain.]

Source: Bloomberg

Dr Francesco Pierangeli
39698 Blockchain, Financial Applications and Cybersecurity
30

# Tokenizing off-chain assets (OCAs) in 5 steps

| **Steps for Tokenizing OCAs**      | **Description**                                                                                                                                                                                                                                                                                                                                                                                                                                                               |
| :--------------------------------- | :---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **1. Identification**              | Choose the OCA you want to bring on-chain. This can be anything from real estate, art, and precious metals to intellectual property, stocks, or commodities.                                                                                                                                                                                                                                                                                                                      |
| **2. Verification**                | Establish the ownership and value of the asset through legal documents or appraisals. A trusted third party, such as a lawyer or an auditor, can verify the asset's authenticity, ownership, and valuation.                                                                                                                                                                                                                                                                     |
| **3. Tokenization**                | Create a digital token or a set of tokens to represent the asset on the blockchain. Each token typically represents a fractional ownership or a specific claim on the asset. The token's properties and functionalities can be defined using smart contracts, which encode the rules and restrictions associated with the asset.                                                                                                                                                  |
| **4. Issuance**                    | The verified asset information and the created token(s) are recorded on the blockchain. The token issuance can be done through a variety of mechanisms, such as an initial coin offering (ICO), a security token offering (STO), or a direct listing.                                                                                                                                                                                                                                |
| **5. Custody and Management**      | Ensure the safekeeping of the physical asset and the management of its on-chain representation. This may involve a combination of traditional asset custodians, and blockchain-based custody solutions.                                                                                                                                                                                                                                                                             |

[Image Description: A flow diagram titled "Tokenizing off-chain assets (OCAs) in 5 steps". On the left, a vertical list enumerates the five steps: 1. Identification, 2. Verification, 3. Tokenization, 4. Issuance, 5. Custody and Management. Each step has an accompanying icon and a downward arrow leading to the next step.

*   **1. Identification:** Icon resembles a barcode or list.
*   **2. Verification:** Icon shows three checkmarks within a document.
*   **3. Tokenization:** Icon is labeled "NFT" with an abstract block shape.
*   **4. Issuance:** Icon shows a clock with a dollar sign, and a speech bubble.
*   **5. Custody and Management:** Icon depicts a hand holding a key inside a shield.

On the right side of the table, a detailed description for each step is provided. The source is The Block Research.]

Dr Francesco Pierangeli
39698 Blockchain, Financial Applications and Cybersecurity
31

# Bridging trad finance and crypto: $30bn already on-chain

**Total Real-World Asset (RWA) value**

[Image Description: A line graph titled "Total Real-World Asset (RWA) value" showing the growth of tokenized real-world assets from 2018 to 2024, reaching approximately $30 billion. The graph is stacked to show the composition of these assets over time.

**X-axis:** Years from 2018 to 2024.
**Y-axis:** Value from $0 to $40B.

**Legend (from bottom to top of stacked area):**
*   Private credit (dark blue)
*   U.S. Treasury debt (light blue)
*   Commodities (yellow)
*   Institutional alternative funds (orange)
*   Stocks (green)
*   Non-US government debt (red)
*   Actively managed strategies (purple)
*   Corporate bonds (grey)

The graph shows a significant upward trend, particularly from 2022 onwards, indicating rapid growth in RWA tokenization.

**Top RWA blockchains**
A table showing a list of top RWA blockchains, their RWA count, and total value.

| Network       | RWA Count | Total Value      |
| :------------ | :-------- | :--------------- |
| Ethereum      | 431       | $9,655.0M        |
| ZKsync Era    | 41        | $2,454.3M        |
| Polygon       | 272       | $1,139.2M        |
| Arbitrum      | 110       | $919.3M          |
| Avalanche     | 40        | $742.9M          |
| Aptos         | 14        | $720.1M          |
| Solana        | 83        | $673.2M          |
| BNB Chain     | 3         | $519.7M          |
| Stellar       | 20        | $504.5M          |
| XRP Ledger    | 11        | $360.8M          |

**Top RWA issuers**
A table showing a list of top RWA issuers and their total value.

| Network               | Total Value      |
| :-------------------- | :--------------- |
| BlackRock             | $2,640.3M        |
| Anemoy                | $1,135.2M        |
| Paxos                 | $1,134.0M        |
| Tether Holdings       | $944.0M          |
| Exodus                | $787.1M          |
| Ondo I                | $728.7M          |
| Franklin Templeton    | $717.5M          |
| Superstate            | $705.3M          |
| Ondo USDY             | $689.5M          |
| ChinaAMC              | $663.8M          |

Source: a16z]

Dr Francesco Pierangeli
39698 Blockchain, Financial Applications and Cybersecurity
32

# Efficiency Potential Enabled by Tokenization

[Image Description: A graphic illustrating the "Efficiency Potential Enabled by Tokenization" across five different financial areas. Each area is represented by a box with an icon, a "Savings of" amount, and a description.

**1. Investment-grade Bonds**
*   **Icon:** Globe with a circular arrow.
*   **Savings of:** USD 40M-60M
*   **Description:** Annually, for USD 100B in issuance, by reducing intermediaries and automating issuance, settlement, and compliance through smart contracts.

**2. Real Estate**
*   **Icon:** House with a circular arrow.
*   **Savings of:** USD 100M-150M
*   **Description:** Over 5 years, for a real estate fund with USD 5B in AUM, by reducing admin costs through automation. Additional USD 500M - 1B in new capital possible via fractional ownership and broader investor access.

**3. Collateral & Liquidity Management**
*   **Icon:** Two intertwined chains/links.
*   **Savings of:** USD 150M-300M
*   **Description:** Annually, for a global bank with USD 100B in daily repo volume, by reducing idle collateral and accelerating settlement cycles.

**4. Trade Finance & Working Capital**
*   **Icon:** Document with a circular arrow.
*   **Savings of:** USD 2B-4B
*   **Description:** Annually, for a firm processing USD 50B in trade volume, by accelerating invoice settlement and programmable payments. Additional reduction of financing costs by USD 20M - 50M achievable through tokenized receivables.

**5. Treasury & Cash Management**
*   **Icon:** Bag of money with a dollar sign.
*   **Savings of:** USD 55M-140M
*   **Description:** Annually, for a multinational company managing USD 1B in idle cash and 10B in payments, by boosting yield, reducing FX and processing costs, and improving liquidity efficiency through tokenized money.

Source: BCG, Ripple 2025.]

Dr Francesco Pierangeli
39698 Blockchain, Financial Applications and Cybersecurity
33

# Potential Limits to the take-up of Tokenization

[Image Description: A circular diagram showing eight potential limits or barriers to the adoption of tokenization, arranged in a cycle. Each barrier is numbered and includes a brief description.

*   **01: Lack of liquidity and absence of an ecosystem**
*   **04: Atomic and programmable settlement: is T+0 desirable by every market participant?**
*   **05: Lack of maturity or limited availability of digital-asset-related services by custodians and the onboarding of assets**
*   **08: Legal issues (e.g. ownership, settlement finality)**
*   **07: Lack of identification solutions and absence of industry standardisation**
*   **06: Choice of DLT network architecture, complexity of interoperability challenges**
*   **03: The need for payment rails integrated in DLTs; wholesale CBDCs**
*   **02: Measurable, materialised benefits: investment costs and lack of scale**

The diagram visually represents these challenges in a cyclical flow, suggesting they are interconnected. Source: OECD.]

Dr Francesco Pierangeli
39698 Blockchain, Financial Applications and Cybersecurity
34

# Cryptocurrency as an alternative asset class

Some cryptocurrencies **largely outperformed traditional asset class** in terms of average daily return. However, this often comes with a **high degree of volatility/risk**

**Investors sentiment strongly affects the crypto markets**. Nevertheless, a **portfolio strategy based on crypto investor sentiment may generates significant excess returns**

**Valuation is highly controversial** and often estimation is in the eye of the beholder. **Fundamental value for such assets remains elusive and difficult to calculate**

**Returns typically possess strongly non-Gaussian features and have heavy tails**, probability of significant deviations from the mean is greater than in a normal distribution

Dr Francesco Pierangeli
39698 Blockchain, Financial Applications and Cybersecurity
35

# Cryptocurrency as an alternative asset class

[Image Description: A hierarchical diagram titled "Cryptocurrency as an alternative asset class" showing different types of cryptoassets and their relation to virtual and physical assets, structured by UTXO-based and Account-based models.

**Top Level:**
*   **UTXO-based Model** and **Account-based Model** are two main categories.
*   Under both, the overarching category is **Cryptoassets**.

**Cryptoassets are split into:**
*   **Native Token** (associated with UTXO-based Model)
    *   XMR, BTC, ZEC, IOTA, DASH, LTC
*   **Non-native Token** (associated with Account-based Model)
    *   **Fungible** (under which Ethereum (ETH), UST/LUNA, EOS are listed)
        *   **Stablecoins**
            *   Crypto backed: DAI
            *   Fiat backed: USDT
            *   Commodity backed: PAXG
        *   **Utility** (SNX)
        *   **Governance** (COMP, MKR)
        *   **Equity** (WETH, WBTC, ETH/USDC LP, cDAI)
    *   **Non-fungible** (under which Cryptokitties, CFG are listed)

**Lower Level (linking cryptoassets to broader asset types):**
*   **Virtual Assets**
    *   Financial instruments (connected to fungible tokens)
    *   Digital art, collectibles (connected to non-fungible tokens)
*   **Physical Assets**
    *   Cash reserves (connected to fiat-backed stablecoins)
    *   Commodities, goods (connected to commodity-backed stablecoins)
    *   Physical art (connected to digital art, collectibles)

**Legend at the bottom:**
*   Orange dot: Cryptoassets
*   Green dot: Tokenized assets (also cryptoassets)
*   Dashed line: Relation with off-chain asset

The diagram also includes "Privacy-focused" (XMR, ZEC, DASH) and "Transparent" (BTC, IOTA, LTC) labels for native tokens. Source: BIS.]

Dr Francesco Pierangeli
39698 Blockchain, Financial Applications and Cybersecurity
36

# Fortune 100 Web3 Investors by Number of Deals (2017-2023)

Fortune 100 companies have made **109 private venture capital investments** across 80 crypto blockchain startups since 2017, participating in rounds totalling more than **$8bn**

**57% of Fortune 500 executives plans to increase investment** in the space

[Image Description: A treemap-like chart displaying Fortune 100 Web3 investors by the number of deals between 2017 and 2023. Larger blocks represent companies with more deals.

*   **Citibank:** 19 deals
*   **Google:** 18 deals
*   **Goldman Sachs:** 15 deals
*   **Microsoft:** 15 deals
*   **IBM:** 11 deals
*   **J.P. Morgan:** 8 deals
*   **American Express:** 7 deals
*   **MassMutual:** 5 deals
*   **Comcast:** 5 deals
*   **Intel:** 5 deals
*   **Amazon:** 5 deals
*   **Morgan Stanley:** 3 deals
*   **Pfizer:** 2 deals
*   **Wells Fargo:** 2 deals
*   **Bank of America:** 2 deals
*   **Chevron:** 1 deal
*   **Verizon:** 1 deal
*   **GM:** 1 deal
*   **Liberty Mutual:** 1 deal
*   **Boeing:** 1 deal
*   **Lockheed Martin:** 1 deal

Note: includes deals from Q1'17 to Q2'23. Source: The Block Pro Research, 2023.]

Dr Francesco Pierangeli
39698 Blockchain, Financial Applications and Cybersecurity
37

# Thoughts on BTC from top money managers

[Image Description: A slide presenting quotes from various financial figures regarding Bitcoin, divided into "Bulls" (optimistic views) and "Bears" (pessimistic views). Each quote is accompanied by a small caricature image of the person quoted.

**Bulls (on the left, with bull icons):**
*   **Paul Tudor Jones, Founder and CIO at Tudor Investments (CNBC, June 2021):** "Bitcoin is math and math has been around for thousands of years. I like the idea of investing in something that's reliable, consistent, honest and 100% certain."
*   **Bill Miller, Chairman and CIO at Miller Value Partners (CNBC, May 2022):** "I haven't heard a good argument about why you wouldn't put 1% of your liquid net worth in Bitcoin... I can't see why you wouldn't have something in Bitcoin just as a hedge."
*   **Cathie Wood, CEO at Ark Invest (CNBC, July 2021):** "There could be nothing better than Bitcoin in terms of ESG... Bitcoin mining will probably become part of utility ecosystems, and will proliferate renewables faster than would otherwise be the case."

**Bears (on the right, with bear icons):**
*   **Warren Buffet, CEO at Berkshire Hathaway (CNBC, February 2020):** "If you buy something like Bitcoin or some cryptocurrency, you don't have anything that is producing anything... I don't own any Bitcoin. I don't own any cryptocurrency. I never will."
*   **Jamie Dimon, Chairman and CEO at JP Morgan Chase (Bloomberg, October 2021):** "I personally think that Bitcoin is worthless. Our clients are adults, they disagree... So, if they want to have access to buy yourself Bitcoin, we can't custody it, but we could give them legitimate, as clean as possible access."
*   **Peter Schiff, Chief Economist at Europac (Twitter, May 2020):** "[Bitcoin mining is] a complete waste of energy... that doesn't mean it should be banned. But the world would be much better off without squandering scarce resources on a pyramid scheme."

The slide uses a balanced approach to show the divergent opinions on Bitcoin from prominent financial personalities.]

Dr Francesco Pierangeli
39698 Blockchain, Financial Applications and Cybersecurity
38

# Large financial institutions are embracing crypto

| **CIRCLE**                                                                                                        | **robinhood**                                                                                                              | **BlackRock**                                                                                                               | **Fidelity INVESTMENTS**                                                                                                         |
| :---------------------------------------------------------------------------------------------------------------- | :------------------------------------------------------------------------------------------------------------------------- | :-------------------------------------------------------------------------------------------------------------------------- | :------------------------------------------------------------------------------------------------------------------------------- |
| Went public in June 2025, reaching a market cap of more than **$50 billion**                                      | Offered **tokenized U.S. stocks** in the EU; announced its own Arbitrum-based layer 2 blockchain                         | Launched BUIDL, its first **tokenized money-market fund**                                                                   | Rolled out its **tokenized money-market fund** on Ethereum; started testing its own USD-pegged stablecoin                  |
| **stripe**                                                                                                        | **VISA**                                                                                                                   | **PayPal**                                                                                                                  | **mastercard.**                                                                                                                  |
| Acquired stablecoin platform Bridge and wallet infrastructure company Privy; announced a new payments-focused blockchain called **Tempo** | Launched **Visa Tokenized Asset Platform** and **stablecoin-linked cards**                                                 | Launched "Pay with Crypto" to simplify **cross-border commerce** for merchants                                          | Partnered with Circle to enable **stablecoin settlement**; created Crypto Credential for **secure onchain transfers**      |
| **Revolut**                                                                                                       | **shopify**                                                                                                                | **J.P.Morgan**                                                                                                              | **Morgan Stanley**                                                                                                               |
| Launched Revolut X, a **standalone crypto mobile app** for retail traders across Europe                           | Launched **support for stablecoins** via Shopify Payments and Shop Pay                                                   | Announced a partnership with Coinbase, enabling **crypto purchases via credit cards**                                       | Announced the offering of **crypto trading on E\*TRADE**, meeting retail demand and pushing crypto further into mass market |

Source: a16z

Dr Francesco Pierangeli
39698 Blockchain, Financial Applications and Cybersecurity
39

# Barriers to Crypto, Blockchain and Web3 adoption

[Image Description: A horizontal bar chart titled "Barriers to Crypto, Blockchain and Web3 adoption". The chart lists common reasons preventing companies from adopting cryptocurrency, blockchain, or web3 technology, along with the percentage of Fortune 500 executives who cited each reason.

**Reasons and their percentages:**
*   LACK OF OBVIOUS RETURN ON INVESTMENT: 62%
*   CONCERNS ABOUT REGULATION EVENTUALLY AFFECTING USE CASES: 46%
*   OUR CONSUMER ISN'T INTERESTED IN THESE TYPES OF TECHNOLOGY YET: 41%
*   LACK OF FUNDING OR OTHER RESOURCES: 38%
*   LACK OF UNDERSTANDING OF WEB3 / BLOCKCHAIN USE CASES: 32%
*   LACK OF TRUSTED TALENT WITH THE RIGHT SKILLS: 30%
*   LACK OF UNDERSTANDING OF THE TECHNOLOGY: 27%
*   UNCERTAINTY ON HOW TO GET STARTED: 11%
*   OTHER: 8%

**Base:** Fortune 500 executives who are familiar with blockchain or crypto and do not currently have initiatives or projects.
**Question:** Which of the following are barriers that prevent your company from adopting cryptocurrency, blockchain, or web3 technology?

Source: The State of Crypto Corporate Adoption, Coinbase 2023.]

Dr Francesco Pierangeli
39698 Blockchain, Financial Applications and Cybersecurity
40

# Total crypto market cap (crypto asset index)

**Crypto Market cap:** Total value of all the tokens mined or issued

Calculated multiplying the number of tokens in circulation by their current market price

**Crypto market cap peaked in 2024 at $3.7tn** useful when compared with other markets:

Size of the **bond market**: ~$140tn
Global **equity market cap**: ~$120tn

**Cryptocurrency total market value 2017-2025 ($tn)**

[Image Description: A line graph showing the "Cryptocurrency total market value" in $tn from January 2014 to January 2025.

**X-axis:** Years from 2014 to 2025 (Jan 2014, Jan 2016, Jan 2018, Jan 2020, Jan 2022, Jan 2024).
**Y-axis:** Value in $T (0.0, 2.0T, 4.0T).

The graph shows periods of rapid growth and corrections.
*   The market cap was very low until late 2017, then surged.
*   A significant peak occurred in late 2021 / early 2022, reaching over $2.0T.
*   It then dropped through 2022.
*   Another significant surge is observed towards 2024, peaking at approximately $3.7tn, as mentioned in the text.

Small vertical bars at the bottom show trading volume. Source: CoinMarketCap.]

Dr Francesco Pierangeli
39698 Blockchain, Financial Applications and Cybersecurity
41

# Crypto market cap share (Mar 2026)

[Image Description: A pie chart titled "Crypto market cap share (Mar 2026)" showing the percentage distribution of market capitalization among various cryptocurrencies and "Others".

*   **Bitcoin (BTC):** 58.3% (largest segment, dark blue)
*   **Ethereum (ETH):** 10.3% (orange)
*   **Tether (USDT):** 7.9% (green)
*   **BNB:** 3.7% (dark red)
*   **XRP:** 3.6% (dark purple)
*   **USD Coin (USDC):** 3.3% (brown)
*   **Solana (SOL):** 2.1% (pink)
*   **Others:** 10.8% (grey)

The chart clearly illustrates Bitcoin's dominant position in the crypto market.]

Dr Francesco Pierangeli
39698 Blockchain, Financial Applications and Cybersecurity
42

# Global Equity Market Cap Share by Nation (Feb 2025)

**The US equity market represents ~50% of the global equity market (~$60Tn)**
**China and EU representing 12%, ~$15Tn each**

[Image Description: A pie chart titled "Global Equity Market Cap Share by Nation (Feb 2025)" illustrating the distribution of global equity market capitalization among different countries and regions.

*   **United States:** 47% (largest segment, dark blue)
*   **China:** 14% (orange)
*   **EU + UK:** 11% (dark green)
*   **Japan:** 7% (red)
*   **India:** 4% (dark purple)
*   **Canada + Others Developed:** 3% (brown)
*   **Rest of World:** 14% (light purple)

The chart highlights the significant share of the United States in the global equity market.]

Dr Francesco Pierangeli
39698 Blockchain, Financial Applications and Cybersecurity
43

# BTC market cap

**BTC's value has exceeded $2tn in 2024** before correcting in early 2025

**Total estimated value of the gold market is around $20tn, making BTC market cap ~10% of that of gold in 2025**

**Comparing market caps can determine under/overvaluation of an asset as well as estimating adoption and growth potential**

**BTC total market value 2017-2025 ($tn)**

[Image Description: A line graph titled "BTC total market value 2017-2025 ($tn)" showing the market capitalization of Bitcoin over time.

**X-axis:** Years from 2018 to 2024.
**Y-axis:** Value in $T (500.00B, 1.00T, 1.50T, 2.00T).

The graph displays Bitcoin's market cap history:
*   Starts low in 2018, then rises to a peak around $1.2T in 2021.
*   Undergoes a significant correction in 2022.
*   Shows a strong recovery and new peak exceeding $2.0T in 2024.
*   The text indicates a correction in early 2025.

Small vertical bars at the bottom represent trading volume. The source is Coinmarketcap.com.]

Dr Francesco Pierangeli
39698 Blockchain, Financial Applications and Cybersecurity
44

# BTC-to-Gold ratio

[Image Description: A line graph titled "How many bars of gold does one bitcoin buy?" showing the BTC-to-Gold ratio from 2017 to 2025. The graph plots the ratio of Bitcoin's price to the price of gold, with annotations highlighting significant points.

**X-axis:** Years from 2017 to 2025.
**Y-axis (left):** Ratio values (0 to 30), representing "bars of gold".
**Y-axis (right, implicit):** Value of the ratio.

**Key points and annotations:**
*   **0.9** in 2017: Represents the ratio at an early stage.
*   **2.6** in 2018: A lower point in the ratio.
*   **15.4** around late 2017/early 2018: An early peak.
*   **37.0** in late 2021: Represents a significant peak.
    *   **Text box:** "The ratio can reflect risk sentiment, suggesting the market favors riskier assets like bitcoin when it's rising."
*   **9.1** in late 2022: A low point after the 2021 peak.
    *   **Text box:** "Both gold and bitcoin are seen as hedges against inflation, but bitcoin is far more volatile."
*   **35.2** in late 2024: A recovery and another high point.

The graph includes an illustrative image of a person standing on a scale, with bars of gold on one side and a Bitcoin symbol on the other, to visualize the concept of the ratio. Source: Visualcapitalist.]

Dr Francesco Pierangeli
39698 Blockchain, Financial Applications and Cybersecurity
45

# Bitcoin dominance

**BTC dominance:** ratio between the market cap of BTC to the total market cap of the entire cryptocurrency market

Tool to spot differences in general market conditions between BTC and all other crypto (**AltCoins**) providing a better **perspective of how the crypto space is evolving**

BTC dominance can **help determine whether trading AltCoins is a stronger trend than trading BTC**

**Dominance dropped significantly** as new cryptocurrencies were created and ecosystems developed (e.g. ICO, Ethereum network, ERC-20 standard, "Alt seasons")

Dr Francesco Pierangeli
39698 Blockchain, Financial Applications and Cybersecurity
46

# BTC Dominance (2014-2026)

[Image Description: A stacked area chart titled "BTC Dominance (2014-2026)" showing the market capitalization dominance of Bitcoin relative to other major cryptocurrencies and "Others" over time.

**X-axis:** Time from 29 Apr 2013 to 20 Nov 2021, extending to 2026 (implicit).
**Y-axis:** Percentage from 0% to 100%.

**Legend (stacked from bottom to top of chart):**
*   Others (grey)
*   SOL (pink)
*   BNB (red)
*   USDT (orange)
*   ETH (green)
*   BTC (dark orange, forms the largest bottom segment)

**Key observations from the chart:**
*   In the early years (2013-2016), BTC had near 100% dominance.
*   A significant drop in BTC dominance is seen around 2017-2018, as ETH and "Others" gain share.
*   BTC dominance recovers somewhat but then drops again, especially after 2020-2021, as ETH, USDT, BNB, and SOL grow their market share.
*   The chart extends to show projected trends up to 2026, with BTC still holding the largest share but with increased competition from other major altcoins.

Source: CoinMarketCap.]

Dr Francesco Pierangeli
39698 Blockchain, Financial Applications and Cybersecurity
47

# Using BTC Dominance (2015-2022)

**Percentage of Total Market Cap**

[Image Description: A line graph titled "Using BTC Dominance (2015-2022)" showing Bitcoin's dominance as a percentage of the total crypto market cap over time, with annotations highlighting key events.

**X-axis:** Years from 2015 to 2022.
**Y-axis:** Percentage of Total Market Cap, ranging from 35.00 to 100.00.

**Graph highlights:**
*   **Few altcoins available:** In 2015-2016, Bitcoin dominance was very high, often above 90%, reflecting fewer alternative cryptocurrencies.
*   **ICO craze:** A sharp drop in Bitcoin dominance is observed in early 2017, coinciding with the rise of Initial Coin Offerings (ICOs) and altcoins. Dominance falls to around 35-40%.
*   **China restricts Bitcoin mining:** A temporary recovery in Bitcoin dominance is noted around 2018-2019, followed by another drop.
*   **Crypto bear market:** A period of lower dominance and volatility for Bitcoin is shown around 2022, indicating a broader market downturn affecting altcoins as well, but with Bitcoin holding its relative position.

The graph effectively visualizes how external events and market trends influenced Bitcoin's share of the overall cryptocurrency market.]

Dr Francesco Pierangeli
39698 Blockchain, Financial Applications and Cybersecurity
48

# Fair price of cryptocurrencies

**Cryptocurrencies are highly volatile, exhibiting the familiar hallmarks of bubble-like behavior**

**BTC has no intrinsic value thus it can have any price**. High wealth concentration in BTC makes it difficult to perform accurate analysis and pricing

Bitcoin "**whales**” (owners of large amounts of BTCs) keep their holdings out of circulation, regardless of the price, allowing smaller groups of **speculators to influence the market**

Views on the long-term price of BTC and cryptocurrency go from **$0 to tens of millions**. In the end is going to be whatever **the market will determine to be**

Despite being one of the world's best performing assets, **BTC has suffered massive price drops**. It experienced at least **4 bubbles** in its 16-year history, at times BTC lost about **80% of its value**

Dr Francesco Pierangeli
39698 Blockchain, Financial Applications and Cybersecurity
49

# BTC price cycles (2011-2023)

[Image Description: A logarithmic line chart titled "BTC price cycles (2011-2023)" illustrating Bitcoin's price history and its historical boom and bust cycles.

**X-axis:** Years from 2010 to 2024.
**Y-axis:** Price in USD on a logarithmic scale, ranging from $0.01 to $100,000.

The chart shows Bitcoin's price with overlaid green boxes indicating price increases and red boxes indicating subsequent drawdowns.
*   **First cycle (early 2010s):**
    *   **592x** price increase, followed by **-93%** drawdown.
*   **Second cycle (2013-2015):**
    *   **555x** price increase, followed by **-84%** drawdown.
*   **Third cycle (2016-2018):**
    *   **104x** price increase, followed by **-83%** drawdown.
*   **Fourth cycle (2019-2022):**
    *   **21x** price increase, followed by **-77%** drawdown.

**Summary table on the chart:**
*   **Cumulative Return:** 807,000x
*   **Total Length:** 169 months

The chart clearly visualizes Bitcoin's extreme volatility, massive growth, and deep corrections over its history. Source: Blackrock.]

Dr Francesco Pierangeli
39698 Blockchain, Financial Applications and Cybersecurity
50

# 3. Tokenomics & Valuation

Dr Francesco Pierangeli
39698 Blockchain, Financial Applications and Cybersecurity
51

# Tokenomics

The **token economy is powered by digital assets** created on the **blockchain**. Success rests on **curated incentive design**

The system should clearly identify the **token's role**, how to earn/obtain/exchange it and **how to redeem rewards**

The **function** of a token plays an important role in assessing value: **Tokenomics should create an ecosystem, not just a currency**

**Stabilization mechanism** are also important, designers need appropriate monetary policy

[Image Description: A circular diagram illustrating the core concept of Tokenomics, showing the relationship between Tokens, Behaviors, and Rewards.

*   **Tokens:** Represented by a cloud icon containing a dollar sign and a coin.
*   **Behaviors:** Represented by a cloud icon containing a lightbulb.
*   **Rewards:** Represented by a cloud icon containing a bar chart.

Arrows connect these three elements in a continuous cycle:
*   Tokens lead to Behaviors.
*   Behaviors lead to Rewards.
*   Rewards lead back to Tokens.

This visual emphasizes that tokens drive behaviors, which in turn generate rewards, completing the economic loop of a token system. Source: derived from Won et al. 2021.]

Dr Francesco Pierangeli
39698 Blockchain, Financial Applications and Cybersecurity
52

# The token economy vs internet-based economic systems

The Web2 **digital economy** is dominated by tech giants like Amazon, Google and Facebook

The main **operational logic** is driven by **user traffic** and precision of matching it with **big data**. It raises issues on **data privacy**

In the **sharing economy**, each individual can be the service provider. Transactions are facilitated by platforms (Uber, AirBnB) for a fee (10-30%)

The logic underlying the **token economy** is different. **No central authorities involved**, transactions costs are reduced, privacy is preserved

|                     | **Digital economy** | **Sharing economy** | **Token economy** |
| :------------------ | :------------------ | :------------------ | :---------------- |
| **Processed information** | Digitalised         | Digitalised         | Digitalised       |
| **Platform**        | Centralised         | Centralised         | Decentralised     |
| **Business model**  | B2P2C               | C2P2C               | P2P               |
| **Trusted authority** | Yes                 | Yes                 | No                |
| **Information transparency** | No                  | Some                | Yes               |
| **Verification cost** | Some                | Some                | Very low          |
| **Manual operation**| Some                | Some                | Streamlined       |

Source: derived from Won et al. 2021

Dr Francesco Pierangeli
39698 Blockchain, Financial Applications and Cybersecurity
53

# Functions & Features of digital tokens

| **Type**        | **Detail**                                                                       |
| :-------------- | :------------------------------------------------------------------------------- |
| **Transactional** | Transactional tokens provide a form of payment                                   |
| **Utility**     | Utility tokens facilitate transactions, and sometimes mean the ability to use the platform itself |
| **Operation**   | Token is a determinant of important decisions related to operations in the ecosystem |
| **Profit**      | Token holders get a portion of revenues or profits, like shares of a company in some sense |
| **Asset-backed**| Asset-backed tokens are linked to real-world or virtual assets such as gold, fiat currency or property |

[Image Description: A diagram illustrating four key features or goals for digital tokens, each represented by an icon with a "K" in a circle.

*   **Facilitating the ecosystem**
    *   **Goal:** To have usefulness and utility in the economy to well facilitate the economy.
    *   **Icon:** A lightbulb.
*   **High value**
    *   **Goal:** To have high value so that it is worthwhile to earn tokens and people will have the incentive to do good behaviours.
    *   **Icon:** A dollar sign.
*   **Listed on exchanges**
    *   **Goal:** To be listed on exchanges so that people can trade it and the value can be seen.
    *   **Icon:** A magnifying glass over a stock chart.
*   **Resist to inflation**
    *   **Goal:** To be relatively stable and have resistance to inflation so that it can serve as a good incentive and will not affect its function.
    *   **Icon:** A currency symbol with an upward arrow.
*   **Social and technical scalability**
    *   **Goal:** To be socially and technically scalable to ensure the value of token in the future.
    *   **Icon:** Two arrows expanding outwards.
*   **Potential to growth**
    *   **Goal:** To have potential to increase in usage in the future so that its value is expected to increase.
    *   **Icon:** An upward trend arrow on a graph.

Source: Won et al. 2021.]

Dr Francesco Pierangeli
39698 Blockchain, Financial Applications and Cybersecurity
54

# Key elements of tokens

[Image Description: A diagram illustrating three key elements of tokens, presented as numbered horizontal bars with descriptions.

*   **01 Purpose** (Orange bar): "The token is more than just investment vehicles or financing tools. Its purpose and utilities need to be thought through for the ecosystem to function well."
*   **02 Supply & Demand** (Brown bar): "The supply and demand will affect the token's value, so the relationship needs to be considered when designing the functions of the token and the supply."
*   **03 Distribution** (Grey bar): "Token distribution considerations like when and how many to distribute initially and subsequently affect the performance and effectiveness of the system significantly."

Source: Won et al. 2021.]

Dr Francesco Pierangeli
39698 Blockchain, Financial Applications and Cybersecurity
55

# Token valuation

**1) Store of Value (SOV) / Benchmarking**

Value determined by token **ability to act as SOV**, maintaining purchasing power over a prolonged period. Assume a certain token replaces a portion of **a market or company**, derive the estimated price accordingly

**Left:** Assume BTC is **digital gold** or has the potential to replace **gold** in the future
**Right:** Assume **ETH** should reach at least 50% of **Alphabet (Google)** market cap as the "world's computer"

$$ \text{Value of bitcoin} = \frac{\text{Total Global Gold Value}}{\text{Total number of Bitcoin}} $$
$$ \$ 900.000 \text{ per BTC} = \frac{\$18\text{tn}}{19.8 \text{ million BTC}} $$

$$ \text{Value of a token} = \frac{\text{Alphabet Market Capitalization x share}}{\text{Total number of ETH}} $$
$$ \$ 8.900 \text{ per ETH} = \frac{\$ 2.14 \text{ trillion x 0.5}}{120.6 \text{ Million ETH}} $$

Dr Francesco Pierangeli
39698 Blockchain, Financial Applications and Cybersecurity
56

# Token valuation

**2) Token velocity**

Derived from fundamental macro equation of exchange:
$$ MV = PQ $$

$$ \frac{Q}{n_b V} \Rightarrow p_b = \frac{1}{n_b * l_t * v_t} $$

**M** = tot market cap of the asset =
**n**<sub>b</sub> (number of coins circulating) x **p**<sub>b</sub> (price of a coin)
**V** = velocity, **P** = price = 1
**Q** = value transferred across the network
**l**<sub>t</sub> = likelihood of a coin being transacted
**v**<sub>t</sub> = velocity of coins being spent

If a component of the denominator increases, **price will decrease** (e.g. number of coins circulating n<sub>b</sub>)

Adding benefits and rewards tend to **reduce velocity** as users hold tokens and do not sell, price may increase if supply fixed

**3) Network value to transaction (NVT) ratio**

NVT studies the relationship between the price of a crypto and its "fundamentals" inspired by the P/E ratio

Cryptocurrencies typically do not have earnings, a proxy could be transaction volume

$$ NVT = \frac{\text{network value}}{\text{daily transaction volume}} $$

**A high NVT suggest that the cryptocurrency might be overvalued**

Dr Francesco Pierangeli
39698 Blockchain, Financial Applications and Cybersecurity
57

# Token valuation

**4) Metcalfe Ratio**

**Metcalfe’s Law:** Value of a network is proportional to the square of number of connected users of the system

The value of a digital currency network can be calculated dividing the market cap by the square number of active daily users

$$ \text{Metcalfe Ratio} = \frac{\text{Market Cap}}{(\text{DAA})^2} $$

**Market cap** = network value
**Daily Active Addresses (DAA)** = number of connected users of the network per day

**Growth of a network** = function of its daily users

**5) Stock to flow**

Assumes **scarcity drives value**, define stock-to-flow (S2F) ratio as the ratio of the current stock of a commodity and the flow of the new production:

$$ S2F (t) = \frac{N_{BTC} (t)}{N_{BTC} (t) - N_{BTC} (t – \Delta t)} $$

N<sub>BTC</sub> = number of BTC, t = year and Δt = 1.

BTC is produced at a set rate so future values of S2F (**t**) can be calculated with certainty

Block rewards are halved every 210k blocks (around 4 years), **S2F is an increasing function of t**

Dr Francesco Pierangeli
39698 Blockchain, Financial Applications and Cybersecurity
58

# BTC stock to flow

**The stock-to-flow model focuses only on supply-side analysis**
**A higher ratio suggests greater scarcity, which generally leads to a higher price**

[Image Description: A line chart displaying Bitcoin's price (USD) against time, overlaid with the Stock-to-Flow model prediction, Stock/Flow (365d average), Model Variance, and Halving Dates. On the right Y-axis, there's a scale for "Days until next halving," which is color-coded on the price line.

**X-axis:** Years from 2012 to 2028.
**Left Y-axis (BTC Price (USD)):** Logarithmic scale from $1 to $1m.
**Right Y-axis (Days until next halving):** Linear scale from 0 to 1400.

**Chart elements:**
*   **BTC Price:** A fluctuating line showing Bitcoin's historical price. The color of this line changes based on the "Days until next halving," ranging from dark blue (many days) to bright yellow/red (fewer days).
*   **Stock/Flow (365d average):** A smoother line, generally following the BTC price, representing the average stock-to-flow ratio.
*   **Model Variance:** A thin green line at the bottom, oscillating around zero, indicating deviation from the model.
*   **Halving Dates:** Vertical dashed lines indicating past and future Bitcoin halving events.

The chart visually demonstrates the stock-to-flow model's premise that Bitcoin's price tends to increase significantly after halving events, due to reduced supply and increased scarcity. The color gradient on the price line helps to visualize proximity to halving events. Source: BITCOIN MAGAZINE PRO.]

Dr Francesco Pierangeli
39698 Blockchain, Financial Applications and Cybersecurity
59

# A 5-Step Fair Value Framework

**Valuing digital tokens requires applying traditional fair value principles within markets that are volatile, fragmented, and structurally different from conventional financial systems**

1) **Identify the token:** Clearly define the token's technical features, rights, supply structure, and economic purpose to understand its risk profile and valuation drivers
2) **Determine the principal market:** Identify the exchange with the greatest volume and activity and justify the price source used for measurement
3) **Identify the exit price:** Select and consistently apply an appropriate time-based pricing convention that reflects an orderly market transaction at the valuation date
4) **Assess applicable discounts:** Determine whether transfer restrictions or lock-ups justify a discount for lack of marketability, noting that blockage discounts are not permitted
5) **Quantify marketability discount:** Estimate any discount using an appropriate option-based framework, with particular attention to volatility and token lifecycle stage

Ultimately, rigorous digital asset valuation depends less on new theory and more on **disciplined judgement, transparent assumptions, and scrutiny of market quality**

[Image Description: The logo of "CFA Institute Research & Policy Center" is displayed in the bottom left corner, consisting of a stylized "C" and "F" forming a circular emblem, next to the text.]

Source: CFA 2025

Dr Francesco Pierangeli
39698 Blockchain, Financial Applications and Cybersecurity
60

# TAM, SAM, SOM model

[Image Description: A Venn diagram illustrating the Total Addressable Market (TAM), Serviceable Addressable Market (SAM), and Serviceable Obtainable Market (SOM) concepts, along with their definitions.

*   **Largest circle (outermost): TAM (Total Addressable Market)**
    *   **Definition:** "Total Addressable Market (TAM) represents the total possible demand for a product."
*   **Middle circle (within TAM): SAM (Serviceable Addressable Market)**
    *   **Definition:** "Serviceable Addressable Market (SAM) represents the portion of the TAM that a product or service could attain. This typically represents a market filtered by geography or demographics."
*   **Smallest circle (innermost): SOM (Serviceable Obtainable Market)**
    *   **Definition:** "Serviceable Obtainable Market (SOM) represents the portion of the SAM that a product or service could directly acquire over a shorter period of time due to the practical limitations of the business."

The diagram clearly shows the concentric relationship between these market sizing concepts. Source: Won et al. 2021.]

Dr Francesco Pierangeli
39698 Blockchain, Financial Applications and Cybersecurity
61

# Conceptual frameworks for token valuation

**A number of conceptual frameworks can be employed when evaluating token economies**
**Quantitative methods can be developed along these**

| **4Es**             | **3Cs**             | **LASIC**               | **6Ds**                 | **7Ws**                     |
| :------------------ | :------------------ | :---------------------- | :---------------------- | :-------------------------- |
| - Economies of Scale | - Community         | - Low Margin            | - Digitalisation        | - Open                      |
| - Economies of Scope | - Compassion        | - Asset Light           | - Disintermediation     | - Altruistic                |
| - Economies of Integration | - Creativity        | - Scalable              | - Democratization       | - Global                    |
| - Economies of Convergence |                     | - Innovative            | - Decentralisation      | - Crowdsourcing Wisdom      |
|                     |                     | - Compliance Easy       | - Diminishing Oneself   | - Crowdsourcing Contribution|
|                     |                     |                         | - Data Privacy Protection | - Encompassing Interest of All|
|                     |                     |                         |                         | - Beneficial to All         |

Source: Won et al. 2021

Dr Francesco Pierangeli
39698 Blockchain, Financial Applications and Cybersecurity
62

# 4. Individual Assignment

Dr Francesco Pierangeli
39698 Blockchain, Financial Applications and Cybersecurity
63

# Individual report (70%)

**3,000-word Crypto Report**

**Topic:** Students will examine a crypto project of their choice present in the top 100 crypto coins by market capitalization on CoinMarketCap as of 01 Feb 2026 11am. To conduct the analysis, students will employ the models and frameworks seen in class. An example of the report structure and format will be provided by the lecturer

**Format:** 3,000-word document, no more than 10 pages. There is no penalty for using fewer words/pages. Any footnotes, appendices are included in the word count and page limit. Title page, table of contents, any bibliography are excluded from the word count and page limit

**Deadline:** The crypto report needs to be submitted **no later than 12.00 noon on 11 May 2026**. More details on the submission process will be provided closer to date

**Evaluation:** The assignment will be evaluated based on clarity and accuracy of the analysis. The assignment needs to provide a comprehensive overview of the project using the tools acquired during the module thus engaging with the material covered in class is crucial

Dr Francesco Pierangeli
39698 Blockchain, Financial Applications and Cybersecurity
64

# Individual assignment: guidance

Students conduct a fundamental analysis of a crypto project listed in the top 100 by market cap. The aim is to apply scientific reasoning to assess the project's viability and potential, **employing the concepts, tools and frameworks covered in class**

The first page must contain a **crypto ID card** containing the following information:

**Objective:**
**Founders:**
**Launch date:**
**Role of the token:**
**Ticker Symbol:**
**Market cap/Rank:**
**Price 1 year high/low:**
**Number of wallets:**
**Validating Nodes:**
**Traded on:**
**Transaction purpose:**
**Blockchain type:**

**Cryptography:**
**Address type:**
**Hash function:**
**Consensus algorithm:**
**Consensus keepers:**
**Block size:**
**Block mining time:**
**Throughput:**
**Monetary policy:**
**Supply mechanism:**
**Reward for consensus keepers:**
**Supply cap:**

Dr Francesco Pierangeli
39698 Blockchain, Financial Applications and Cybersecurity
65

# Example: Bitcoin network crypto ID card (2022)

**Objective:** Decentralized payment system
**Founders:** Satoshi Nakamoto
**Launch date:** January 2009
**Role of the token:** Alternative currency
**Ticker Symbol:** BTC
**Market cap/Rank:** $ 850 billion / #1
**Price 1 year high/low:** $ 28.800 / $ 68.700
**Number of wallets:** 200+ million
**Validating Nodes:** 10.000+ globally
**Traded on:** Centralized/Decentralized exchanges
**Transaction purpose:** Moving BTC
**Blockchain type:** Public/Permissionless

**Cryptography:** Public key, Elliptic curve (secp256k1)
**Address type:** Secret-key controlled
**Hash function:** SHA 256
**Consensus algorithm:** Proof-of-Work
**Consensus keepers:** Miners
**Block size:** up to 4MB / ~ 2000 transactions per block
**Block mining time:** 10 minutes
**Throughput:** 3-5 transactions per seconds
**Monetary policy:** Decreasing over time
**Supply mechanism:** Mining only
**Reward for consensus keepers:** New BTC + TX fees
**Supply cap:** ~21 million

Dr Francesco Pierangeli
39698 Blockchain, Financial Applications and Cybersecurity
66

# Report structure and format

1) **Project:** Summarise the white paper in simple terms. The white paper is a written proposal by the coin's proponents explaining the purpose and mechanics of the project. Include the technical concepts in the appendix. Avoid crypto projects that do not have a white paper

2) **Purpose:** Describe the token/coin functional benefit. What problems is the project aiming to solve? How is the project different from existing initiatives? What are the tangible benefits of using crypto in the intended application as opposed to a non-blockchain technology-based solution?

3) **Financial analysis:** Market cap, coin supply and volume are a few of the most important stats to look at, how much is spent on trades involving the coin? How volatile is the price over the past year? Identify patterns

4) **Monetary policy:** Clearly define the coin supply as inflationary, deflationary or stagnant. Include circulating supply (number of coins circulating in the market), total supply (total amount of coins in existence) and max supply (max number of coins that will ever exist)

Dr Francesco Pierangeli
39698 Blockchain, Financial Applications and Cybersecurity
67

# Report structure and format

5) **Team & Community:** Number of wallets, monthly active addresses and wealth distribution. Is the list of team members available along with their credentials? Does the team have prior experience in the industry? What % of the cryptocurrency is hold by the founding team? If they hold >30% of total supply, what are they planning to do with it?

6) **Investors, partnerships & competition:** Examine investors and partnerships, are they well-established entities? Are there synergies that can be created? (e.g. a music crypto project backed by Snoop Dogg + a large VC in the creative industries who has partnerships with labels like Sony Music). Identify and analyse competitors

7) **Roadmap:** Is the adoption strategy outlined clearly? Is the initiatives on track with its roadmap? Do they have a good track record of meeting deadlines? Is the team displaying ability to complete the roadmap?

8) **Public relations and marketing:** Succeeding is not all about tech. A coin's adoption (and value) is also driven by publicity and sentiment. How is the company planning to gain traction? What is their public relation strategy and social media outreach?

Dr Francesco Pierangeli
39698 Blockchain, Financial Applications and Cybersecurity
68

# Useful sources

**Coinmarketcap.com:** provides market information (price, coin supply, marketcap) of projects listed on exchanges along with info about each, including official website and team

**Official website:** Legitimate projects have websites containing the white paper, a roadmap, founding team bios etc. There are many scams and scammers in the space, double check info and verify claims

**Community:** Join the token's Telegram, GitHub or Discord Chat Group and ask questions to fill in any knowledge gaps. If you're confused by the technical jargon, ask them questions. Note that communities are often biased don't believe anything you are told, do your own research

**News:** Cointelegraph, CoinDesk along with traditional outlets such as FT, Economist and CNBC. Search for news, interviews but only focus on verifiable facts

**Social media:** Online discussion forums such as Reddit, along with Twitter, Google, LinkedIn can all help understand the project better. A coin's success can be largely driven by public opinion, thus social media can provide a glimpse into what the crowd is thinking

Dr Francesco Pierangeli
39698 Blockchain, Financial Applications and Cybersecurity
69

# Summary

**Cryptoeconomics regulates the distribution of efforts while trying to guarantee information security**. Multiple consensus mechanisms exist seeking to be collaborative, egalitarian, interoperable and inclusive

**Cryptocurrencies valuation is highly controversial** and often estimation is in the eye of the beholder. Fundamental value remains elusive and difficult to calculate

**Psychological or behavioral forces could also affect the value of a token**. Returns have been significantly more volatile than conventional financial instruments

**Studying tokens using quantitative and qualitative finance methods is becoming more popular**. Conventional financial tools are not always applicable for token valuation. While there are several approaches tried in the literature, none is particularly convincing

Dr Francesco Pierangeli
39698 Blockchain, Financial Applications and Cybersecurity
70