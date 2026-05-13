# 39698 Blockchain, Financial Applications and Cybersecurity

## Cybersecurity and Key Management

Dr Francesco Pierangeli
f.pierangeli@bham.ac.uk
Birmingham Business School

[Image Description: A white background with a dark blue banner at the top containing the course title "39698 Blockchain, Financial Applications and Cybersecurity". Below the banner, centered on the page, is the main title "Cybersecurity and Key Management". Further down, the author's name, email, and institution are listed. In the bottom right corner, there is a faint, abstract network diagram composed of red, blue, and grey dots connected by thin lines, suggesting interconnectedness.]

---

## Overview

1.  Architecture of a cryptocurrency wallet
2.  Key derivation: Non-deterministic, deterministic & hierarchical deterministic
3.  Custody & transaction approval workflow

---

## 1. Architecture of a cryptocurrency wallet

---

## A selection of large crypto hacks

[Image Description: A bar chart titled "A selection of large crypto hacks" showing the monetary value of various crypto hacks as of 21 February 2025. The bars are sorted in descending order by value.
- Bybit (Feb 2025): $1,460M (dark grey bar)
- PolyNetwork (Aug 2021): $611M (teal bar)
- BSC Token Hub (Oct 2022): $569M (teal bar)
- Ronin Network (March 2022): $540M (teal bar)
- Coincheck (Jan 2018): $532M (teal bar)
- FTX (Nov 2022): $482M (teal bar)
- Mt Gox (Feb 2014): $470M (teal bar)
- Wormhole (Feb 2022): $325M (teal bar)
- DMM (May 2024): $308M (teal bar)
- PlayDapp (Feb 2024): $290M (teal bar)
A note at the bottom states: "As of 21 February 2025. Value of crypto at the time of theft."]

---

## A cryptocurrency (digital) wallet

A wallet is an application that serves as user interface for crypto holders. It allows users to access funds, sign transactions, and track balances

Designed to interact with blockchain networks and their dapps, enabling users to manage their digital assets. Technically, it maps to a set of secret keys and their corresponding public keys

The security model of distributed ledgers relies on the **capacity to prove ownership** via **digital signature algorithm** using the **public-private key infrastructure** (i.e. asymmetric cryptography)

**Key management is critical:** without private key, an instruction cannot be signed. If the private key is stolen, any instruction may be instantly authorized by the thief

---

## Generic architecture of a cryptocurrency wallet

The architecture of a crypto wallet generally involves four components:
A keystore, A wallet application, An indexer, A network node

[Image Description: A diagram illustrating the generic architecture of a cryptocurrency wallet.
- A "Wallet App" is shown on a laptop, connected to a human figure representing the user, and to a "Key store" (a cube).
- The "Wallet App" is also connected to an "Indexer" (a cube).
- The "Indexer" is connected to "Balance Transactions" (a cylinder database).
- The "Indexer" is also connected to a "Network node" (a cube).
- The "Network node" is connected to a "Peer-to-Peer network" (an irregularly shaped cloud with multiple interconnected nodes/circles inside).
- The "Network node" is also connected to a database (cylinder) with interconnected nodes/circles inside, similar to the P2P network, presumably storing blockchain data.]

Indexing, wallet and key management services may be outsourced to external, specialized components

---

## Network Node & Indexer

A **node tracks the state of the blockchain**, maintains a copy of part or the whole ledger and acts as a relay for transaction broadcasts. Nodes are used to communicate with the peer-to-peer network and validate consensus rules (e.g. transactions + filtering out inconsistent requests = **system integrity**)

An **indexer tracks wallets and maintains a consolidated view over their respective balances**, it also maintains the information required for transaction building (e.g. **unspent transaction output** for Bitcoin-like protocols or the **latest nonce** for Ethereum-like tokens)

An indexer take a raw transaction and transform it into a structured format which is readable and query-able by nodes. The indexer fetches raw data from the node, then stores it in the database in an efficient way to provide access to the blockchain data (e.g. TzIndex for the Tezos blockchain)

---

## Indexing blockchain transactions

Transactions related to a particular wallet are spread across **multiple blocks**, mixed with transactions of other wallets. An indexer reorganizes them into a curated list

Crucial component, if indexer is **compromised, it may provide inaccurate transactions**

A wallet relies on **multiple independent indexers** to cross-validate information

[Image Description: A diagram illustrating the indexing of blockchain transactions.
- An "Indexer" cube is shown, connected to a "Network node" cube.
- The "Network node" is connected to a "Blockchain data" cylinder database, which contains multiple transaction blocks (tx1, tx2, tx3, tx4, txx, DK, tx) interconnected.
- The "Indexer" is connected to an "Indexed transactions" cylinder database.
- A box labeled "Transactions of wallet X" lists transactions: tx1, tx2, tx3, tx4.
- Arrows indicate that data flows from the "Network node" to the "Blockchain data" and from the "Network node" to the "Indexer". The "Indexer" processes data and stores it in "Indexed transactions", which correlates with the "Transactions of wallet X" list. The overall flow shows how an indexer pulls transactions from the raw blockchain data and organizes them for a specific wallet.]

---

## A wallet app

A **wallet app** represents the **user interface** (webpage, desktop/mobile app or an API) between the wallet owner and an indexer proxying for a node

The wallet exposes the balance, transaction history and transaction status providing the tools for transaction creation, authorization and broadcast (via signature). From a programmer's perspective, **crypto wallets store and manage a user's keys**

Wallets do not contain cryptocurrencies but only the keys to access them. Tokens are only recorded in their native blockchains (e.g. ETH on the Ethereum network) in the form of transaction outputs

---

## The modern crypto wallet landscape

**Crypto-native wallets:** Tools to interact with blockchains directly, now expanding into integrated products like Uniswap or Metamask

**Centralized exchanges (CEX) wallets:** CEX like Binance or Coinbase offer both self-custodial wallets alongside their exchange functionality for seamless on-chain access

**Fintech-to-crypto wallets:** Traditional fintech companies provide basic crypto wallet services, primarily for investing, custody, deposits and trading

[Image Description: A graphic illustrating three categories of crypto wallets: "Crypto Native," "CEX Hybrid," and "Fintech-to-Crypto."
- **Crypto Native:** Shows logos for Metamask and Uniswap.
- **CEX Hybrid:** Shows logos for Binance and Bybit.
- **Fintech-to-Crypto:** Shows logos for Revolut and Grab.
The source is cited as Binance Research.]

---

## The modern crypto wallet landscape

**Messaging-to-crypto wallets:** Platforms like Telegram and LINE integrate blockchain wallets into their messaging apps, supporting their respective blockchains

**In-app/in-device wallets:** Devices like Solana's Seeker smartphone and SuiPlay gaming console include built-in wallets

**Hardware wallets:** Highly secure but underutilised, with only 2% of users adopting them, as most prefer convenience over maximum security

[Image Description: A graphic illustrating three more categories of crypto wallets: "Messaging-to-crypto," "In-device/In-app," and "Hardware."
- **Messaging-to-crypto:** Shows logos for LINE and Telegram.
- **In-device/In-app:** Shows logos for Mobile (generic smartphone icon), SuiPlay (gaming console logo), and Solana (Solana logo).
- **Hardware:** Shows logos for Ledger, Trezor, and a generic padlock icon. There are also images of specific hardware wallets like Ledger Flex, Ledger Stax, Trezor Safe 7, and the Solana Mobile Seeker.
The source is cited as Binance Research.]

---

## Most Popular Wallets by Country (US, China, India, Brazil)

[Image Description: Four pie charts showing the most popular cryptocurrency wallets by country for US, China, India, and Brazil. Each chart includes a legend indicating "All", "Metamask", "OKX", "Trust", "Coinbase", "Bitget", and "Other".

**Top Left (US):**
- Metamask: 60.6%
- OKX: 15.5%
- Trust: 12.1%
- Coinbase: 7.1%
- Other: 4.7% (implied)

**Top Right (China):**
- Metamask: 87.1%
- OKX: 9.0%
- Other: 3.9% (implied)

**Bottom Left (India):**
- Metamask: 63.6%
- OKX: 13.1%
- Trust: 11.4%
- Bitget: 8.2%
- Other: 3.7% (implied)

**Bottom Right (Brazil):**
- Metamask: 71.4%
- OKX: 15.5%
- Trust: 8.5%
- Other: 4.6% (implied)

The overall impression is that Metamask is overwhelmingly the most popular wallet in these regions.
Source: Dune 2025]

---

## Key storage & generation

A **Keystore protects the secret key(s)** core security component of a public key infrastructure. Keys can be **stored on a dedicated device** offering cryptographic features (e.g. **hardware wallet**)

**Key generation**: private keys need to be generated from a good **entropy source** so that they cannot be guessed or brute forced. A **32-bit key offers around 4.3 billion combinations**, guessing the private key is 30 times less probable than winning the lottery but **probability of a collision may increase over time**

Most cryptocurrencies rely on **keys 256 bits long**. Thus, the private key space has 2<sup>256</sup> or ~10<sup>77</sup> combinations (the number of atoms in the visible universe is estimated at 10<sup>80</sup>). Guessing a secret key is like picking a specific atom in the universe, no need to test for pre-existence of a key after generation

---

## Brain wallet

A **brain wallet** is an old-style wallet whose **keys are derived from a passphrase**. The passphrase may be anything from a single word, a sentence or a series of symbols

A passphrase is converted into a **private key via hashing** (e.g. SHA256). That private key is then used to compute the **public key** using a key derivation algorithm (i.e. in Elliptic Curve Cryptography *pk = sk x G*) and derive the cryptocurrency address

**Pros:** Access the wallet from any location in the world, only requirement is to remember the passphrase and have access to the internet. No need for backup or physical security devices, no written record

**Cons:** If the legitime owner forgets the passphrase, funds are lost forever. Attackers can use dictionary attacks to break in and steal funds, scaling the system to test billions of combinations in parallel

[Image Description: A diagram illustrating the Brain Wallet key derivation process.
- **Brain seed / Passphrase:** Labeled "I LIKE PIZZA" as an example input.
- This input goes into a "Hashing (SHA256, showed in HEX)" component.
- The output of hashing is a "Private key" (a long hexadecimal string: `23b102b7a97fcf15a0b6e819d2a90ed0d16278dfba359e04d9153a06ec0637fc`).
- Next to the "Private key" is a numerical representation of a private key (`0010001110110001000000101011011110101001011111111100111100010101`, etc.).
- Below the Hashing component, there's a "Check number is valid (e.g. smaller than 10^77)" step.
- The "Private key" goes through a "Key derivation algorithm (ECC, using SECP256k1 curve)" to produce a "Public Key".
- The "Public Key" is shown in two forms: "Uncompressed" (`e23871ecee3618bedcc1186d62ff5617c57de70009f2695ed13d882bfe74d68b`) and "Compressed" (`3d9f093d94378f32244ae25a1362c81492a78bd807a74a8313f29bd61035f112`).]

---

## Brain wallet

**Convert a Public Key into a common Bitcoin Address (Pay-to-Public-Key Hash, P2PKH)**
*   Hash public key using SHA-256 then RIPEMD-160 for security
*   Add Network Prefix (Mainnet 0x00) and take the first 4 bytes (32 bits) as a checksum
*   Append the checksum to the extended Public Key Hash and use Base58Check to get Bitcoin address

**Convert Private Key into Wallet Import Format (WIF) that Bitcoin wallets can import:**
*   Add prefix 0x80 for Mainnet and append the private key
*   Compute double SHA-256 and take the first 4 bytes (32 bits) as a checksum
*   Append checksum to the private key and convert to **Base58Check** encoding

I LIKE PIZZA Public Key
e23871ecee3618bedcc1186d62ff5617c57de70009f2695ed13d882bfe74d68b
3d9f093d94378f32244ae25a1362c81492a78bd807a74a8313f29bd61035f112

| Item               | Prefix (Hex) | Example Base58Check                |
| :----------------- | :----------- | :--------------------------------- |
| P2PKH Address      | 0x00         | 1A3JZqLnR9Bk5NYVHV2UuZphc5cLDu6m8H |
| Private Key (WIF) | 0x80         | 5J61Gi3WpKvpnvgMGGiuV9ZWYdnp9m4jGXQn8pZ9NzMuGib7QRg |

I LIKE PIZZA Private Key
23b102b7a97fcf15a0b6e819d2a90ed0d16278dfba359e04d9153a06ec0637fc

---

## Wallets compromised by dictionary attacks

**Dictionary attacks:** An attempt to gain illicit access to a computer system by using a very large set of words to generate potential passwords

| Dictionary Source    | # Wallets | # Non-Empty | Total BTC |
| :------------------- | :-------- | :---------- | :-------- |
| Urban Dictionary     | 296       | 3           | 561.95    |
| Two Words            | 13        | 3           | 0.79      |
| Eng/Slang Urban Dict. | 63        | 14          | 0.90      |
| Eng. Wikipedia       | 250       | 0           | 38        |
| WikiQuotes           | 35        | 0           | 60.96     |
| Phrases              | 283       | 0           | 578.69    |
| xkcd                 | 90        | 3           | 97.66     |
| Lyrics               | 329       | 4           | 230.45    |
| Blockchain.info tags | 112       | 0           | 577.93    |
| Rootkit              | 123       | 2           | 4.50      |
| MySpace              | 59        | 0           | 1.14      |
| RockYou              | 415       | 3           | 113.82    |
| LinkedIn             | 213       | 0           | 10.11     |
| LEET MRL             | 3         | 0           | 0.01      |
| Prince MRL           | 295       | 4           | 88.93     |
| CrackStation         | 640       | 3           | 396.09    |
| Naxxatoe             | 388       | 0           | 41.56     |
| Skull Security       | 414       | 3           | 71.73     |
| Uniqpass             | 490       | 3           | 134.95    |

---

## In search of entropy (randomness)

Using a passphrase which rely on a simple random number generator is risky. The input to generate **private keys should be cryptographically secure**, coming from a source of sufficient **entropy** (e.g. microscopic phenomena that generate random noise)

Best practice include noise coming from a **beam splitter**: by shooting photons through a semitransparent mirror, one can measure reflection and transmission occurrences, obtaining a stream of random binary outcomes to form a 256-bit number

[Image Description: A diagram illustrating a beam splitter generating random binary outcomes.
- An "LED or Laser" emits light towards a central cube labeled "Beam splitter."
- The beam splitter is drawn with dashed lines indicating partial reflection and partial transmission.
- One output path goes horizontally to "D1 '1'", representing a "1" bit.
- Another output path goes vertically downwards to "D2 '0'", representing a "0" bit.
This setup demonstrates how physical phenomena (photon behavior at a beam splitter) can be used as a source of true randomness (entropy) for cryptographic keys.]

---

## Blockchain.com security flaw (formerly Blockchain.info)

**Blockchain.com wallets were used for 25-30% of all bitcoin transactions between 2012 and 2020.** In 2015, it was subjected to a security flaw. Users would go on the website to create their BTC wallet by typing in a passphrase which would generate a secret key based on the passphrase + some entropy sources from Random.org which aggregates randomness from atmospheric noise

When Random.org switched to HTTPS, the Blockchain.com Android app malfunctioned, **generating the same private key for Android users.** This flaw caused multiple users' BTC to be sent to a single address, who received more than 47 BTC because of the flaw (~ $500k at the time)

The Bitcoin protocol encourages **multi-key paradigm** (i.e. no address reuse) as best practice: addresses and their corresponding secret keys should be used only once, privacy is improved by making clustering analysis harder for an observer with no knowledge about a wallet address set

---

## 2. Key derivation: Non-deterministic, deterministic & hierarchical deterministic

---

## Different types of wallets

There are several types of wallets, distinguished by whether the **keys they contain are related to each other or not**

**Non-deterministic wallet:** each key is independently generated from a random number. The keys are not related to each other

**Deterministic wallet:** all keys are derived from a single master key. The keys are related to each other and can be recovered via the **seed**. A seed is a random generated number typically represented by a list of English words, also known as **mnemonic code**

There are a few key derivation methods used in deterministic wallets. The most used derivation method uses a tree-like structure known as **hierarchical deterministic wallet**

---

## Non-deterministic (random) wallet

**Nondeterministic wallet:**
A collection of randomly generated private keys

**Disadvantages:**
➢ **Each generated key must be backed up**, reuse of the same address reduces privacy
➢ **Cumbersome to manage, back up, and import**, the use of nondeterministic wallets is discouraged for anything other than simple tests

[Image Description: A logical diagram of a non-deterministic wallet, depicted as a stylized wallet icon. Inside the wallet, multiple small "k" symbols are scattered randomly, representing individual, unrelated private keys. Each "k" is enclosed in a square, implying distinct and isolated key entities within the wallet.]

---

## Deterministic (seeded) wallet

**Deterministic wallet:**
Private keys that are derived from a common seed

**Advantages:**
➢ Developed to make it easy to derive many keys from a single source
➢ **Seed is sufficient to recover all derived keys**, thus a single backup at creation time is sufficient
➢ With the seed the wallet can be exported or imported, **allowing for easy migration** of all user's keys between different wallet implementations

[Image Description: A logical diagram of a deterministic wallet, depicted as a stylized wallet icon.
- A "Seed" is shown at the top left, leading into a series of derived keys.
- From the "Seed", an arrow points to "K0" (seed key).
- From "K0", an arrow points to "k1".
- From "k1", an arrow points to "k2".
- This sequence continues with ellipses, suggesting further derivations, eventually leading to "kn".
- Each key ("K0", "k1", "k2", "kn") is enclosed in a square, and arrows indicate a sequential derivation process. This illustrates that all keys in a deterministic wallet are derived from a single master seed.]

---

## Hierarchical deterministic wallet (BIP-32/BIP-44)

The most advanced form of deterministic wallet is defined by the **BIP-32 & 44 standard** (Bitcoin Improvement proposal #32 and #44)

Keys are derived in a **tree structure**: a parent key can derive a sequence of children keys, each of which can derive a sequence of grandchildren keys

Tree structure can be used to express additional **organizational meaning** (e.g. in corporate settings, it can indicate different branches, departments, subsidiaries, specific functions or categories)

[Image Description: A logical diagram of a hierarchical deterministic wallet, depicted as a stylized wallet icon.
- A "seed" is shown at the far left.
- From the "seed", an arrow points to "Master Key" (K) and a child key "km/p" (with 'p' referring to path/purpose).
- The "Master Key" (K) then branches out to derive "Child Keys": km/0, km/1, km/2, km/3. Each child key is represented in a square.
- Each of these "Child Keys" further branches out to derive "Grandchild Keys". For example, km/0 branches out to derive k0, k1, k2 (grandchild keys), km/1 branches out to k0, k1, k2, and so on.
- The diagram shows a clear tree-like structure, with parent keys deriving child keys, and child keys deriving grandchild keys, indicating a hierarchical derivation process.]

---

## BIP-32: Hierarchical deterministic key derivation

First proposed by Pieter Wuille in 2013 as BIP-32, defining a protocol to **generate a virtually unlimited number of keys based on a single seed**. A backup of the **seed is sufficient to backup the entire set of keys**

BIP-32 also defines a **capability to derive addresses independently of the seed or the secret key**, such that the keystore is only accessed when strictly necessary (e.g. authorizing transactions)

The wallet can also be used on an insecure server or in a receive-only capacity, issuing a different public key for each transaction. BIP32 defines two different key derivation modes: **hardened derivation** and **non-hardened derivation**

---

## BIP-32: Hardened derivation

To prevent the key derivation scheme to only depend on the parent/secret key, **BIP32 introduces the notion of index number *i*, extended secret key (*sk, c*) and extended public key (*pk, c*), where *c* is an additional 256 bits number called chain code**

The master secret key is used as parent key to new derived child keys. The chain code characterizes the **child key derivation (CKD)** at the node level

**Hardened derivation requires the parent secret key**, therefore an access to the keystore, to generate any child key

[Image Description: A diagram illustrating BIP-32 Hardened Derivation.
- A yellow rectangular box highlights the entire derivation process.
- On the left side, there's a "Parent" node connected to an "Extended Secret Key (sk,c)" which then derives "pk=point(sk)" (public key).
- From "Extended Secret Key (sk,c)", a path goes down to "CKD((sk,c),i)" (Child Key Derivation). This derivation component uses the secret key (sk) and chain code (c) along with an index (i).
- The output of CKD leads to "Child" node with "sk1, c1" and "pk1=point(sk1)".
- On the right side, there's an "Extended Public key (pk,c)" box. A large "X" marks the path that would directly derive child public keys from a parent public key (which is not possible in hardened derivation). This indicates that hardened derivation *cannot* derive a child public key directly from a parent public key without the parent secret key. This 'X' path implies a broken or unavailable link from Extended Public Key to Child Key Derivation for public keys.
- This diagram emphasizes that the secret key is essential for hardened derivation.]

---

## BIP-32: Non-hardened derivation

**Non-hardened derivation computes a child public key from a parent public key, which does not require any knowledge/access of the parent secret key**

The child secret key corresponds to the derived child public key and can be independently calculated from the parent secret key available in the keystore

**Both derivation schemes may be used jointly** (e.g. compute a key partly derived with a hardened scheme, partly derived with a non-hardened scheme)

[Image Description: A diagram illustrating BIP-32 Non-hardened Derivation.
- A yellow rectangular box highlights the entire derivation process.
- On the left side, there's a "Parent" node connected to an "Extended Secret Key (sk,c)" which then derives "pk=point(sk)" (public key).
- From "Extended Secret Key (sk,c)", a path goes down to "CKD((sk,c),i)" (Child Key Derivation) which results in the "Child" node with "(sk1,c1)" and "pk1=point(sk1)".
- On the right side, there's an "Extended Public key (pk,c)" box. Crucially, from "Extended Public key (pk,c)", a path directly goes down to "CKDpub((pk,c),i)" (Child Key Derivation for public keys) which results in the "Child" node with "(pk1,c1)".
- This diagram shows that both secret keys and public keys (along with chain codes and index 'i') can be used to derive their respective child keys in a non-hardened manner. The direct path from parent public key to child public key is explicitly shown, which is the key difference from hardened derivation.]

---

## BIP-44: Hierarchical deterministic key derivation

BIP-44 attempts at **standardizing a logical hierarchy** for deterministic wallets

It aims at allowing a single master key to be used for an **unlimited account numbers** of independent coins on different chains

It supports Bitcoin and any cryptocurrency relying on **Elliptic Curve Digital Signature Algorithm with curve secp256k1**

The user can create **multiple addresses on multiple chains**

[Image Description: A diagram illustrating the BIP-44 hierarchical deterministic key derivation structure.
- It starts with a "seed" at the top.
- From the "seed", a derivation step labeled "CKD((m,c),44')" leads to "m" (master key).
- From "m", the path branches into "m/44'" representing the "purpose" level.
- From "m/44'", it further branches into different "coin_type" paths, such as "m/44'/0'" for Bitcoin, "m/44'/1'" for Litecoin, and "m/44'/2'" for Ethereum.
- Each "coin_type" then branches into "account" paths, for example, "m/44'/0'/0'" and "m/44'/0'/1'" under Bitcoin.
- Further derivations occur for internal and external chains, leading to specific addresses (not fully shown but implied by the branching structure).
- The diagram highlights the structured path: seed -> master -> purpose -> coin\_type -> account, showing how a single seed can manage multiple cryptocurrencies and accounts hierarchically.]

---

## BIP-32 & BIP-44 Hierarchical deterministic key derivation

[Image Description: A detailed hierarchical diagram illustrating BIP-32 and BIP-44 key derivation from a Master Seed to Addresses.
- **Depth = 0 (Master Seed):** Starts with "Entropy 128 bits" and an "HMAC-SHA512" function producing "S" (seed).
- From "S", the "Master Node" "m" is derived using CKD(m, 0).
- **Depth = 1 (Wallets / Accounts):**
    - From "m", paths branch into "m/0", "m/1", "m/i" (where 'i' is an index). These represent different accounts or wallets.
    - Each of these (e.g., m/0) uses CKD(m/0, 1) to derive its components.
- **Depth = 2 (Wallet Chains):**
    - Each account (e.g., m/0) further branches into "External CKD(m/0, 0)" leading to "m/0/0" and "Internal CKD(m/0, 1)" leading to "m/0/1". These represent external (receiving) and internal (change) chains.
    - This pattern repeats for m/1 and m/i.
- **Depth = 3 (Addresses):**
    - Each chain (e.g., m/0/0) then branches to derive individual addresses: "m/0/0/0", "m/0/0/1", ..., "m/0/0/k". This happens for all internal and external chains for each account.
- **Child Key Derivation Function:** `CKD(x,n) = HMAC-SHA512(X_Chain, X_PubKey || n)` is provided at the bottom, illustrating the cryptographic function used for derivation.
The diagram visually represents how a single seed can generate a vast, organized tree of keys and addresses.]

---

## Extensions to BIP-32 & BIP-44

Many cryptocurrencies use Elliptic Curve Digital Signature Algorithm on curve **secp256k1**, supported by BIP-32 & BIP-44. Others opted for **alternative digital signature algorithms**

Besides IOTA, which relies on custom cryptography, two additional elliptic curve standards have gained relevance in the cryptocurrency market, **secp256r1** (Cardano) and **ed25519** (XRPL, Stellar, NEM)

Consequently, there exist multiple extensions to BIP32 and BIP44 aiming to provide a unique hierarchical key derivation framework supporting multiple curves

| Currency        | DSA              |
| :-------------- | :--------------- |
| Bitcoin         | secp256k1        |
| Litecoin        | secp256k1        |
| Ethereum        | secp256k1        |
| Ripple (XRPL)   | secp256k1 & ed25519 |
| Bitcoin Cash    | secp256k1        |
| Cardano         | secp256r1        |
| Stellar         | ed25519          |
| IOTA            | Winternitz one-time signature |
| NEO             | secp256r1        |
| Dash            | secp256k1        |
| Zcash           | secp256k1        |
| NEM             | ed25519          |

---

## From mnemonic code to seed (BIP-39)

Hierarchical deterministic key derivation reduces the complexity of key management down to a **single seed, from which billions of keys can be computed**. Hierarchical deterministic wallets are a powerful mechanism for managing keys and addresses on different blockchains

It would be ideal if the seed could be a simple sequence of English words, easy to transcribe. **BIP-39 specifies a method to transform a binary seed into a mnemonic code**

**BIP-39 is a secure version of a brain wallet** as it guarantees that the sentence is random enough to resist brute force attacks. BIP-39 is meant to be a way to transport computer-generated randomness with a human readable transcription

The mnemonic code is sufficient to recover the complete hierarchy of keys and therefore to demonstrate ownership of any of the derived accounts. **Today, most wallets use the BIP-39 standard to import and export seeds for backup and recovery**

---

## Mnemonic code & seed (BIP-39)

Mnemonic words are generated by the wallet from a source of entropy using the process defined in BIP-39:
1.  Create a random sequence (entropy)
2.  Create a checksum of the random sequence
3.  Add the checksum to the end of the random sequence
4.  Divide the sequence into sections of 11 bits
5.  Map each 11-bit value to a word from a predefined dictionary of 2048 words (listed in BIP-39)
6.  The mnemonic code is a sequence of 12 words
7.  Use the mnemonic code (and optional passphrase) as input for the key stretching function
8.  Obtain a 512-bit value as output, called the seed

[Image Description: A diagram illustrating the BIP-39 process for generating a mnemonic code and seed from random entropy.
1.  **Random Number Generator:** Produces 128-bit Entropy.
2.  **SHA256:** A function applied to the Entropy to create a Checksum (first 4 bits of the hash).
3.  **Entropy (128 bits) + Checksum (4 bits):** These are combined to form 132 bits.
4.  **Split 132-bits into 12 segments of 11-bits each:** The combined bits are divided.
5.  **BIP39 English Word List (2048 words):** Each 11-bit segment maps to a word from this list. Examples are shown: "00000000000" -> "abandon", "00000000001" -> "ability", "00001100000" -> "army", "11111111111" -> "zoo".
6.  **Twelve word mnemonic code:** The mapped words form the mnemonic code, e.g., "army van defense carry jealous true garbage claim echo media make crunch".
7.  **Key Stretching Function PBKDF2 using HMAC-SHA512 with 2048 rounds:** The mnemonic code (and an optional passphrase, though not depicted explicitly here) is fed into this function.
8.  **512-bit random number (seed):** The output of the key stretching function is the final seed.]

---

## From mnemonic code to seed

**128-bit entropy mnemonic code, no passphrase and resulting seed:**

**Entropy input (128 bits)**
0c1e24e5917779d297e14d45f14e1a1a

**Mnemonic (12 words)**
army van defense carry jealous true garbage claim echo media make crunch

**Passphrase**
(none)

**Seed (512 bits) represented as a hexadecimal number of 128 digits**
5b56c417303faa3fcba7e57400e120a0ca83ec5a4fc9ffba757fbe63fbd77a89a1a3be4c67196f57c39a88b76373733891bfaba16ed27a813ceed498804c0570

[Image Description: A blue hexagon labeled "seed" with a small grey box for visual representation.]

Source: Antonopoulos (2023)

---

## BIP-39 wordlist

The authors of BIP-39 propose a selection of **2048 words satisfying the following:**
➢ The wordlist is created in such way that **first four letters unambiguously identify a complete word**
➢ **Similar words avoided:** word like “build" and "built," "woman" and "women," or "quick" and "quickly" are disallowed to minimize the risk of errors and facilitate memorization
➢ **Sorted wordlists:** the word list is sorted to allow **efficient lookup** of the code words, such as with binary search

| index | word    |
| :---- | :------ |
| 1     | abandon |
| 2     | ability |
| ...   | ...     |
| 361   | code    |
| ...   | ...     |
| 2048  | zoo     |

---

## Hard back up of the the Mnemonic Code (BIP-39 seed)

A pocket-sized stainless-steel unit designed to **securely store Mnemonic Code** which allow to recover the seed and related keys

The device comes with its own kit of tiles engraved on each side

**Pros:** resistance to physical damage, including fire, flooding, corrosive conditions and impact from accidents

**Cons:** if recovered or stolen so is the wallet with all the keys associated with it

[Image Description: A photograph of a "Cryptosteel" device, which is a stainless-steel unit designed for offline backup of mnemonic seed phrases. It consists of a metal casing into which individual metal tiles, each engraved with a letter, can be inserted to form words. In the image, some tiles spelling out parts of words are visible (e.g., "HUAT", "ORA", "FIRE", "NOW", "cryptos", "teel"). Small, individual letter tiles are also scattered around the device, demonstrating its modular nature for assembling the seed phrase.]

---

## Crypto Wallet Best Practices

[Image Description: A staircase-like diagram showing increasing security and/or convenience as "Crypto Wallet Best Practices" progress through stages.
- **Increased security and/or convenience:** Indicated by an upward arrow.

- **Stage 0: Random Wallets**
    - With random private keys

- **Stage 1: Hierarchical Deterministic (HD) Wallets (BIP32)**
    - ✓ Removes the need to remember every account's private key

- **Stage 2: Mnemonic Word Seed Phrases (BIP39)**
    - ✓ Simplifies backup process (24 words instead of 256 0s and 1s)

The diagram visually represents the evolution and improvement in wallet management from simple random keys to more organized and user-friendly hierarchical deterministic wallets with mnemonic seed phrases.]

Source: Engrave

---

## Crypto Wallet Best Practices

As wallet technology matured, common industry standards have emerged that make wallets broadly interoperable, easy to use, secure and flexible **without the need of an intermediary (e.g. custodian)**

**Common standards:**
1.  **Mnemonic code words**, based on BIP-39
2.  **Hierarchical deterministic wallets**, based on BIP-32
3.  **Multipurpose Hierarchical deterministic wallet structure**, based on BIP-43
4.  **Multicurrency and multi-account wallets**, based on BIP-44

A user can export a mnemonic code generated on one wallet and import it in another, recovering all transactions, keys and addresses. Wallets supporting these include Mycelium, Ledger and Trezor

If you are implementing a wallet, it should be built as a hierarchical deterministic wallet, with a seed encoded as mnemonic code for backup, following BIP-32, BIP-39, BIP-43, and BIP-44 standards

---

## 3. Custody & transaction approval workflow

---

## Non-custodial wallet

**Crypto communities envisioned an economy without banks**
where self-management of secret keys means **removing counterparty risks**

**Main advantages of non-custodial wallets:**
➢ Storage is (mostly) secure and free
➢ No payment limits
➢ No maximum daily or monthly amounts
➢ Payments cannot be reverted, suspended or declined
➢ Accounts cannot be blocked
➢ No cross-border control

**Number of Blockchain.com wallets created 2011-2022**

[Image Description: A line graph titled "Number of Blockchain.com wallets created 2011-2022".
- The Y-axis represents "Users" from 20m to 80m.
- The X-axis represents years from 2012 to 2022.
- A single line labeled "Blockchain.com" shows a gradual increase in the number of wallets from 2012 to around 2016-2017, followed by a much steeper, almost exponential, increase from 2017 through 2022. By 2022, the number of users is approaching 80 million.]

**Blockchain.com offers non-custodial wallet controlled by the user. The company has no direct access to the wallet's data. Users recover their wallet using a Mnemonic Code and use the account via a private key**

---

## Custodial wallet

**Complexity of self-custody (non-custodial):** being your own bank also brings back responsibilities. People still see value in externalizing this risk to a specialized entity and paying for such service

**Custodial wallet:** wallet in which the private key is held by a third party, which has control over the funds while the account holder has the permission to send or receive payments, as long as they are compliant with certain rules and regulations

**Centralized crypto exchanges:** offer custodial wallets services along with access to crypto markets. Funds are deposited on accounts created on these platforms that in turn hold the keys on behalf of customers. Users can trade and transact in a user-friendly environment (e.g. Coinbase, Binance)

As institutional capital flows into cryptocurrencies, it is reasonable to assume that the **growth of custodial wallet services will accelerate in the future**

---

## Custodial vs Non-custodial wallet

[Image Description: A comparison diagram titled "CRYPTO WALLETS" illustrating the difference between "Custodial (or hosted) wallets" and "Non-Custodial wallets", with a "VS" in the middle.

**Custodial (or hosted) wallets:**
-   An image shows a purple wallet with a gold coin featuring a 'B' (for Bitcoin) inside, and a padlock icon, suggesting the keys are held by another entity.
-   Text below states: "Custodial wallets have control over private keys. Example: Coinbase wallet, Binance Exchange".

**Non-Custodial wallets:**
-   An image shows a purple wallet with a gold coin featuring a 'B' inside, but also a key held by a human figure, implying the user has full control. A small key symbol is placed near the wallet.
-   Text below states: "Non-Custodial give users 100% control private keys. Example: Trust Wallet, Ledger Wallet, Metamask".

Source: recheck.io]

---

## Non-custodial / Hardware wallet risk

[Image Description: A news article headline and excerpt from CNN World, accompanied by an image of James Howells.

**News Headline:** "Man who lost $800 million bitcoin in landfill wants to buy the garbage dump"

**News Excerpt:** "London (CNN) — Buried deep in a Welsh landfill, beneath layers of years-old garbage, there is a hard drive that holds the key to almost $800 million in bitcoin – or so James Howells believes, after accidentally throwing the drive away in 2013."

**Image:** A photograph of James Howells, a man with light brown hair, wearing a dark blue jacket and light blue shirt, standing with his arms crossed by the side of a road. In the background, there are various containers or large bins, possibly at a waste disposal site, with industrial structures like power lines or poles visible.
The caption for the image reads: "James Howells accidentally threw away the hard drive that allows him to access his bitcoin. Shutterstock"]

---

## Hot & cold storage

**Two broad classes of wallets**

**Hot wallet:** **secret keys stored on a device connected to a network** (i.e. Internet), thus exposing keys to remote attackers. Hot wallets are implemented for applications where access to the funds must be fast and automated

**Cold wallet:** **secret keys not stored on a device connected to a network**. Keys are physically isolated, thus immune from remote attacks. They can only be attacked with physical access to the infrastructure. Cold wallets are implemented for applications where security is critical (e.g. large wealth) and the access time and cost to the funds is a secondary concern

**Most cryptocurrency exchanges store 90% of their assets into cold storage**; the rest of the assets are distributed into hot wallets to facilitate the processing of client trade and withdrawal requests

---

## Types of cryptocurrency wallets

[Image Description: A comprehensive diagram classifying different types of cryptocurrency wallets based on "Hot" vs "Cold" storage and "Non-custodial" vs "Custodial" control.

**Main Categories:**
-   **Hot wallets (flame icon):** "Permanent internet connection". This category contains "WEB wallets", "Desktop wallets", and "Mobile wallets".
-   **Cold wallets (snowflake icon):** "Doesn't have connections with internet". This category contains "Paper wallets" and "Hardware wallets".

**Custody Types (enclosing the wallet types):**
-   **Non-custodial wallets (blue dashed box):** "Full control over your funds, the provider does not have the ability to manage coins or freeze them". This box includes "WEB wallets", "Desktop wallets", "Mobile wallets", "Paper wallets", and "Hardware wallets".
-   **Custodial wallets (red solid box):** "Storage with a trusted person (cryptocurrency exchanges, trading platforms)". This box also overlaps and implicitly refers to the wallets managed by a custodian.

**Specific Wallet Types and their descriptions:**
-   **WEB wallets (WWW icon):** "Access to the blockchain through a browser interface".
-   **Desktop wallets (desktop computer icon):** "Software on PC".
-   **Mobile wallets (smartphone icon):** "Software for smartphone".
-   **Paper wallets (document icon):** "Address and private key in the form of QR codes".
-   **Hardware wallets (electronic device icon):** "An electronic device for creating and storing public and private keys".

The diagram visually separates hot from cold wallets and shows how both non-custodial and custodial approaches can apply to different wallet forms.
Source: Fixed Float, ff.io]

---

## Binance

[Image Description: Two identical Binance logos appear on the page, each featuring a yellow square with a stylized "B" symbol and the word "BINANCE" next to it. One is at the top left, the other at the top right.]

**Centralized crypto exchange Binance was attacked in May 2019**

Despite the (supposedly) high quality of its technical infrastructure, **it was subject to a theft of more than 7,000 BTC, around 2% of its BTC holdings at the time**

The Binance hack has only affected **hot wallets** at the exchange as they are connected to the Internet and programmed to automatically process withdrawal transfers based on clients' requests, if compromised they are typically emptied instantly by the attacker

Assets stored in **cold wallets** which are subject to higher security standards, less automation and more isolation from public networks, **were unaffected**

---

## Quadriga CX

Canadian crypto exchange Quadriga CX provides a painful example of **central point of trust**. On Feb 2019, the exchange was declared bankrupt owing **76,000 users around CA$215 million in total**

The founder **Gerald Cotten allegedly dies on a trip in India**, apparently, he was the only one to know the password for the decryption of the Quadriga **off-line cold wallets**

Funds could not be accessed and distributed back to clients. The specific circumstances of Mr. Cotten's death or the reasons of his trip to India, remain uncommunicated

[Image Description: A photograph of a young man, likely Gerald Cotten, smiling and sitting at a desk. Behind him is a large white banner with the QuadrigaCX logo and the text "CANADA'S BEST BITCOIN EXCHANG" (partially visible, likely "EXCHANGE"). The man is wearing a collared shirt. The overall impression is a promotional event for the exchange.]

Source: scmp.com

---

## Quadriga CX

From the investigation emerged that there was **no segregation of duties, no accounting records and no segregation of assets between Quadriga CX's funds and user funds**

Cotten used his clients' deposits to trade for his own accounts, including on other crypto exchanges

**Similar fraudulent activities have happened in traditional, regulated financial institutions as well**

They are facilitated by the pseudo-anonymity inherent to cryptocurrencies, the fact that transactions can be conducted peer-to-peer and the relative immaturity of regulations

[Image Description: A promotional image for a Netflix documentary titled "TRUST NO ONE: THE HUNT FOR THE CRYPTO KING". The Netflix logo is at the top.
- **Title:** TRUST NO ONE
- **Subtitle:** THE HUNT FOR THE CRYPTO KING
- **Details:** 2022 | 15 | 1h 30m | Documentaries
- **Synopsis:** "When the young founder of a collapsing cryptocurrency exchange dies unexpectedly, irate investors suspect there's more to his death than meets the eye."]

---

## Anatomy of a transaction

[Image Description: A series of five diagrams illustrating different levels of anonymity in cryptocurrency transactions. Each diagram shows a "Sender" and a "Receiver" performing a "Transfer," with varying levels of information visibility.

**(a) No anonymity**
-   Sender and Receiver are clearly visible.
-   "Transfer 10" clearly indicates amount.
-   **Description:** "a. sender and receiver identifiable and linked to transaction"

**(b) Confidentiality**
-   Sender and Receiver are clearly visible.
-   "Transfer" is shown, but the amount is obscured (e.g., in a black box).
-   **Description:** "b. transaction amount hidden from everyone except parties"

**(c) k-anonymity**
-   Multiple potential Senders (group of k users) and Receivers are shown.
-   A single "Transfer" occurs.
-   **Description:** "c. sender or receiver of a transaction cannot be distinguished from other participants*"
-   *\*The sender is part of a group of k users, difficult to pinpoint true sender. The receiver's identity is concealed within a group of k possible recipients.*

**(d) Full anonymity**
-   Sender and Receiver are abstract figures, indistinguishable.
-   A generic "Transfer" occurs.
-   **Description:** "d. sender and receiver are unidentifiable in the transaction (transaction indistinguishable from others)"

**(e) Sender-receiver Unlinkability**
-   Sender and Receiver are shown as distinct but generalized entities.
-   The link between Sender, Transfer, and Receiver is obscured or indirect.
-   **Description:** "e. no one can determine whether sender and receiver are linked in a transaction (e.g. no traceable connection between parties)"

**Bottom descriptions for kS-Anonymity and kR-Anonymity:**
-   **kS-Anonymity:** Only sender is anonymous
-   **kR-Anonymity:** Only receiver is anonymous
-   Probability of identifying sender or receiver is very low

Source: Baldimtsi et al]

---

## Transaction approval: four-eyes principle

A transaction approval workflow relying on multiple independent parties to approve a transaction that can **mitigate the risk of centralized trust**

**Four-eyes principle:** Two users need to validate a transaction before execution

***m*-eyes principle (*m* by *n* scheme):** *m* parties must approve out of a total of *n* authorized approvers

The approval workflow is also **conditioned based on the risk of the transaction**, the transaction amount, the destination of the transaction, its fees, the time of the day

---

## Transaction approval: Off-chain validation

An approval can be enforced by the wallet infrastructure **entirely off-chain**. This model works irrespective of the underlying ledger protocol and is **invisible to network participants** as the network only sees a single key

**No additional logic must be processed on chain** via script or a smart contract, resulting in lower fees. **Off-chain validation obfuscates the governance processes**. The ledger is unaware of the approval workflow details

**Risk is concentrated off-chain**. Hardware security modules and secure execution environments are used to increase trust and prevent attacks

[Image Description: A diagram illustrating the Off-chain validation process for transaction approval.
- At the top, a group of "users'" is shown, connected to "authentication".
- From "authentication", an arrow points downwards to a padlock icon labeled "key store with secret key sk".
- From "secret key sk", an arrow labeled "sig" points downwards, representing the generation of a signature.
- The signature then connects to a network diagram resembling a blockchain network.
- Finally, an arrow points from the network to a box labeled "wallet defined with public key pk".
The flow indicates that users authenticate, access a key store to get a secret key, generate a signature (all off-chain), and then this signature is used to authorize transactions visible to the blockchain through the public key.]

---

## Transaction approval: On-chain validation

Distributed ledgers allow accounts controlled by more than one party/key holder. **Transaction approval can be set up with on-chain validation of multiple signatures**

On-chain validation makes the process **visible to the blockchain**, it increases transaction fees due to the additional complexity of **multi-signature wallets**. Multi-signature is **not supported by all protocols** and the implementation may largely differ

Bitcoin supports multi-signature scripts natively while Ethereum supports them through the definition of smart contracts only. Ethereum supports **amount-dependent approval** workflows whereas Bitcoin does not

[Image Description: A diagram illustrating the On-chain validation process for transaction approval.
- At the top, three separate keys are shown: "sk1", "sk2", "sk3". These represent multiple secret keys.
- Arrows point downwards from each secret key to respective "sig1", "sig2", "sig3", indicating that each key generates a signature.
- These three signatures ("sig1", "sig2", "sig3") then combine and point to a network diagram resembling a blockchain network.
- From the network, an arrow points to a box labeled "wallet defined with public key pk1, pk2 and pk3".
The flow indicates that multiple secret keys generate individual signatures, which are then collectively validated on-chain by the blockchain network against the corresponding public keys, enabling multi-signature transaction approval.]

---

## Transaction approval: Multi-party computation of secret key

**Multi-party computation:** Maintaining secret key shards stored in different locations that jointly can compute one signature

Elaborate workflows can be introduced as the **secret key cannot be reconstructed if less than *m* fragments have been recovered**

This model imposes more communication between the signing parties and can be computationally expensive. The distribution of key shards may remove the need for specialized hardware-secure environments

[Image Description: A diagram illustrating Multi-party computation (MPC) for secret key generation and transaction approval.
- At the top, three secret key shares are shown: "S1", "S2", "S3". They are grouped as "{S1, S2, S3}" and labeled "shares of secret key sk".
- An arrow from these shares points to "multi-party calculation of sig". This represents the MPC process where these shares are used to jointly compute a signature without any single party reconstructing the full secret key.
- From "multi-party calculation of sig", an arrow labeled "sig" points downwards, indicating the resulting signature.
- The signature then connects to a network diagram resembling a blockchain network.
- Finally, an arrow points from the network to a box labeled "wallet defined with public key pk".
This diagram shows how distributed shares of a secret key can collaboratively produce a signature for a transaction.]

---

## Summary

The main risks associated with the management of cryptocurrencies are higher due to the possibility by **user to directly manage their funds via the seed and key pairs**. It is therefore crucial to understand the architecture of a wallet, with its several components

**Service providers may offer custodial and non-custodial wallets to store keys**. Two broad classes of wallets include **hot and cold storage**. The validation process can happened **on chain or off chain**

Proper key management and governance include **multi-signature, hardware modules and multi-party computation**. Their implementations depend on the specifics of the application