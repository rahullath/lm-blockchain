# 39698 Blockchain, Financial Applications and Cybersecurity

# Bitcoin - A Deep Dive

**Dr Francesco Pierangeli**
f.pierangeli@bham.ac.uk
Birmingham Business School

---

# Overview

1.  A brief history of Bitcoin
2.  The Bitcoin ecosystem: wallets, addresses and transactions
3.  Consensus, mining and incentives

Dr Francesco Pierangeli
39698 Blockchain, Financial Applications and Cybersecurity
1

---

# 1. A brief history of Bitcoin

Dr Francesco Pierangeli
39698 Blockchain, Financial Applications and Cybersecurity
2

---

# Digital money

With digital money, **bits represent monetary value** that can be exchanged for goods and services. **Three questions** for accepting digital money are in order:

1)  Is digital money authentic or can it be counterfeit?
2)  Can digital money only be spent once?
3)  How is ownership proved?

The Bitcoin network addresses the above by combining prior inventions to create a decentralized payment system that does not rely on a central authority for **currency issuance, settlement and validation of transactions**

Dr Francesco Pierangeli
39698 Blockchain, Financial Applications and Cybersecurity
3

---

# Elements of the Bitcoin protocol

The Bitcoin protocol is based on previous ideas in cryptography and distributed systems but includes **four key innovations brought together by Satoshi Nakamoto**:

1)  A **decentralized** peer-to-peer network (protocol)
2)  A public transaction **ledger** (blockchain)
3)  A set of rules for **independent transaction validation, currency issuance and agreement** on the state of the ledger (**economic incentives and governance**)
4)  A mechanism for the creation of a **valid new block** (Proof-of-Work algorithm)

[Image Description: A graphic titled "Bitcoin is interdisciplinary" depicts a bookshelf with books labeled "Philosophy", "Game theory", "HISTORY OF MONEY", "Networks", "Economy", "Energy", "SOFTWARE", and "Innovation", illustrating the diverse fields of knowledge Bitcoin draws upon.]

Dr Francesco Pierangeli
39698 Blockchain, Financial Applications and Cybersecurity
4

---

# Cryptography mailing list on metzdowd.com

In Oct 2008 a paper titled “Bitcoin: A Peer-to-Peer Electronic Cash System" was posted on a cryptography mailing list with "**Satoshi Nakamoto**" as the author. No personal information were revealed

|         |                                      |
| :------ | :----------------------------------- |
| **From:** | Satoshi Nakamoto <satoshi@vistomail.com> |
| **Date:** | Fri Oct 31 14:10:00 EDT 2008         |
| **Subject:** | Bitcoin P2P e-cash paper             |

I've been working on a new electronic cash system that's **fully peer-to-peer**, with **no trusted third party**.

The paper is available at:
<http://www.bitcoin.org/bitcoin.pdf>

The main properties:

*   **Double-spending** is prevented with a peer-to-peer network.
*   **No mint** or other trusted parties.
*   Participants can be **anonymous**.
*   **New coins** are made from Hashcash style proof-of-work.

The proof-of-work for new coin generation also powers the network to prevent double-spending.

Satoshi Nakamoto

<https://www.metzdowd.com/pipermail/cryptography/2008-October/014810.html>

Dr Francesco Pierangeli
39698 Blockchain, Financial Applications and Cybersecurity
5

---

# Satoshi's departure

The bitcoin network was launched on **3 January 2009 (Genesis Block)**
Satoshi Nakamoto **last known email exchanges happened in April 2011**, leaving responsibility of developing the code and network to **a group of volunteers (decentralized). Nakamoto's identity is still unknown**

[Image Description: A satirical "BREAKING NEWS" image from "breakyourownnews.com" with a "LIVE" tag, showing a man resembling Satoshi Nakamoto at a podium. The headline reads "BITCOIN CEO TO INCREASE PRICES" and a ticker tape at the bottom states "PRICE OF A SAT BOUND TO RISE IN THE FUTURE - BITCOIN CEO: "OUR HAND IS FORCE". This image humorously portrays the mystery around Satoshi Nakamoto's identity and influence.]

Dr Francesco Pierangeli
39698 Blockchain, Financial Applications and Cybersecurity
6

---

# Early BTC Volunteers contributed to code, security and governance

[Image Description: Three stylized portraits with names and roles of early Bitcoin contributors.
1.  **Gavin Andresen**: Labeled "Bitcoin Developer" and "Bitcoin Foundation Co-Founder."
2.  **Pieter Wuille**: Labeled "Segwit Founder", "Bitcoin Core Maintainer", "Blockstream Co-Founder", and "Bitcoin Foundation Member."
3.  **Wladimir van der Laan**: Depicted with a crown, labeled "Bitcoin Core Maintainer" and "Bitcoin Foundation Member."
The image highlights key figures in Bitcoin's early development and governance.]

Source: newlibertystandard.io

Dr Francesco Pierangeli
39698 Blockchain, Financial Applications and Cybersecurity
7

---

# Early BTC Volunteers contributed to code, security and governance

[Image Description: Three stylized portraits with names and roles of early Bitcoin contributors.
1.  **Adam Back**: Labeled "Cypherpunk", "Cryptographer", "Hashcash Founder", and "Blockstream Co-Founder & CEO."
2.  **Luke Dashjr**: Labeled "Bitcoin Developer", "Eligius Mining Founder", "Bitcoin Knots Developer", and "Blockstream Co-Founder."
3.  **Hal Finney**: Labeled "Cypherpunk", "Cryptographer", "PGP Developer", "First Bitcoin Recipient", and "Reusable POW Founder."
The image highlights key figures in Bitcoin's early development and cryptography.]

Source: newlibertystandard.io

Dr Francesco Pierangeli
39698 Blockchain, Financial Applications and Cybersecurity
8

---

# Satoshi, who are you?

**Popular theory within the crypto**: the name "Satoshi Nakamoto" can be transliterated into Japanese katakana and hiragana symbols, which, when read as English letters, almost spell "Hal Finney":

[Image Description: A visual representation of a popular theory attempting to identify Satoshi Nakamoto. The name "SATOSHI NAKAMOTO" is shown at the top. Below it, arrows point to its Katakana or Hiragana transcription in Japanese symbols (サトしなカモと). Further arrows below these symbols indicate their reading as if they were English letters, which align to spell "HAL FinEY", suggesting a connection to Hal Finney.]

**Hal Finney** was a computer scientist, the first person to receive a Bitcoin transaction from Satoshi Nakamoto, and an early Bitcoin contributor. **Finney passed away in 2014**

Dr Francesco Pierangeli
39698 Blockchain, Financial Applications and Cybersecurity
9

---

# Money Electric: The Bitcoin Mystery (2024)

[Image Description: A movie poster for "MONEY ELECTRIC: THE BITCOIN MYSTERY (2024)" from HBO ORIGINAL. It features a stylized image of Benjamin Franklin from a $100 bill, with his eyes glowing brightly, symbolizing enlightenment or energy, and a Bitcoin logo ("B") superimposed over his forehead. The background is a greenish hue with faint patterns of currency.]

Dr Francesco Pierangeli
39698 Blockchain, Financial Applications and Cybersecurity
10

---

# Cypherpunks - The early bitcoiners

[Image Description: An infographic featuring a stylized illustration of a person in a hoodie, surrounded by binary code and text bubbles outlining the core beliefs of Cypherpunks.
- **Privacy and data protection are human rights.**
- **Increasing surveillance by governments and corporations threatens our democracy.**
- **We are fighting for the right to freedom of expression and information.**
- **We are committed to building anonymous systems.**
- **We are dedicated to the development of digital encryption technologies.**
- **The decentralized nature of bitcoin is necessary to avoid central control.**
- **Privacy is essential to protect against government surveillance and control.**
- **Cypherpunks write the code.**
The text at the bottom connects this to Bitcoin: "The history of bitcoin and the cypherpunks is closely related. Public-key encryption, digital signatures, and hash functions are just a few concepts developed by the cypherpunks in the 1990s and now applied in bitcoin."]

Source: bitcoinreise.com

Dr Francesco Pierangeli
39698 Blockchain, Financial Applications and Cybersecurity
11

---

# What is Bitcoin?

[Image Description: A large stylized Bitcoin logo (B) on the left side of the page.] Bitcoin is presented as a **decentralized payment system** which does NOT rely on a central bank or other ledger reconciling intermediaries [Image Description: A large stylized Bitcoin logo (B) on the right side of the page.]

Its native digital currency, **BTC**, can be exchanged among users via the **bitcoin network, a peer-to-peer network**, in which transactions are authenticated by **nodes** and recorded on a **public distributed ledger**

It supports relatively complex financial processes. Yet, each **node** follows few mathematical rules and **do not need to know or trust other members of the network**

The interaction between nodes is at the base of the **system integrity** which does not require any central coordination (i.e. no central server or point of control needed)

**Bitcoin created new scientific fields in distributed computing, economics and finance**

Dr Francesco Pierangeli
39698 Blockchain, Financial Applications and Cybersecurity
12

---

# A digital money ecosystem

**Bitcoin offers a form of digital money designed for the internet** as it is open, accessible and relatively fast. **There is no physical version of BTC, they only exist as transactions on the Bitcoin ledger**

**BTC** can be purchased, sold and exchanged for other currencies at specialized currency exchanges (**centralized and decentralized**) but also **ATMs**!

**Key pairs** act as identifier for users to prove ownership of BTCs and sign transactions in the Bitcoin network

A **digital wallet** (app on computer/smartphone or hardware module) is used to **manage keys. Possession of the secret key is the only prerequisite to spend BTCs, the control is in the hands of users**

[Image Description: A Bitcoin ATM (Automated Teller Machine) with a large orange "B" Bitcoin logo and text "BUY AND SELL BITCOIN". The screen of the ATM shows transaction details. There are signs for "BUY" and "SELL" at the top. On the right, a smaller sign with "HIPPOATM.COM" and customer support information is visible.]

Source: chainbytes.com

Dr Francesco Pierangeli
39698 Blockchain, Financial Applications and Cybersecurity
13

---

# An open-source network

**Permissionless system**: anyone can join the system, no need for authorization. Participants take up different roles based on their computer's processing power, **no one should have control over the network**

As the **code is open source** for everyone to use, it inspired hundreds of alternative coins, referred to as **altcoins**. Some of them derive directly from the Bitcoin open-source code (e.g. Litecoin, Dogecoin etc)

Bitcoin experienced multiple **hard forks**, including **Bitcoin Cash, Bitcoin Gold and Bitcoin SV**

Despite being open source, **the protocol is not as decentralized as portraited by its community, particularly in protocol development, mining activity and wealth distribution**

[Image Description: Four Bitcoin-related cryptocurrency logos.
1.  A green "B" for **Bitcoin Cash (BCH)**.
2.  An orange "B" for **Bitcoin SV (BSV)**.
3.  A yellow "B" for **Bitcoin (BTC)**.
4.  A blue "B" inside a circle for **Bitcoin Gold (BTG)**.
These represent different hard forks of Bitcoin.]

Dr Francesco Pierangeli
39698 Blockchain, Financial Applications and Cybersecurity
14

---

# Bitcoin genesis block

When the bitcoin network was launched, **the genesis block mined (issued) the first 50 BTCs**

**Bitcoin was created for political reasons.** The **coinbase transaction** (mining reward), contains the following message:

**The Times 03/Jan/2009**
**Chancellor on brink of second bailout for banks**

**Nakamoto wanted to reduce the power banks and governments have over monetary policy**, including using taxpayers' money to **bailout struggling financial institutions**

The Bitcoin network processes transactions 24/7 irrespective of location and amount, **tot market cap exceeded $2tn in 2024**

[Image Description: A newspaper clipping from "THE TIMES" dated Saturday, January 3, 2009. The prominent headline in the lower half of the page reads: "Chancellor on brink of second bailout for banks". This is the message embedded in the Bitcoin Genesis Block, highlighting the political context of Bitcoin's creation amidst the 2008 financial crisis.]

Dr Francesco Pierangeli
39698 Blockchain, Financial Applications and Cybersecurity
15

---

# Bitcoin genesis block

[Image Description: A screenshot from a blockchain explorer showing details of the "Bitcoin Genesis Block".
- A large Bitcoin "B" logo.
- Text: "Bitcoin Genesis Block Mined 03 January 2009 at 6:15 PM GMT by Satoshi Nakamoto with hash" followed by the block hash.
- A "SN" (Satoshi Nakamoto) icon and "Bitcoin Block 0" title.
- Details: "Mined on January 03, 2009 06:15:05", "All Blocks", "Satoshi", "Notable Block".
- A "Coinbase Message" box displaying: "EThe Times 03/Jan/2009 Chancellor on brink of second bailout for banks".
- "Bitcoin Genesis" text describing the block's mining, the 50 bitcoin coinbase reward being unredeemable, and total BTC sent/earned.
- A "Transactions" section with "From" and "To" details, showing one block reward of 50.00000000 BTC to address 1A1zP1eP5QGefi2DMPTfTL5SLmv7DivfNa.
The block hash `000000000019d6689c085ae165831e934ff763ae46a2a6c172b3f1b60a8ce26f` is highlighted.]

Source: blockchain.com/explorer

Dr Francesco Pierangeli
39698 Blockchain, Financial Applications and Cybersecurity
16

---

# Block 0 (TX 4a5e1e4baab89f3a32518a88c31bc87f618f76673e2cc77ab2127b7afdeda33b)

[Image Description: A screenshot from a blockchain explorer showing detailed information for "Genesis" transaction, identified by Hash ID `4a5e1e4baab89f3a32518a88c31bc87f618f76673e2cc77ab2127b7afdeda33b`.
**Summary**: It states the transaction was broadcasted on Jan 03, 2009, has 882,888 confirmations, and a current value of $4,797,156.
**Advanced Details**:
- Hash: `4a5e-a33b`
- Age: `16y 1m 4d 18h 34m 53s`
- Input Value: `$0.00`
- Fee: `0 BTC`, `$0.00`
- Fee/VB: empty
- Weight: `816`
- Coinbase: `Yes`
- RBF: `No`
- Version: `1`
- Time: `03 Jan 2009 06:15:05`
- Inputs: `1`
- Outputs: `1`
- Output Value: `50.00000000 BTC`, `$4,797,156`
- Fee/B: empty
- Size: `204 Bytes`
- Weight Unit: empty
- Witness: `No`
- Locktime: `0`
- BTC Price: `$95,943.13`
**From**: Shows "1 Block Reward 0.00 BTC $0.00".
**To**: Shows "1 Satoshi 1 50.00000000 BTC $4,797,156".
The transaction details confirm it is the first ever Bitcoin transaction, where Satoshi mined the genesis block and was rewarded 50 bitcoin, which are unspendable. The status is "Confirmed" and it states "This transaction is efficient, no issues detected."]

Source: blockchain.com/explorer

Dr Francesco Pierangeli
39698 Blockchain, Financial Applications and Cybersecurity
17

---

# Block 0 (TX 4a5e1e4baab89f3a32518a88c31bc87f618f76673e2cc77ab2127b7afdeda33b)

[Image Description: A screenshot from a blockchain explorer displaying the JSON output for the Genesis transaction (Hash ID: `4a5e1e4baab89f3a32518a88c31bc87f618f76673e2cc77ab2127b7afdeda33b`).
The JSON object contains fields like `txid`, `size`, `version`, `locktime`, `fee`, `inputs`, `outputs`, `block`, `deleted`, `time`, `rbf`, and `weight`.
The `sigscript` field within the `inputs` array is highlighted, containing a long hexadecimal string: `04ffff001d0104455468652054696d65732030332f4a616e2f32303039204368616e63656c6c6f72206f6e206272696e6b206f66207365636f6e64206261696c6f757420666f722062616e6b73`.
Below the JSON, there is text explaining that "The 'sigscript' (or scriptSig in Bitcoin Core terminology) is where the **embedded message** is stored. Let's decode it:".
- **Raw Hexadecimal Data:** The highlighted `sigscript` hex string.
- **Decoded ASCII Message:** "The Times 03/Jan/2009 Chancellor on brink of second bailout for banks".]

Dr Francesco Pierangeli
39698 Blockchain, Financial Applications and Cybersecurity
18

---

# Block 666,666 (TX 057954bb28527ff9c7701c6fd2b7f770163718ded09745da56cc95e7606afe99)

[Image Description: A screenshot from a blockchain explorer showing detailed information for a Bitcoin Transaction from Block 666,666, identified by Hash ID `057954bb28527ff9c7701c6fd2b7f770163718ded09745da56cc95e7606afe99`.
**Summary**: It states the transaction was broadcasted on Jan 18, 2021, has 216,216 confirmations, and a current value of $829.82.
**Advanced Details**:
- Hash: `0579-fe99`
- Position: `2`
- Age: `4y 0m 20d 13h 13m 4s`
- Input Value: `0.01000000 BTC`, `$960.22`
- Fee: `0.00135800 BTC`, `$130.40`
- Fee/VB: `595.614 sat/vByte`
- Weight: `910`
- Coinbase: `No`
- RBF: `No`
- Version: `1`
- Block ID: `666,666`
- Time: `18 Jan 2021 11:28:03`
- Inputs: `1`
- Outputs: `3`
- Output Value: `0.00864200 BTC`, `$829.82`
- Fee/B: `438.065 sat/B`
- Size: `310 Bytes`
- Weight Unit: `149.231 sat/WU`
- Witness: `Yes`
- Locktime: `0`
- BTC Price: `$96,021.80`
**From**: Shows "1 bc1q6p8zxc6grqnxquzazkdhw2sxkc2xz008w3xp4m 0.01000000 BTC $960.22".
**To**: Shows three outputs:
1. `1GoDxxMEvikCb7JLAuqGWNeht75E48AgN6 0.00432100 BTC $414.91` (highlighted)
2. `1BibLEafdYxCvioFhuemkbiY9r6TT5iNBn 0.00432100 BTC $414.91` (highlighted)
3. `Unknown 0.00000000 BTC $0.00`
**Decoded OP_Return**: "Do not be overcome by evil, but overcome evil with good - Romans 12:21".]

Source: blockchain.com/explorer

Dr Francesco Pierangeli
39698 Blockchain, Financial Applications and Cybersecurity
19

---

# Block 666,666 (TX 057954bb28527ff9c7701c6fd2b7f770163718ded09745da56cc95e7606afe99)

[Image Description: A screenshot from a blockchain explorer displaying the JSON output for a transaction (Hash ID: `057954bb28527ff9c7701c6fd2b7f770163718ded09745da56cc95e7606afe99`) from Block 666,666.
The JSON object shows details of the transaction, focusing on the outputs. One of the `pkscript` fields is highlighted, containing a long hexadecimal string: `6a46446f206e6f74206265206f766572636f6d65206279206576696c2c20627574206f766572636f6d65206576696c207769746820676f6f64202d20526f6d616e732031323a3231`.
Below the JSON, there are sections for decoding this hexadecimal data:
- **Raw Hex Data:** The highlighted `pkscript` hex string.
- **Step 2: Convert Hex to Text**
- **Decoded ASCII message:** "Do not be overcome by evil, but overcome evil with good - Romans 12:21". This is an OP_Return message.]

Dr Francesco Pierangeli
39698 Blockchain, Financial Applications and Cybersecurity
20

---

# Find the below message

**Block 629,999 – May 11, 2020:**

**Message:** "NYTimes 09/Apr/2020 With $2.3T Injection, Fed's Plan Far Exceeds 2008 Rescue"

**Significance:** Prior to Bitcoin's third halving, F2Pool included this message referencing a New York Times headline, drawing parallels between the 2020 economic stimulus measures and those of 2008, echoing the sentiment of the original genesis block

[Image Description: A news article image from Washington Post, April 9, titled "With $2.3 Trillion Injection, Fed's Plan Far Exceeds Its 2008 Rescue". Below the title, it states, "The Federal Reserve said it would buy some municipal bonds and some riskier debt to help governments and companies." The image shows Jerome H. Powell, the Federal Reserve Chair, speaking. This headline is similar to the embedded message found in Bitcoin Block 629,999, which references a New York Times article about the Fed's stimulus measures during the COVID-19 pandemic, drawing parallels to the 2008 financial crisis.]

Dr Francesco Pierangeli
39698 Blockchain, Financial Applications and Cybersecurity
21

---

# Some Bitcoin milestones

| Date       | Milestone                                                                  |
| :--------- | :------------------------------------------------------------------------- |
| 31-Oct-08  | Satoshi Nakamoto publishes the Bitcoin white paper                         |
| 03-Jan-09  | Bitcoin network launches, genesis block mined (50 BTC)                     |
| 22-May-10  | Bitcoin Pizza Day: 10,000 BTC used to buy two pizzas                       |
| 09-Feb-11  | Bitcoin reaches parity with the US dollar (1 BTC = $1) on Mt. Gox          |
| 28-Nov-12  | First Bitcoin halving: Block reward drops from 50 BTC to 25 BTC            |
| 07-Feb-14  | Mt. Gox halts withdrawals, files for bankruptcy after losing 850,000 BTC   |
| 01-Aug-17  | Bitcoin Cash hard fork occurs, splitting from Bitcoin                      |
| 18-Dec-17  | Bitcoin reaches then all-time high of $19,700 before 2018 crash            |
| May-20     | Third Bitcoin halving: Block reward decreases to 6.25 BTC                  |
| Feb-21     | Bitcoin market cap surpasses $1 trillion, Tesla invests $1.5B              |
| Oct-21     | Bitcoin hits new all-time high of $69,000                                  |
| Mar-23     | Bitcoin rebounds to $28,000 after SVB and Credit Suisse failures           |
| Jan-24     | SEC approves 11 Bitcoin spot ETFs, including BlackRock and Fidelity        |
| 2024       | Fourth Bitcoin halving: Block reward = 3.125 BTC & Bitcoin hits $100,000 in Dec |

Dr Francesco Pierangeli
39698 Blockchain, Financial Applications and Cybersecurity
22

---

# How it started, how is going

[Image Description: A collage of negative news headlines about Bitcoin.
- From **Fool's Gold**: "Bitcoin is a Ponzi scheme - the Internet's favorite currency will collapse."
- From **Newsweek Tech & Science**: "Bitcoin Mining on Track to Consume All of the World's Energy by 2020."
- From **Crypto Decoded**: "China's war on bitcoin just hit a new level with its latest crypto crackdown."
- From **The Washington Post Innovations**: "R.I.P., Bitcoin. It's time to move on."
- From **UBS Chairman**: "Bitcoin Currency Will Fail, Has No Lender of Last Resort."
The image reflects early and ongoing skepticism and challenges faced by Bitcoin.]

Source: bitcoinreise.com

Dr Francesco Pierangeli
39698 Blockchain, Financial Applications and Cybersecurity
23

---

# How it started, how is going

[Image Description: A collage of news headlines about Bitcoin, contrasting past skepticism with recent adoption by institutional finance.
- **CNBC BITCOIN (2017)**: "BlackRock CEO Larry Fink calls bitcoin an 'index of money laundering'".
- **CNBC MARKETS (2023)**: "BlackRock files for spot bitcoin ETF, with Coinbase as a crypto custodian".
- **CNBC CRYPTO WORLD (2024)**: "BlackRock's Larry Fink says bitcoin ETFs are just the first step in the technological revolution of finance".
- **Right side image**: A video still from what appears to be a BlackRock event or advertisement, showing people interacting with a large Bitcoin "B" logo on a screen, suggesting institutional embrace.]

Dr Francesco Pierangeli
39698 Blockchain, Financial Applications and Cybersecurity
24

---

# BTC price dynamics & Google trends (2015-2025)

[Image Description: Two line charts illustrating Bitcoin's price dynamics and Google search trends from 2015 to 2025.
- **Left Chart (BTC Price)**: Shows Bitcoin price in USD over time, with significant peaks and troughs highlighted by yellow circles and specific price points (e.g., 96.0K). The price is on the y-axis (25.0K to 96.0K) and years 2016-2024 on the x-axis. Source: Coinmarketcap.com.
- **Right Chart (Google trends)**: Displays "Note" (search interest index) on the y-axis (0 to 100) against time (Aug 1, 2015 to Jun 1, 2021) on the x-axis. It shows several spikes in search interest, generally correlating with periods of high price volatility or rapid price increases. Source: Google trends.]

Dr Francesco Pierangeli
39698 Blockchain, Financial Applications and Cybersecurity
25

---

# BTC is the undisputed king of the crypto world

| #  | Name         | Price      | Market Cap          | Volume (24h)        | Circulating Supply |
| : | :----------- | :--------- | :------------------ | :------------------ | :----------------- |
| 1  | Bitcoin BTC  | Buy $91,116.88 | $1,820,363,564,539  | $35,338,515,489     | 19.97M BTC         |
| 2  | Ethereum ETH | Buy $3,101.23  | $374,302,741,037    | $22,877,627,440     | 120.69M ETH        |
| 3  | Tether USDT  | Buy $0.9990    | $186,816,759,659    | $83,639,674,440     | 187B USDT          |
| 4  | BNB BNB      | Buy $914.24    | $124,667,939,691    | $2,617,808,704      | 136.36M BNB        |
| 5  | XRP XRP      | Buy $1.92      | $117,272,408,162    | $3,013,213,844      | 60.78B XRP         |
| 6  | USDC USDC    | Buy $0.9997    | $75,628,399,050     | $13,924,732,340     | 75.64B USDC        |
| 7  | Solana SOL   | Buy $129.10    | $73,017,100,460     | $3,987,310,341      | 565.58M SOL        |
| 8  | TRON TRX     | Buy $0.3043    | $28,824,755,585     | $728,021,918        | 94.71B TRX         |
| 9  | Dogecoin DOGE| Buy $0.1256    | $21,154,839,368     | $1,050,481,760      | 168.39B DOGE       |
| 10 | Cardano ADA  | Buy $0.3605    | $12,992,000,986     | $601,791,746        | 36.03B ADA         |

Source: Coinmarketcap.com

Dr Francesco Pierangeli
39698 Blockchain, Financial Applications and Cybersecurity
26

---

# 2. The Bitcoin ecosystem: wallets, addresses and transactions

Dr Francesco Pierangeli
39698 Blockchain, Financial Applications and Cybersecurity
27

---

# The Bitcoin Network

**Bitcoin is structured as a peer-to-peer network** architecture on top of the internet. The term “bitcoin network" refers to the **collection of nodes** running the bitcoin P2P protocol

There is no hierarchy within the network as **participants in the network are all equal**. Nodes provide and consume services at the same time (no single server or centralized service)

In addition to the bitcoin P2P protocol, there are other protocols such as **Stratum** (used for mining) and **lightweight** (used for mobile/desktop wallets like MetaMask)

Although nodes in the bitcoin P2P network are equal, they take on **different roles depending on the functionality they are supporting**

A bitcoin network node can have four primary functions: **wallet, miner, full blockchain database and network routing node**

[Image Description: A diagram titled "The Bitcoin Network" showing four interconnected nodes, each representing a primary function:
- **W**allet (green circle)
- **M**iner (blue circle)
- **B** Full Blockchain (yellow circle)
- **N**etwork Routing Node (red circle)
The diagram illustrates the distributed nature of the Bitcoin network and the different roles nodes can play.]

Dr Francesco Pierangeli
39698 Blockchain, Financial Applications and Cybersecurity
28

---

# Bitcoin Core architecture

[Image Description: A diagram illustrating the architecture of Bitcoin Core. It shows a central "Bitcoin Core" component interacting with a "P2P Network" on one side and an "App" via "RPC" on the other. Within Bitcoin Core, key modules are highlighted:
- **W**allet: Connects to a "Connection Manager" and an "App" via "RPC."
- **N**etwork (Routing Node): Connects to "Peer Discovery" and "Connection Manager."
- **M**iner: Connects to "Mempool" and "Headers" (Blocks).
- **B** Full Blockchain: Consists of "Mempool" (containing "Txs"), "Validation Engine," "Storage Engine" (containing "Blocks" and "Coins").
Arrows indicate the flow of information and interactions between these components. Yellow boxes highlight major components like Wallet, Miner, Full Blockchain, and Routing Node.]

Source: Antonopoulos (2023)

The Bitcoin protocol can be accessed using a **client application** that speaks to the protocol

**Bitcoin Core is the most popular software** used to connect to the Bitcoin network and run a node

It represents the **reference implementation** of the system, describing how each part should be implemented

A **wallet is the most common user interface** to the bitcoin system, like a web browser (e.g. Chrome, Safari) is the most common user interface for the HTTP protocol

Wallets should build using best practice (e.g. **BIP-32, 39 and 44 standards**) although they may different in quality, performance and security

Dr Francesco Pierangeli
39698 Blockchain, Financial Applications and Cybersecurity
29

---

# Concentration of reachable Bitcoin nodes (Jan 2026)

The main bitcoin network consists of around **20.000 listening nodes**, most of them run various versions of the bitcoin reference client (Bitcoin Core)

| RANK | COUNTRY            | NODES      |
| :--- | :----------------- | :--------- |
| 1    | n/a                | 14957 (63.02%) |
| 2    | United States      | 2617 (11.03%) |
| 3    | Germany            | 1254 (5.28%) |
| 4    | France             | 699 (2.95%) |
| 5    | Canada             | 410 (1.73%) |
| 6    | Finland            | 384 (1.62%) |
| 7    | Netherlands        | 347 (1.46%) |
| 8    | United Kingdom     | 316 (1.33%) |
| 9    | Switzerland        | 253 (1.07%) |
| 10   | Russian Federation | 195 (0.82%) |

[Image Description: A world map displaying the geographical distribution of reachable Bitcoin nodes. Countries with higher concentrations of nodes are depicted with more dense clusters of small blue circles. Major concentrations appear in North America (especially the United States and Canada) and Europe (Germany, France, UK, Netherlands, Finland). East Asia (China, Japan) and Australia also show notable presence. The map visually complements the table indicating the top countries by node count, showing that many nodes have an "n/a" country, followed by the United States and European nations.]

Source: bitnodes.10

Dr Francesco Pierangeli
39698 Blockchain, Financial Applications and Cybersecurity
30

---

# Bitcoin Core adoption (2026)

**Share of Bitcoin nodes adopting Bitcoin Core (yellow) vs other software implementations**

[Image Description: A pie chart showing the share of Bitcoin nodes adopting different software implementations. The largest segment, in yellow, represents "Bitcoin Core" at 77.89%. The second largest, in green, is "Bitcoin Knots" at 21.99%. Smaller segments, all 0.06% or less, represent "Bitcoin Classic", "bcoin", "Bitcoin UASF", "Bitcore", and "btcd".]

**Tot. number of nodes adopting Bitcoin Core (yellow) vs tot. number of Bitcoin nodes (black) over time**

[Image Description: A line chart showing the total number of Bitcoin nodes (black line) and the number of nodes adopting Bitcoin Core (yellow line) over time, from 2016 to 2026. The y-axis ranges from 0 to 20k nodes. Both lines show a general upward trend, with "Bitcoin Core Nodes" closely tracking the "Bitcoin Nodes" line, indicating Bitcoin Core's dominant adoption. The chart includes a legend for various node types (Bitcoin Nodes, Bitcore Nodes, Bitcoin Core Nodes, Bitcoin UASF Nodes, Bitcoin Knots Nodes, bcoin Nodes, btcd Nodes, Bitcoin Classic Nodes).]

source: coin.dance

Dr Francesco Pierangeli
39698 Blockchain, Financial Applications and Cybersecurity
31

---

# Bitcoin blocks, TX and address format

The **secret and public keys are very large integers**, to represent them there are several options:

1)  **Binary**: numerals 0 to 1 (as represented in computers)
2)  **Decimal**: numerals 0 to 9 (what we use in our daily lives)
3)  **Hexadecimal**: numerals 0 to 9 and letters a to f (**SHA-256 hash is represented as a 64-character hex string**)

**Hexadecimal is used to represent Seed and keys, as well as identify blocks and transactions in Bitcoin**

4)  **Base58**: lowercase/capital letters A-Z and numbers without the four easy-to-confuse symbols (0, O, 1, I), tot 58 characters

Data is **Base58Check-encoded** to make it compact, easy to read, and easy to detect errors.
**Base58 is used to represent Bitcoin addresses, using the following alphabet:**

123456789
ABCDEFGHJKLMNPQRSTUVWXYZ
abcdefghijkmnopqrstuvwxyz

Dr Francesco Pierangeli
39698 Blockchain, Financial Applications and Cybersecurity
32

---

# Generating a Bitcoin address

[Image Description: A flowchart illustrating the process of generating a Bitcoin address.
1.  **Random Number Generator** produces a "Twelve word mnemonic code" (e.g., "army van defense carry jealous true garbage claim echo media make crunch") and a "512-bit random number."
2.  The random number is fed into a **Key Stretching Function** (PBKDF2 using HMAC-SHA512 with 2048 rounds) to produce a "HMAC-SHA512 (512 bits output)," which is the **seed**.
3.  The seed goes through a "One-Way Hash Function" to produce **k** (Master Private Key).
4.  **k** (Master Private Key) is multiplied by **G** (generator point on curve secp256k1) using "Elliptic Curve Multiplication (One-Way)" to produce **K** (Master Public Key).
5.  **K** then goes through a "Hashing Function (One-Way)" to produce **A** (Bitcoin Address).
A box labeled "Hardened / Not Hardened Key derivation" is also shown under "Master Private Key" and "Master Public Key." "WIF (Wallet Import Format)" is indicated as derived from the Master Private Key (k).]

Source: derived from Antonopoulos (2023)

The **seed** is input into the Hash-based Message Authentication Code (HMAC)-SHA512 algorithm, and the resulting hash is used to create a **master private key (k)**

The master private key (**k**) then generates a corresponding **master public key (K)** using the **elliptic curve multiplication process** where generator point **G** is one point on curve **secp256k1**

**K = k x G**

Dr Francesco Pierangeli
39698 Blockchain, Financial Applications and Cybersecurity
33

---

# Example: From mnemonic and seed to private and public key

**Mnemonic (24 words - BIP-39 format):**
invest perfect drive unaware museum palm stick velvet army control ribbon combine arrange twin pulse remain dragon ticket peanut snow hint clutch rack mystery

[Image Description: A flowchart demonstrating the derivation of Bitcoin keys from a mnemonic phrase.
1.  **Mnemonic (24 words - BIP-39 format)** leads to a "seed" (512-bit random number) via "Key Stretching Function PBKDF2 using HMAC-SHA512 (2048 rounds)".
2.  The **BIP-39 Seed (512-bit random number - showed in 128 Hexadecimal)** is `6c2a2d9f5c7e6ffb0d58f19457cde1ae925b216fef937bb7e17353b89cda88c12bdf72b68f57bc6e1e2c4fbd66c29f56798f38bfc99e5c997a01e5088700ed89`.
3.  This seed then undergoes "HMAC-SHA512 (512 bits output)" and "One-Way Hash Function" to produce **k** (BIP-32 Master Private Key), which is `c9b328c93e9e7ad47306aef88c2a74336fddc2f2454c74f623e73ad1d531a4bf`.
4.  The private key **k** is then used in "Elliptic Curve Multiplication (One-Way)" (`K = k x G`) to derive **K** (Master Public Key), which is `04bfc9b81395bb5ea80fdf7c6d58a13efc99e4d8634c7e74c9303db37995a02b372edcfbe983715adad1e60b5448b7b0b93da6eb92ce43a7bffde8e03b5b50123`.
A separate branch shows "Master Chain Code (256-bit)" derived from the seed, used for "Hardened key derivation of child keys (BIP-32)".]

Dr Francesco Pierangeli
39698 Blockchain, Financial Applications and Cybersecurity
34

---

# From secret and public key to WIF and BTC address

**Convert Private Key into Wallet Import Format (WIF) that Bitcoin wallets can import:**
(Add prefix) Compute **double SHA-256**, append checksum of first 32 bits and convert to **Base58Check** encoding
**Wallet Import Format (WIF) standard allow Bitcoin wallets to import and export private keys**

[Image Description: A flowchart illustrating the conversion from a private key to Wallet Import Format (WIF) and from a compressed public key to a Bitcoin address.
**Top path (Private Key to WIF):**
1.  **Secret Key k** (`c9b328c93e9e7ad47306aef88c2a74336fddc2f2454c74f623e73ad1d531a4bf`) is shown.
2.  It's converted to **Public Key K** (`K=kxG secp256k1`) using "Elliptic Curve Multiplication (One-Way)".
3.  The Public Key K is then processed through "Base58Check Encoding" to yield the **WIF Secret Key** (`L3g2YZfK6mdNUuWh29PLCHPawLqpB9ZTV2Mv8FH5tQ3VVH6jLaRg`).
**Bottom path (Compressed Public Key to Bitcoin Address):**
1.  **Prefix 02 or 03 are used for compressed public key**.
2.  **Compressed Public Key** (`02bfc9b81395bb5ea80fdf7c6d58a13efc99e4d8634c7e74c9303db37995a02b3`).
3.  This is processed through "Base58Check Encoding" to yield the **Compressed Base58 Encoded Address** (`1L8bG9RXYC7TVYrQuDSNsPBwvFG1U6xwsq`).]

**Convert a Public Key into a common Bitcoin Address (Pay-to-Public-Key Hash):**
Compute **SHA-256 then RIPEMD-160** (Add Prefix) append checksum of first 32 bits and convert to **Base58Check** encoding

Dr Francesco Pierangeli
39698 Blockchain, Financial Applications and Cybersecurity
35

---

# From public key to Bitcoin address (expanded)

[Image Description: An expanded flowchart detailing the process of deriving a Bitcoin address from a Public Key.
1.  Starts with **Public Key** (Compressed or Uncompressed).
2.  This undergoes **SHA256** hashing.
3.  The result is then hashed with **RIPEMD160**. (This combined step is labeled "Double Hash" or "HASH160").
4.  The output is the **Public Key Hash** (20 bytes/160 bits).
5.  This Public Key Hash then goes through **Base58Check Encode with 0x00 version prefix**.
6.  The final result is the **Bitcoin Address** (Base58Check Encoded Public Key Hash).]

Source: Antonopoulos (2023)

Dr Francesco Pierangeli
39698 Blockchain, Financial Applications and Cybersecurity
36

---

# From public key to Bitcoin address (expanded)

[Image Description: A detailed flowchart illustrating the steps of converting a public key to a Bitcoin address, with a focus on the Base58Check Encoding.
1.  **A=Public Key**
2.  **B=SHA256(A)**
3.  **C=RIPEMD160(B)** (This is the Public Key Hash)
4.  For **Base58Check Encode**:
    a.  A **Prefix** is prepended to **C**.
    b.  The result (`Prefix||C`) is hashed with **D=SHA256(Prefix||C)**.
    c.  **D** is then hashed with **E=SHA256(D)**.
    d.  The first 4 bytes of **E** become the **Checksum**.
    e.  The **Prefix**, **C**, and **Checksum** are combined and Base58 encoded to form the **Bitcoin Address = Base58Check Encoded Public Key**.]

Dr Francesco Pierangeli
39698 Blockchain, Financial Applications and Cybersecurity
37

---

# Example: Uncompressed public key to Bitcoin address

[Image Description: A flowchart demonstrating the conversion of an uncompressed public key to a Bitcoin address.
1.  **Uncompressed Public Key** is `04579afad03cf11bedd612f7f156bd8c8ee7ab063eecf855a989e84604efa488cb1c6909c43ed944d7fb55d4ea5763f482d96a8705f31668a30664861fdae2855d`.
2.  This is hashed using **SHA256**, resulting in `28bcaff01234071645bbb9af5da1e6981b9a4bfe317488b33e111845991cbe36`.
3.  The SHA256 output is then hashed using **RIPEMD160**, resulting in `4bcc96fe592c2e4d59c6b9facbc5d57c6150b312`.
4.  To form the **Base58 Encoded Bitcoin Address**:
    a.  A `00` prefix is added to the RIPEMD160 hash (`004bcc96fe592c2e4d59c6b9facbc5d57c6150b312`).
    b.  This is then hashed twice with SHA256 to generate a 4-byte checksum (`35451945` after the second SHA256 of the prior SHA256 output).
    c.  The prefixed RIPEMD160 hash and the checksum (`004bcc96fe592c2e4d59c6b9facbc5d57c6150b31235451945`) are Base58 encoded to produce the final **Bitcoin Address**: `17unmY9kEdgSuYB5xd4paUBP1Ubzo3EgtL`.]

Dr Francesco Pierangeli
39698 Blockchain, Financial Applications and Cybersecurity
38

---

# Example: Compressed public key to Bitcoin address

[Image Description: A flowchart demonstrating the conversion of a compressed public key to a Bitcoin address.
1.  **Compressed Public Key** is `03579afad03cf11bedd612f7f156bd8c8ee7ab063eecf855a989e84604efa488cb`.
2.  This is hashed using **SHA256**, resulting in `0c73c5e00bcbdbdbb7092b29fdcf8671f53fb2fffc1a823cac4ba990d108a9be`.
3.  The SHA256 output is then hashed using **RIPEMD160**, resulting in `581617645032f35772705c9c0688efaf2ea11a30`.
4.  To form the **Base58 Encoded Bitcoin Address**:
    a.  A `00` prefix is added to the RIPEMD160 hash (`00581617b45032f35772705c9c0688efaf2ea11a30`).
    b.  This is then hashed twice with SHA256 to generate a 4-byte checksum (`733e3b7b` after the second SHA256 of the prior SHA256 output).
    c.  The prefixed RIPEMD160 hash and the checksum (`00581617b45032f35772705c9c0688efaf2ea11a30733e3b7b`) are Base58 encoded to produce the final **Bitcoin Address**: `192kvuHdhNgJ9h1YG3E8AKxWSyRHdH9Tqt`.]

Dr Francesco Pierangeli
39698 Blockchain, Financial Applications and Cybersecurity
39

---

# Transactions

**Transactions are the most important part of Bitcoin.** Everything is designed to ensure that transactions can be created, propagated on the network, validated and added to the ledger correctly

Bitcoin adopts a **transaction-based system** contrary to the **account-based system** in Ethereum. A user balance is the sum of all **unspent transaction outputs (UTXO)** that relates to a specific address

The balance is created by the **wallet app** by scanning the blockchain and aggregating the value of any UTXO of a certain key pair scattered among hundreds of transactions and blocks

**Every transaction must spend the entire amount associated with the address**, even if only a fraction of the amount is sent to the payee's address. The remainder should go to an address controlled by the payer

Dr Francesco Pierangeli
39698 Blockchain, Financial Applications and Cybersecurity
40

---

# Moving bitcoins between Bob and Alice (assume no fees)

**Example:** If Bob has a UTXO worth 10 BTC and he wants to pay 1 BTC to Alice, the transaction must produce two outputs, one paying 1 BTC to the desired recipient (Alice) and a second paying 9 BTC in change back to Bob

[Image Description: A diagram illustrating two Bitcoin transactions (TX A and TX B) involving Bob and Alice, assuming no fees.
**Left (Bob's side):**
- **Bob Balance** shows a starting UTXO of **10 BTC**.
- **TX A (Transaction):**
    - Input: 10 BTC (from Bob's UTXO)
    - Output 1: 1 BTC "to Alice" (Bob Spends)
    - Output 2: 9 BTC "to Bob" (change back to Bob)
**Right (Alice's side):**
- **Alice Receives** the 1 BTC from TX A.
- **TX B (Transaction):** Alice has multiple inputs from different sources:
    - Input 1: 1 BTC "from Bob" (from TX A)
    - Input 2: 0.1 BTC "from her dad"
    - Input 3: 0.2 BTC "from her sister"
- Output: 1.3 BTC "to her employee" (Alice Spends).
This demonstrates how UTXOs are spent entirely, with change returned to the sender, and how multiple inputs can form a single transaction.]

Dr Francesco Pierangeli
39698 Blockchain, Financial Applications and Cybersecurity
41

---

# Inputs and Outputs (with fees)

**Bob pays Alice a certain amount of BTCs, pays a transaction fee to the miner, and sends the remainder to an address under his control** as shown in type **b** below.
Every transaction moves its **unspent transaction outputs (UTXO)** from one address to the next

[Image Description: A series of five diagrams ((a) to (e)) illustrating different input/output structures in Bitcoin transactions, with type (b) highlighted for explanation.
**Transaction Fee** is shown at the top.
- **Diagram (a):** Shows one input to one output.
- **Diagram (b) (highlighted):** Shows one "Bob UTXO" as input. It has two outputs: one to "Alice" and another back to "Bob" (this represents change). The difference between the input and sum of outputs is the transaction fee.
- **Diagram (c):** Shows multiple inputs leading to multiple outputs.
- **Diagram (d):** Shows multiple inputs leading to one output.
- **Diagram (e):** Shows one input leading to multiple outputs.
The diagrams visually explain how UTXOs are consumed as inputs and new UTXOs are created as outputs, and how change is handled.]

Dr Francesco Pierangeli
39698 Blockchain, Financial Applications and Cybersecurity
42

---

# Tracking a transaction

**Blockchain explorer**: web application that operates as a **search engine**. It allows to search for addresses, transactions, blocks and see the relationships and flows between them

Popular blockchain explorers include:

*   **Blockchain.com**: One of the earliest and most widely used explorers for Bitcoin
*   **Blockstream Explorer**: A Bitcoin explorer with Lightning Network support
*   **BTCscan**: A simple and efficient Bitcoin explorer
*   **Mempool.space**: Provides detailed transaction and fee insights for Bitcoin and Lightning Network

A search function can take a **bitcoin address** (Base58), **transaction hash** or **block hash** (Hex 64) and retrieve corresponding information from the bitcoin network

Dr Francesco Pierangeli
39698 Blockchain, Financial Applications and Cybersecurity
43

---

# A single transaction within block 600.000

This transaction was first broadcasted to the Bitcoin network on October 19, 2019 at 2:04 AM GMT+2.
It had 125,019 confirmations on the network when checked. Around 4.27 BTC was sent in this transaction ($34k at the time)

|                                 |                                                                                                                              |                                   |                                     |
| :------------------------------ | :--------------------------------------------------------------------------------------------------------------------------- | :-------------------------------- | :---------------------------------- |
| **Bitcoin Address:**            | **3M92sq9ssFaNbEwF47uteVKJsbw125juS7**                                                                                       | **Bitcoin Addresses:**            | **1KwCFuU3Y9T4qF3Xt55SbDzWbkdQhMkW9i**  |
|                                 |                                                                                                                              |                                   | **3M92sq9ssFaNbEwF47uteVKJsbw125juS7**  |
| **Transaction ID / Hash**       | **d8974a3a6596fbd86bd1f794a221639c37d76333394bf03fddd61b48a1505f8b1**                                                        | **Total Input**                   | **4.27887989 BTC**                  |
| **Status**                      | Confirmed                                                                                                                    | **Total Output**                  | **4.27871189 BTC**                  |
| **Received Time**               | 2019-10-19 02:04                                                                                                             | **Fees**                          | **0.00016800 BTC**                  |
| **Size**                        | 249 bytes                                                                                                                    | **Fee per byte**                  | **67.470 sat/B**                    |
| **Weight**                      | 669                                                                                                                          | **Fee per vbyte**                 | **100.000 sat/vByte**               |
| **Included in Block**           | **600000**                                                                                                                   | **Fee per weight unit**           | **25.112 sat/WU**                   |
| **Confirmations**               | 125,019                                                                                                                      | **Value when transacted**         | **$34,033.51**                      |

Source: www.blockchain.com/explorer

Dr Francesco Pierangeli
39698 Blockchain, Financial Applications and Cybersecurity
44

---

# Inputs/Outputs dynamics (net of fees)

**Transaction ID**: d8974a3a6596fbd86bd1f794a221639c37d76333394bf03fddd61b48a1505f8b1

[Image Description: A diagram illustrating the inputs and outputs of a specific Bitcoin transaction (Transaction ID: `d8974a3a6596fbd86bd1f794a221639c37d76333394bf03fddd61b48a1505f8b1`).
**Left side (Bob UTXO):** Shows Bob's unspent transaction output as the `Input0`.
**Right side (Outputs):**
-   The first output goes to address `3M92sq9ssFaNbEwF47uteVKJsbw125juS7` (Bob's address, for change) with a value of `3.27871189 BTC`. Status: Spent.
-   The second output goes to address `1KwCFuU3Y9T4qF3Xt55SbDzWbkdQhMkW9i` (Alice's address) with a value of `1.00000000 BTC`. Status: Spent.
**Bottom side (Inputs):**
-   The input address `3M92sq9ssFaNbEwF47uteVKJsbw125juS7` (Bob's address) is shown as the source, with a value of `4.27887989 BTC` (labeled as Output from previous transaction).
An arrow points upwards from "Inputs" to "Outputs," indicating the flow of value in the transaction.]

Source: <https://www.blockchain.com/explorer>

Dr Francesco Pierangeli
39698 Blockchain, Financial Applications and Cybersecurity
45

---

# Chaining Transactions

**Bitcoin transactions are chained together to represent movements of value from one address to the next**

[Image Description: A diagram illustrating how Bitcoin transactions are chained together.
-   **Left Block (Owner N-1):** Shows "Owner N-1's Address = Hashed Public Key" and "Owner N-2's Signature." Below, "Owner N-1's Secret Key" is used to "Sign."
-   **Middle Block (Owner N):** "Owner N's Address = Hashed Public Key" and "Owner N-1's Signature." An arrow from the previous block's "Hashed Public Key" leads to this block's input. "Owner N-1's Signature" is verified here. Below, "Owner N's Secret Key" is used to "Sign."
-   **Right Block (Owner N+1):** "Owner N+1's Address = Hashed Public Key" and "Owner N's Signature." An arrow from the middle block's "Hashed Public Key" leads to this block's input. "Owner N's Signature" is verified here. Below, "Owner N+1's Secret Key" is shown.
Each block contains a "Hash" field linked to the subsequent block's input. The diagram shows a chain where each new owner uses their secret key to sign the transaction, and the public key (hashed address) of the previous owner is used to verify the signature, thus transferring ownership.]

**The current owner uses her secret key to sign a change of ownership message, while validators (i.e. nodes, miners) use their public key to verify that the signature is legitimate**

Dr Francesco Pierangeli
39698 Blockchain, Financial Applications and Cybersecurity
46

---

# 3. Consensus, mining and incentives

Dr Francesco Pierangeli
39698 Blockchain, Financial Applications and Cybersecurity
47

---

# Reaching consensus in decentralized systems

A distributed ledger needs **consensus among network participants** to reach high certainty about which transaction to keep or reject

A **consensus algorithm** should ensure the agreement is robust to different types of failures or attacks

**Nodes agree on the validity of all the transactions** on the ledger except for the most recent ones waiting to be included in the next block

**Miners include transactions in a new block** and append this to the consensus chain

[Image Description: A network diagram showing multiple interconnected nodes (represented as circles) forming a decentralized system. Two distinct nodes are labeled "Alice" and "Bob." A thought bubble originating from Alice points towards the network with the text "Pay Bob's Public key 10 BTC Signed by Alice's Secret key." This illustrates Alice broadcasting a transaction to the network, which then needs to reach consensus among the nodes.]

Dr Francesco Pierangeli
39698 Blockchain, Financial Applications and Cybersecurity
48

---

# Transaction broadcast

[Image Description: A swimlane diagram illustrating the process of a transaction broadcast in Bitcoin.
-   **Miner**: Top lane, receives broadcasted transactions over time.
-   **Bob**: Second lane.
    -   Performs `GenerateKey()`.
    -   `Share public key` with Alice.
-   **Alice**: Third lane.
    -   Performs `GenerateKey()`.
    -   Receives `public key` from Bob.
    -   `Prepare TX to public key; sign it with secret key`.
    -   `Broadcast signed TX` to the Bitcoin Network.
-   **Bitcoin Network**: Bottom lane, receives broadcasted transactions.
-   **Miner**: Verifies `signed Alice->Bob TX`.
-   **Alice**: Receives `coins`.
-   **Time**: Flows from left to right along the x-axis, showing the sequence of events.]

Dr Francesco Pierangeli
39698 Blockchain, Financial Applications and Cybersecurity
49

---

# Bitcoin mining

**Achieving consensus is done through a process called mining.** Mining consist of searching for a **nonce** (number only used once) whose value is adjusted (guessed) by miners until the hash of the block is less than or equal to a certain target set by the system

Miners must compute trillions of hashes per second to find the one that meets the difficulty target set by the protocol. A miner must **append the nonce** to the hash of the current header, re-hash the value, and compare this to the **target hash**. If the resulting hash value meets the requirements, **by presenting the right nonce miners prove that they have done the necessary amount of “work” to create the block**

Finding a nonce can only be done by **brute force**, performing costly calculation requiring computational resources. **Mining difficulty adjusts every 2,016 blocks (~2 weeks)** to ensure that more hashing power result in greater difficulty, less hashing power in lower difficulty and **a new block is found every 10 mins**

**Mining costs include hardware costs and operational costs**, such as electricity, labor, legal, security, and incidental expenses

Dr Francesco Pierangeli
39698 Blockchain, Financial Applications and Cybersecurity
50

---

# Mining in 6 steps

1)  New transactions are announced by users (along with TX fees) and included in the Bitcoin Mempool
2)  Miners assemble them into blocks (~2,500 transactions per block) hash them and form a new block header
3)  For the block to be valid, miners need to solve a conceptually simple but **computationally hard puzzle**
4)  It requires lots of energy to solve a puzzle but checking its correctness takes only milliseconds
5)  The winner broadcast the new block to the network including the nonce (representing "Proof-of-Work")
6)  Other nodes check the attributes of the block's transactions (i.e. inputs exceed outputs, signatures are valid etc.) and the block's header (a proper nonce, hash is valid)

**Miners collect rewards in newly minted BTCs** (coinbase transaction) paid by the system for their servise (validating transactions) + all the transaction fees they can get (also paid in BTC)

**Winning in mining is proportional to the hashing power possessed.** Small hash power implies infrequent rewards with huge variability forcing miners to coalesce into gigantic pools, **contrary to the distributed ethos underpinning Bitcoin's creation**

Dr Francesco Pierangeli
39698 Blockchain, Financial Applications and Cybersecurity
51

---

# Concentration in Mining

**Bitcoin hashrate distribution (2022-2025)**
**The top 10 miners account for 90%+ of mining capacity**

[Image Description: A pie chart showing the Bitcoin hashrate distribution among various mining pools and unknown entities from 2022-2025.
- The largest segment (purple) is "Unknown" at 26.595%.
- Followed by "AntPool" (dark purple) at 21.683%.
- "Foundry USA" (light blue) is at 16.133%.
- "ViaBTC" (blue) at 11.842%.
- "F2Pool" (cyan) at 11.646%.
- "Binance Pool" (green) at 3.247%.
- "Mara Pool" (yellow-green) at 2.876%.
- "SBI Crypto" (orange) at 1.545%.
- "Braiins Pool" (red-orange) at 1.525%.
- "BTC.com" (brown) at 0.988%.
A table next to the chart lists these miners/pools with their respective percentages and "Blocks Mined" (e.g., Unknown: 42524, AntPool: 34669, Foundry USA: 25795, ViaBTC: 18935, F2Pool: 18621, Binance Pool: 5191, Mara Pool: 4598, SBI Crypto: 2470, Braiins Pool: 2438, BTC.com: 1580).]

Source: blockchain.com

Dr Francesco Pierangeli
39698 Blockchain, Financial Applications and Cybersecurity
52

---

# Mining pools & geographical concentration

A **pool's manager** receives successful blocks, publishes them and distributes rewards among members.
**Safer to pool resources with others miners**

The emergence of pools results in the **centralization of the Bitcoin protocol**. Profits earned by miners is correlated with BTC exchange rate + amount of transaction fees

[Image Description: A simple block diagram illustrating a "Pool Manager" at the top. Below it, three downward-pointing arrows connect to three blocks labeled M1, M2, and M3, each representing individual miners. The double-headed arrows between the Pool Manager and each miner (M1, M2, M3) suggest a two-way communication or resource sharing, where the manager distributes tasks or coordinates efforts and receives results.]

**In 2021 mining was dominated by China** but a ban on mining in mid-2021 forced most miners to relocate.
Today, **global hashrate is concentrated in US (~40%), Kazakhstan (~15%), China (~10%), Canada and Russia (~5%)**

Dr Francesco Pierangeli
39698 Blockchain, Financial Applications and Cybersecurity
53

---

# Bitcoin price vs hash rate (2022-2024)

[Image Description: A line graph titled "Bitcoin price vs hash rate (2022-2024)".
-   The left y-axis represents "Bitcoin Price (USD) [LHS]" ranging from $0 to $100,000, shown by an orange line.
-   The right y-axis represents "Bitcoin Hash Rate TH/s [RHS]" ranging from 0 to 800,000,000, shown by a blue shaded area.
-   A green line represents "Bitcoin Hash Rate TH/s (30-Day Mean) [RHS]".
-   The x-axis spans from July 2022 to October 2024.
The chart shows that both Bitcoin price and hash rate have generally increased over this period. The hash rate (blue shaded area and green line) shows a consistent upward trend, indicating growing network security and mining activity. Bitcoin price (orange line) shows more volatility but also a significant overall increase, broadly correlating with the rising hash rate.]

Source: Fidelity Digital Assets Research

Dr Francesco Pierangeli
39698 Blockchain, Financial Applications and Cybersecurity
54

---

# How much does it cost to mine 1 Bitcoin around the world?

[Image Description: A world map displaying the estimated cost to mine 1 Bitcoin in different countries, denoted by varying shades of color and specific dollar values (e.g., Iceland $102.62K, USA $107.26K, China $50.98K, Russia $39.73K, Venezuela $244.75, etc.).
A legend indicates color gradients from "Least Expensive" (green, below $50K) to "Most Expensive" (dark red, over $200K).
The map shows significant variations, with some regions (e.g., South America, parts of Africa, Russia, China) having lower mining costs, while Western Europe and parts of North America tend to be more expensive.]

Source: nftevening.com

Dr Francesco Pierangeli
39698 Blockchain, Financial Applications and Cybersecurity
55

---

# How Much Electricity is Needed to Mine 1 Bitcoin?

[Image Description: An infographic illustrating the energy consumption for mining one Bitcoin in 2024.
-   A large Bitcoin 'B' logo is centrally placed.
-   Text above states: "The electricity used to mine a single Bitcoin in 2024".
-   A branch from the 'B' logo leads to multiple stylized house icons (61 homes), with text: "Could power approximately **61 U.S. homes for a year**".
-   Another branch from the 'B' logo leads to an illustration of a Tesla Model 3 car driving around a globe. Text below states: "Could make a Tesla Model 3 circle the Earth................more than **86 times**".
-   A large "2024'S POST-HALVING" text is visible below the car.
-   A curved arrow pointing around the globe has "86X" on it, reinforcing the Tesla comparison.
The infographic highlights the substantial energy footprint of Bitcoin mining.]

Source: nftevening.com

Dr Francesco Pierangeli
39698 Blockchain, Financial Applications and Cybersecurity
56

---

# Confirmation time

A transaction must be included in a block and added to the blockchain (**1 new block every 10 mins on avg**) regardless of computational power miners deploy

There may be several branches for some time, all eligible to become the **main chain**

As time elapses, one of the chains grows faster, and the **longest-chain-wins**. High certainty about a transaction should emerge within **60 minutes** after a block is mined (**6 confirmations**)

Similar to **clearing** in the in traditional financial terms

[Image Description: A line chart titled "Confirmation time" displaying "Minutes" on the y-axis (ranging from 0.00 to 20.00) and years on the x-axis (from 2013 to 2025). The chart shows a highly volatile line, representing the average transaction confirmation time over the years. The line fluctuates significantly, often staying below 10 minutes but occasionally spiking higher, especially around 2017-2018 and later periods, indicating varying network congestion or mining difficulty impacting confirmation speeds. A "Blockchain.com" logo is visible in the bottom right corner.]

Source: blockchain.com

Dr Francesco Pierangeli
39698 Blockchain, Financial Applications and Cybersecurity
57

---

# Coinbase transaction, halving and BTC unit

**Miners are rewarded with newly minted bitcoin.** Mining is an **exemption to the output and input system** as it creates new bitcoin payable to the miner as a reward

A **coinbase transaction** is the first transaction in each block containing the reward for the miner. This has no inputs as it creates outputs from nothing. This is how bitcoin's money supply is created

**Bitcoin mining decentralizes currency-issuance and clearing functions** of a central bank and replaces the need for ledger reconciliation operated by banks and other financial intermediaries

The protocol automatically **halves the rate at which new BTCs are created every 210,000 blocks (~4 years)** and caps the bitcoin supply to 21 millions. **Bitcoin is denominated in Satoshis (smallest unit), 1 BTC = 100 million Satoshis (SATS) or 1 SATS = 0.00000001 BTC**

[Image Description: A graphic illustrating the relationship between Satoshi and Bitcoin units.
-   On the left, a stylized icon resembling three vertical bars within a circle (often used to represent Satoshis).
-   Text next to it: "1 Satoshi = 0.00000001 ฿" and "100,000,000 Satoshi = 1.00000000 ฿".
-   On the right, a large stylized Bitcoin 'B' logo.
The graphic visually explains that Satoshi is the smallest denomination of Bitcoin.]

Dr Francesco Pierangeli
39698 Blockchain, Financial Applications and Cybersecurity
58

---

# Bitcoin monetary policy

**BTC inflation follows a predictable curve approaching 21M by 2140, no new bitcoin will be issued afterwards**

**Diminishing rate of issuance and fixed supply contribute to BTC being perceived as digital gold** (scarce asset). It is not clear if by then transaction fees will be sufficient to incentivize miners to create new blocks

[Image Description: A dual-axis line chart illustrating Bitcoin's monetary policy.
-   The left y-axis represents "BTC Supply" (0M to 22M), shown by a black line that steadily increases and then flattens, approaching 21M by 2041.
-   The right y-axis represents "BTC block subsidy" (0 to 50), shown by an orange step function that decreases over time.
-   The x-axis represents years from 2009 to 2041.
-   An embedded table lists the "Mining rewards" (halving events):
    -   Month: January, Year: 2009, Reward (BTC): 50
    -   Month: November, Year: 2012, Reward (BTC): 25
    -   Month: July, Year: 2016, Reward (BTC): 12.5
    -   Month: May, Year: 2020, Reward (BTC): 6.25
    -   Month: April, Year: 2024, Reward (BTC): 3.125
    -   Month: Exp. Mid, Year: 2028, Reward (BTC): 1.5625
The chart clearly shows the halving schedule and how the total Bitcoin supply approaches its cap.]

Source: Coindesk.com

Dr Francesco Pierangeli
39698 Blockchain, Financial Applications and Cybersecurity
59

---

# Full BTC block subsidy 2009-2140

| Block Height | Halving | Decimal (BTC) | Mined Supply (BTC)   | Mined Supply (%) | Date       |
| :----------- | :------ | :------------ | :------------------- | :--------------- | :--------- |
| 0            | 0       | 50.00000000   | 0                    | 0.00000000       | Jan 3, 2009 |
| 210,000      | 1       | 25.00000000   | 10,500,000.00000000  | 50.00000006      | Nov 28, 2012 |
| 420,000      | 2       | 12.50000000   | 15,750,000.00000000  | 75.00000008      | Jul 9, 2016 |
| 630,000      | 3       | 6.25000000    | 18,375,000.00000000  | 87.50000010      | May 11, 2020 |
| 840,000      | 4       | 3.12500000    | 19,687,500.00000000  | 93.75000010      | Apr 20, 2024 |
| 1,050,000    | 5       | 1.56250000    | 20,343,750.00000000  | 96.87500011      | 2028       |
| 1,260,000    | 6       | 0.78125000    | 20,671,875.00000000  | 98.43750011      | 2032       |
| 1,470,000    | 7       | 0.39062500    | 20,835,937.50000000  | 99.21875011      | 2036       |
| 1,680,000    | 8       | 0.19531250    | 20,917,968.75000000  | 99.60937511      | 2040       |
| 1,890,000    | 9       | 0.09765625    | 20,958,984.37500000  | 99.80468761      | 2044       |
| 2,100,000    | 10      | 0.04882812    | 20,979,492.18750000  | 99.90234386      | 2048       |
| 2,310,000    | 11      | 0.02441406    | 20,989,746.09270000  | 99.95117198      | 2052       |
| 2,520,000    | 12      | 0.01220703    | 20,994,873.04530000  | 99.97558604      | 2056       |
| 2,730,000    | 13      | 0.00610351    | 20,997,436.52160000  | 99.98779307      | 2060       |
| 2,940,000    | 14      | 0.00305175    | 20,998,718.25870000  | 99.99389658      | 2064       |
| 3,150,000    | 15      | 0.00152587    | 20,999,359.12620000  | 99.99694833      | 2068       |
| 3,360,000    | 16      | 0.00076293    | 20,999,679.55890000  | 99.99847420      | 2072       |
| 3,570,000    | 17      | 0.00038146    | 20,999,839.77420000  | 99.99923713      | 2076       |
| 3,780,000    | 18      | 0.00019073    | 20,999,919.88080000  | 99.99961859      | 2080       |
| 3,990,000    | 19      | 0.00009536    | 20,999,959.93410000  | 99.99980993      | 2084       |
| 4,200,000    | 20      | 0.00004768    | 20,999,979.95970000  | 99.99990468      | 2088       |
| 4,410,000    | 21      | 0.00002384    | 20,999,989.97250000  | 99.99995236      | 2092       |
| 4,620,000    | 22      | 0.00001192    | 20,999,994.97890000  | 99.99997610      | 2096       |
| 4,830,000    | 23      | 0.00000596    | 20,999,997.48210000  | 99.99998812      | 2100       |
| 5,040,000    | 24      | 0.00000298    | 20,999,998.73370000  | 99.99999408      | 2104       |
| 5,250,000    | 25      | 0.00000149    | 20,999,999.35950000  | 99.99999706      | 2108       |
| 5,460,000    | 26      | 0.00000074    | 20,999,999.67240000  | 99.99999855      | 2112       |
| 5,670,000    | 27      | 0.00000037    | 20,999,999.82780000  | 99.99999929      | 2116       |
| 5,880,000    | 28      | 0.00000018    | 20,999,999.90550000  | 99.99999966      | 2120       |
| 6,090,000    | 29      | 0.00000009    | 20,999,999.94300000  | 99.99999983      | 2124       |
| 6,300,000    | 30      | 0.00000004    | 20,999,999.96220000  | 99.99999993      | 2128       |
| 6,510,000    | 31      | 0.00000002    | 20,999,999.97060000  | 99.99999997      | 2132       |
| 6,720,000    | 32      | 0.00000001    | 20,999,999.97480000  | 99.99999999      | 2136       |
| 6,930,000    | 33      | 0.00000000    | 20,999,999.97690000  | 100.00000000     | 2140       |

**Jan '09 - Nov ‘12:**
**50 BTC** per block

**Nov '12 - Jul ‘16:**
**25 BTC** per block

**Jul '16 - May'20:**
**12.5 BTC** per block

**May ‘20 - Apr'24:**
**6.25 BTC** per block

**Apr’24 - 2028:**
**3.125 BTC** per block

Source: Binance Research, bitcoin.stackexchange.com

Dr Francesco Pierangeli
39698 Blockchain, Financial Applications and Cybersecurity
60

---

# Halving & BTC price

**The rate at which new BTC are produced declines over time.**
**If demand stays the same, price should increase but halving does not imply an imminent price increase**

**First halving**: Price rises shortly after
**Second halving**: Price dropped by 10% the same day, recovering later
**Third halving**: Initially flat later increased by more than 55%
**Fourth Halving**: Stable at first, surged by over 70% in the following months

|                      | Price range:           |
| :------------------- | :--------------------- |
| 1st Halving (Blue): Nov 28 2012   | $ 12.22 ~ 650          |
| 2nd Halving (Turquoise): Jul 09 2016  | $ 650 ~ 8,570          |
| 3rd Halving (Magenta): May 11 2020  | $ 8,570 ~ 63,850         |
| 4th Halving (Orange): Apr 20 2024   | $ 63,850 ~ now         |

[Image Description: A multi-line chart illustrating Bitcoin price performance across different halving cycles.
-   The x-axis represents "Days after Halving" (0 to 1400).
-   The y-axis represents Bitcoin price, on a logarithmic scale, from $20K to $10M.
-   Four distinct colored lines show the price trajectory after each halving:
    -   **Blue line**: 2012-2016 cycle (First Halving).
    -   **Turquoise line**: 2016-2020 cycle (Second Halving).
    -   **Magenta line**: 2020-2024 cycle (Third Halving).
    -   **Orange line**: 2024-2028 cycle (Fourth Halving).
Each line shows an initial period of volatility or relative flatness, often followed by a significant price increase during its respective cycle. The chart visually compares how price responds to supply shock events.]

Source: Bitcoincounterflow.com

Dr Francesco Pierangeli
39698 Blockchain, Financial Applications and Cybersecurity
61

---

# BTC price cycles (2010-2024)

[Image Description: A line graph depicting Bitcoin price cycles from 2010 to 2024, with price on a logarithmic y-axis ($0.01 to $100,000) and years on the x-axis.
The chart highlights four distinct bull and bear cycles:
-   **First cycle**: An increase of **592x** followed by a **-93%** drop.
-   **Second cycle**: An increase of **555x** followed by an **-84%** drop.
-   **Third cycle**: An increase of **104x** followed by an **-83%** drop.
-   **Fourth cycle**: An increase of **21x** followed by a **-77%** drop.
These cycles demonstrate periods of explosive growth ("x" factors) followed by significant corrections ("-%" drops).
A table in the bottom right corner shows:
-   **Cumulative Return**: 807,000x
-   **Total Length**: 169 months
The chart illustrates the historical volatility and cyclical nature of Bitcoin's price.]

Source: Blackrock

Dr Francesco Pierangeli
39698 Blockchain, Financial Applications and Cybersecurity
62

---

# Predicting BTC price

[Image Description: A humorous graphic suggesting a correlation between McDonald's McRib sandwich and Bitcoin price.
-   **Left side**: A news headline featuring a McDonald's McRib sandwich: "MCDONALDS ANNOUNCES THE RETURN OF THE MCRIB - WHICH IS THE MOST BULLISH SIGNAL TO BUY BITCOIN".
-   **Right side**: A line chart showing Bitcoin's "Volume (SMA)" from 2018 to 2024, with price values on the y-axis (0.0 to 120,000.0). Small images of McRib sandwiches are overlaid on the chart at points where the Bitcoin price tends to reach local peaks, humorously implying that the return of the McRib signals Bitcoin price rallies (e.g., McRibs appear around price points like 105,171.9, 93,370.9, 60,000.0, 40,000.0, and 20,000.0).]

Dr Francesco Pierangeli
39698 Blockchain, Financial Applications and Cybersecurity
63

---

# Block 600.000

The miner(s) of this block earned **12.5 BTC** and **~0.037 BTC reward paid as fees** of the **1925 transactions** included in the block. The reward was sent to address: 3KF9nXowQ4asSGxRRzeiTpDjMuwM2nypAN. A total of **3,397 BTC (~$133M)** were sent in the block with the avg transaction being **~1.7 BTC (~$69k)**

|                               |                                                                  |                 |                   |
| :---------------------------- | :--------------------------------------------------------------- | :-------------- | :---------------- |
| **Hash**                      | **00000000000000000007316856900e76b4f7a9139cfbfba89842c8d196cd5f91** | **Version**     | 0x20000000        |
| **Confirmations**             | 125,019                                                          | **Bits**        | 387,294,044       |
| **Timestamp**                 | 2019-10-19 02:04                                                 | **Weight**      | 2,848,472 WU      |
| **Height**                    | 600000                                                           | **Size**        | 870,371 bytes     |
| **Miner**                     | Unknown                                                          | **Nonce**       | **1,066,642,855** |
| **Number of Transactions**    | 1,925                                                            | **Transaction Volume** | 3397.99010258 BTC |
| **Difficulty**                | 13,008,091,666,971.90                                            | **Block Reward** | 12.50000000 BTC   |
| **Merkle root**               | **66b7c4a1926b41ceb2e617ddae0067e7bfea42db502017fde5b695a50384ed26** | **Fee Reward**  | 0.03764047 BTC    |

Source: <https://www.blockchain.com/explorer>

Dr Francesco Pierangeli
39698 Blockchain, Financial Applications and Cybersecurity
64

---

# Block 600,000 as a blockchain member

[Image Description: A diagram illustrating Block #600,000's position within the Bitcoin blockchain, showing its connections to the previous and next blocks.
-   **Previous Block (#599,999)**: Connected to Block #600,000. It has an associated hash `ca13ce7f21619f73fb5a062696ec06a4427c6ad9e523e7bc1cf5287c137ddcea` and a nonce `687,352,075`.
-   **Block #600,000**:
    -   **Hash previous block (#599,999)**: `00000000000000000003ecd827f336c6971f6f77a0b9fba362398dd867975645`.
    -   **Merkle root**: `66b7c4a1926b41ceb2e617ddae0067e7bfea42db502017fde5b695a50384ed26`.
    -   **Nonce**: `1,066,642,855`.
-   **Next Block (#600,001)**: Connected from Block #600,000. It has an associated hash `00000000000000000007316856900e76b4f7a9139cfbfba89842c8d196cd5f91` and a nonce `224,996,688`.
The diagram explicitly shows how each block's header includes the hash of the previous block, ensuring the chronological and immutable chain.]

Dr Francesco Pierangeli
39698 Blockchain, Financial Applications and Cybersecurity
65

---

# External (between blocks) & Internal (within blocks) hash chains

[Image Description: A diagram illustrating the external (between blocks) and internal (within blocks) hash chains in Bitcoin.
**External Chain (Top):**
-   Shows three consecutive block headers: `Blockn-1`, `Blockn`, and `Blockn+1`.
-   Each block header contains a "Hash" of the previous block, a "Merkle Root" (representing transactions within the block), and a "Nonce."
-   `Hashn-2` links to `Blockn-1` (`Hashn-1 Rootn-1 Noncen-1`).
-   `Hashn-1` links to `Blockn` (`Hashn Rootn Noncen`).
-   `Hashn` links to `Blockn+1` (`Hashn+1 Rootn+1 Noncen+1`).
This forms the main blockchain, where each block's header hash depends on the previous block's hash.
**Internal Chain (Bottom - for Blockn):**
-   Below `Blockn`, there is a cloud-like structure representing "TXs in Blockn."
-   Within this cloud, individual "TX" (transaction) boxes are shown.
-   These transactions are hashed repeatedly (`Hash` boxes) in a tree-like structure, eventually leading up to the "Merkle Rootn" in the `Blockn` header.
This demonstrates how transactions are cryptographically linked and summarized within a block, and how blocks are linked to form the entire chain.]

Dr Francesco Pierangeli
39698 Blockchain, Financial Applications and Cybersecurity
66

---

# Bitcoin scalability

**Bitcoin is slow compared to traditional payment systems:**
the number of confirmed transactions per day is around 400k vs 170+ million processed by Visa (4-7 vs 1,700-2,000 transactions per second)

[Image Description: Two line charts illustrating Bitcoin's scalability limitations.
**Left Chart (Transactions):**
-   Displays "Transactions" (confirmed transactions per day) on the y-axis (from 0.00 to 800.0K) against years on the x-axis (from 2010 to 2025).
-   The line shows a general upward trend with significant spikes, reaching around 400.0K transactions per day in recent years.
**Right Chart (Transactions Per Second):**
-   Displays "Transactions Per Second" on the y-axis (from 1.00 to 10.00) against years on the x-axis (from 2017 to 2025).
-   The line shows spikes up to around 8-9 transactions per second, but often hovers in the 3-7 range.
Both charts highlight that while Bitcoin handles a substantial number of transactions, its transaction processing speed per second is relatively low compared to traditional financial systems. Both charts feature a "Blockchain.com" logo.]

Dr Francesco Pierangeli
39698 Blockchain, Financial Applications and Cybersecurity
67

---

# Bitcoin Lighting Network (payment channel)

**Bob and Alice deposit an agreed amount into a shared wallet** (must be signed by both). They can **trade within the channel without broadcasting every transaction**. Once the channel is closed, the final balance is sent to the blockchain

Launched in 2018, **the Lightning Network aims to solves Bitcoin's slowness (may scale up to 1 million TPS) and high transaction fees**. Strike, a payment provider leveraging the Lightning Network, raised $80M in Sep 2022

[Image Description: Two diagrams comparing transaction methods, illustrating the problem Bitcoin's Lightning Network aims to solve.
**Left Diagram: Transfer via BTC Network (On-chain)**
1.  `(0)` Bob transfers 1 BTC to Alice (represented by separate icons for Bob and Alice).
2.  `(1)` "send transaction to BTC network."
3.  `(2)` "transaction confirmed" in "Bitcoin Blockchain."
This shows a direct, on-chain transaction that requires confirmation on the main blockchain.
**Right Diagram: Transfer via Lightning Network (Off-chain)**
1.  `(1)` Bob and Alice initiate a `deposit` into a shared channel.
2.  `(2)` Alice makes a `trade` (e.g., sends BTC to Bob) and it's confirmed off-chain. This step can be repeated multiple times.
3.  `(3)` Bob makes a `trade` back to Alice.
4.  `(4)` The channel `close` is initiated by Alice.
5.  `(5)` Only the final `send for confirmation` transaction (net settlement) is recorded on the "Bitcoin Blockchain."
This illustrates that within a Lightning Network channel, multiple transactions can occur off-chain quickly, with only the opening and closing states being settled on the main Bitcoin blockchain, thus improving speed and reducing fees.]

Source: Hua Li

Dr Francesco Pierangeli
39698 Blockchain, Financial Applications and Cybersecurity
68

---

# Bitcoin Wealth Distribution (2025)

**Bitinfo tracked 60 million bitcoin addresses. The number of addresses with balances between 100,000 and 1,000,000 is only four. Satoshi Nakamoto is thought to own around 1.1 million BTC, minted in 2009, worth ~$110 billion today. Satoshi's fortune remains untouched**

**Distribution of Bitcoin Address**

| Balance, BTC             | Addresses  | % Addresses (Total) | BTC           | USD                | % BTC (Total) |
| :----------------------- | :--------- | :------------------ | :------------ | :----------------- | :------------ |
| (0 - 0.00001)            | 6202588    | 11.38% (100%)       | 35.62 BTC     | $3,434,053         | 0% (100%)     |
| [0.00001 - 0.0001)       | 11284815   | 20.7% (88.62%)      | 476.62 BTC    | $45,951,493        | 0% (100%)     |
| [0.0001 - 0.001)         | 13188616   | 24.19% (67.93%)     | 4,990 BTC     | $481,139,056       | 0.03% (100%)  |
| [0.001 - 0.01)           | 11494488   | 21.08% (43.74%)     | 42,369 BTC    | $4,084,879,935     | 0.21% (99.97%)|
| [0.01 - 0.1)             | 7890764    | 14.47% (22.66%)     | 267,160 BTC   | $25,757,430,099    | 1.35% (99.76%)|
| [0.1 - 1)                | 3471513    | 6.37% (8.19%)       | 1,071,459 BTC | $103,301,436,224   | 5.41% (98.41%)|
| [1 - 10)                 | 839521     | 1.54% (1.82%)       | 2,084,068 BTC | $200,929,104,808   | 10.52% (93%)  |
| [10 - 100)               | 134471     | 0.25% (0.28%)       | 4,325,455 BTC | $417,025,578,907   | 21.82% (82.49%)|
| [100 - 1,000)            | 15965      | 0.03% (0.03%)       | 4,593,813 BTC | $442,898,575,435   | 23.18% (60.66%)|
| [1,000 - 10,000)         | 1942       | 0% (0%)             | 4,505,622 BTC | $434,395,900,882   | 22.73% (37.48%)|
| [10,000 - 100,000)       | 91         | 0% (0%)             | 2,275,697 BTC | $219,404,443,185   | 11.48% (14.75%)|
| [100,000 - 1,000,000)    | 4          | 0% (0%)             | 647,734 BTC   | $62,449,343,871    | 3.27% (3.27%) |

98% have a balance of less than 1 BTC

2037 addresses hold 37.5% of all BTCs in circulation

Source: bitinfocharts.com

Dr Francesco Pierangeli
39698 Blockchain, Financial Applications and Cybersecurity
69

---

# Largest bitcoin holders: companies & governments (2026)

[Image Description: A page showing a table listing the largest Bitcoin holders (companies and governments) and a treemap visualizing their holdings.
**Table (Left):** "BITCOINTREASURIESNET" lists the top 20 Bitcoin holders by their name, BTC quantity, and USD value.
-   **Strategy MSTR**: 712,647 BTC ($59,075M)
-   **MARA Holdings, Inc.** : 53,250 BTC ($4,414M)
-   **Twenty One Capital**: 43,514 BTC ($3,607M)
-   **Metaplanet Inc.** : 35,102 BTC ($2,910M)
-   ... and so on for 20 entries.
**Treemap (Right):** Visualizes the Bitcoin holdings categorized into "Public Companies," "ETFs & Funds," "Government Entities," "Private Companies," and "DeFi."
-   **ETFs & Funds** (green section) is the largest, dominated by "iShares Bitcoin Trust" (779,727 BTC) and "Fidelity Wise Origin Bitcoin Fund" (201,815 BTC), also includes "Grayscale Bitcoin Trust" (167,683 BTC) and others.
-   **Public Companies** (yellow section) is the second largest, led by "Strategy" (712,647 BTC).
-   **Government Entities** (blue section) includes "United States" (328,372 BTC) and "China" (190,000 BTC), among others.
-   **Private Companies** (brown section) includes "Block.one" (164,000 BTC) and "Tether Holdings" (96,370 BTC).
-   **DeFi** (light green section) includes "Wrapped BTC" (125,330 BTC) and "cbBTC" (76,429 BTC).
The treemap provides a visual overview of Bitcoin's ownership concentration among major institutional and governmental entities.]

Dr Francesco Pierangeli
39698 Blockchain, Financial Applications and Cybersecurity
70

---

# Bitcoin Forks and the blocksize “war”

If **all nodes (including mining nodes) cannot agree on one version of the chain some may decide to part away, referred to as fork**

**Two distinct versions of the blockchain emerge**, even though both versions **share the same history until the time of the split**

Bitcoin protocol underwent numerous **hard forks**, including Bitcoin SV (Satoshi Vision), Bitcoin Cash and Bitcoin Gold

In Bitcoin Cash and later Bitcoin SV miners wanted to **increase the block's size to improve throughput** (number of transactions into a single block) by **increasing the size of the block.** The community opposed the increase due to concerns about **centralization**

Bitcoin Gold proposed a change to the mining algorithm to allow mining on specialized equipment not to be faster than mining done on standard computer systems **“making bitcoin decentralized again"**

[Image Description: A timeline diagram showing the history of Bitcoin and its major hard forks, illustrating the "blocksize war" and other changes.
-   **Bitcoin (B)** starts on `03/01/2009`.
-   A key initial event is "Blocks size increased from 1 to 4 MB."
-   **Bitcoin Cash (BCH)** forks on `2017-08-01` with "User Activated Hard Fork Block Size Limit to 8 MB." Later events for BCH include "DAA Change (hard fork)", "Monolith (hard fork) 32MB limit, old opcodes", "Magnetic Anomaly (hard fork)", "Great Wall (hard fork)", and "Graviton (hard fork)".
-   **Bitcoin (BTC)**, the main chain, also undergoes "SegWit (soft fork)" on `2017-08-24`, which is labeled "Bitcoin SegWit".
-   **Bitcoin Gold (BTG)** forks on `2017-10-24` with "Bitcoin Gold Snapshot," and a subsequent "Equihash-BTG (hard fork)" on `2018-07-03`.
-   **Bitcoin SV (BSV)** forks from Bitcoin Cash on `2018-11-15` ("Satoshi Vision (hard fork) 128 MB limit, old opcodes").
-   Other forks like "Bitcoin Clashic (+)" and "Quasar (hard fork) 512MB limit" are also shown.
The diagram visually represents the divergence of different Bitcoin implementations over time due to disagreements on protocol changes.]

Dr Francesco Pierangeli
39698 Blockchain, Financial Applications and Cybersecurity
71

---

# Summary

Bitcoin took the world by storm. **Its protocol had survived for more than a decade as it cleverly combines cryptographic primitives, economics and game theory**

**The Bitcoin network has demonstrated to be robust to malicious interference.** Despite the original promises, **Bitcoin is still highly centralized in its implementation and mining**

**BTC ownership is concentrated**, no more democratic than the real world it wishes to improve. Giving the hype around cryptocurrencies, **it is crucial to analyze Bitcoin's merits and weaknesses with scientific reasoning**

Dr Francesco Pierangeli
39698 Blockchain, Financial Applications and Cybersecurity
72