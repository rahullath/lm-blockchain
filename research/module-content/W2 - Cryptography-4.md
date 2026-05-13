# 39698 Blockchain, Financial Applications and Cybersecurity

## Foundations of Cryptography

Dr Francesco Pierangeli
f.pierangeli@bham.ac.uk
Birmingham Business School

---

## Overview

1.  Introduction to computer security
2.  Symmetric cryptography
3.  Asymmetric cryptography
4.  Hash functions, Merkle trees and hash pointers

---

## 1. Introduction to computer security

---

## IT security in the 1990s

[Image Description: A beige plastic storage box designed to hold floppy disks, with a clear brown lid. A silver key is shown inserted into a small lock mechanism on the front of the box, circled in red. This visual represents a literal, physical approach to IT security in the 1990s.]

---

## World's Biggest Data Breaches & Hacks, 2018-2024

[Image Description: A bubble chart titled "World's Biggest Data Breaches & Hacks, 2018-2024" showing various data breaches from 2018 to 2024. The bubbles are colored blue, with size indicating the number of affected individuals (in millions or billions). The vertical axis represents the year of the breach.

Key breaches highlighted include:
*   **2024:** AT&T (73m), Ticketmaster (560m), X (Twitter) (200m).
*   **2022:** Facebook (533m), Indonesian SIM cards (1.3bn), Shanghai Police ("one billion"), Microsoft (250m), Syniverse (unknown).
*   **2020:** Canva (139m), Capital One (unknown), Dubsmash (162m), Apollo (200m), Chinese resume leak (202m), Indian citizens (275m), OxyData (380m), Twitter (330m), Quora (100m).
*   **2018:** Aadhaar (1.1bn), Facebook (420m), Marriott International (383m), Spambot (711m), Uber (57m).

The chart shows a trend of increasingly large data breaches over the years, with several reaching hundreds of millions or even billions of records.]

---

## World's Biggest Data Breaches & Hacks, 2018-2024

**Data Breaches**
by data sensitivity

[Image Description: A multi-column bubble chart titled "World's Biggest Data Breaches & Hacks, 2018-2024" categorized by data sensitivity: EMAIL ADDRESSES ETC, PERSONAL DETAILS, PASSWORDS, CREDIT CARDS, BANKING ETC, HEALTH & PERSONAL DATA, and FULL / SENSITIVE DETAILS.

Each column contains numerous bubbles, with the size of the bubble correlating to the number of records breached.
*   **EMAIL ADDRESSES ETC:** Includes breaches like AOL, Apollo, Ebay, Facebook (various years), LinkedIn, Microsoft, Quora.
*   **PERSONAL DETAILS, PASSWORDS:** Includes Canva, Experian Brazil, Facebook, Indian citizens, Marriott International, MyFitnessPal, OxyData, River City Media, Nametests.
*   **CREDIT CARDS, BANKING ETC:** Includes Adobe, Capital One, CDEX, Heartland, JP Morgan Chase.
*   **HEALTH & PERSONAL DATA:** Includes AT&T (2024, significant red bubble), Equifax (2017), Health agency (Indonesia 2021).
*   **FULL / SENSITIVE DETAILS:** Includes Massive American business hack, Shanghai Police (2022, largest red bubble), Indonesian SIM cards (2022).]

Source: Informationisbeautiful.net

---

## Selected crypto hacks, 2025

[Image Description: A screenshot of a BBC News article about a ByBit hack, alongside a description of another crypto hack.

**BBC News Article Snippet:**
Headline: "North Korean hackers cash out hundreds of millions from $1.5bn ByBit hack"
Image: Close-up of physical cryptocurrency coins with the "BYBIT" logo in the background.

**Text describing the ByBit hack:**
"On 21 Feb 2025, North Korean hacker group Lazarus hacked one of ByBit's suppliers and altered the digital wallet address of the exchange
ByBit thought it was transferring 400k ETH of its own money to its digital wallet but instead sent it to the hackers, no customers funds had been taken
The firm replenished the stolen coins with loans from investors but set up a Bounty programme to recover funds
More than $4m in rewards have been paid to 20 people who helped identifying $40m of the stolen money"

This page highlights recent and significant crypto hacks.]

---

## Selected crypto hacks, 2014-2020

*   **MT.GOX**
    Mt. Gox was a leading bitcoin exchange based in Tokyo. In 2014, announced that **850k BTC** (worth $450M then / $85Bn today) were stolen from its hot wallet, impacting both customer and company funds

*   **BINANCE**
    In 2019, Binance, one of the largest cryptocurrency exchanges globally, was hacked, resulting in the **theft of over 7k BTC worth $40M**. The attackers also gained access to sensitive information, including two-factor codes, APIs, and other key data

*   **KUCOIN**
    In September 2020, KuCoin, a Singapore-based crypto exchange, was hacked, **losing over $281M in tokens**. Within weeks, $204M was recovered. Reports suggest the attack was carried out by the **North Korean hacker group Lazarus**

---

## Computer-based systems and security

**Information** is meaningful data which can be received, stored and processed within a system

**Data is among the most valuable assets:** think people's qualifications and experience for LinkedIn. A **computing system** is a collection of hardware, software, data and people

Companies deal with cybersecurity incidents on a regular basis. The **avg time to identify a breach in 2020 was 228 days while containing a breach requires 80 days** (source: IBM). Healthcare and financial industries spent the most time in data breach containment

**Computer security:** A game with rules only for the defending team as attackers can use any means. Even when contained, Information security events or breaches affect negatively prices, reputation and exchange rates. The **avg cost of a data breach in the US is around $8.5M**

---

## Fundamental principles of information security

**Confidentiality:** Ensure private or confidential information is not disclosed to **unauthorized** individuals
*   Who is authorized to access the system?
*   Who has access to what data?
*   Can someone disclose data to other parties?

**Integrity:** Data is accurate and consistent as it can only be **modified** by **authorized** users, no manipulations are allowed

**Availability:** Ensure systems work promptly for their intended use and service is not denied to authorized users. Data is fully available when it is needed by its users

[Image Description: A Venn diagram illustrating the three fundamental principles of information security, known as the "CIA Triad".
*   The three overlapping circles are labeled "Confidentiality", "Integrity", and "Availability".
*   The center overlap area, representing the successful achievement of all three principles, is labeled "Security".
*   Each circle also contains an icon:
    *   Confidentiality: A padlock icon.
    *   Integrity: A checkmark inside a circle icon.
    *   Availability: A laptop computer icon.
Source: University of Toronto, IT Security]

---

## Design Principles

A **secure system** is an optimization task to find the best balance among **security, efficiency and usability**. Systems where the **power of each user is limited and communication among them is streamlined** are considered more effective

**The principle of least privilege:** A user should be given only privileges needed to complete a narrow task

**The principle of open design:** Systems should undergo public scrutiny to check security flaws

**The principle of separation of privilege:** A system should not grant permission based on a single condition but multiple (e.g. **Multi-signature scheme:** the requirement for a transaction or access to have two or more signatures before it can be executed, increasing security)

---

## Assessing Risk

**Risk** is the intersection of **assets** (information), **threats** (natural disasters, technical failures, unauthorized actions) and **vulnerabilities** (weakness in the system). It is measured in terms of a combination of the likelihood of an event and its consequence:

**Risk = Probability x Loss**

**Attack:** An attempt to exploit a vulnerability to expose, alter, destroy, steal or gain access to an asset
**Hacker:** A person who is able to penetrate a computer network (criminal vs ethical)

**Threats** include **Interception/Modification/Fabrication** (unauthorized party has access to an asset, tampers with an asset or creates a counterfeit copy of it) and **Interruption** (asset of the system becomes lost, unavailable, or unusable)

Threats are blocked by **controls** (protective measures) over vulnerabilities. **Cryptography** is a form of preventive control in computer security. **Encryption** uses mathematical algorithms to establish security requirements, it protects the system by scrambling data, making it unreadable to attackers

---

## 2. Symmetric key cryptography

---

## Cryptography

**Cryptography (κρυπτογράφηση)** means **secret/hidden writing**, it is the study of communication and computation in the presence of adversaries. It is a **foundational tool for system security**

Used by parties interested in **hiding their messages** (valuable information) preventing adversaries from forging them. Well-disguised data cannot be read, modified or fabricated easily by unauthorized parties

**Cryptographic primitives** include **digital signature algorithm, elliptic curve cryptography and hash functions**, rooted in advanced mathematics (number theory, probability). Algorithms are scrutinized by experts and academics before being standardized (e.g. Secure Hash Algorithm - SHA-1,2 and 3 family)

Everyday use include secure communication in **web traffic** (HTTPS/Transport Layer Security), **cryptocurrency networks** such as Bitcoin (SHA-256 for data integrity) and end-to-end encryption in **texting apps** like WhatsApp (Curve25519) or Telegram (AES-256)

---

## Cryptology

**Cryptology:** The science of cryptography and cryptanalysis
**Cryptography:** The design of cryptographic systems
**Cryptanalysis:** Testing the security level of a crypto system

**Cryptographic algorithms** are mathematical functions used for encryption/decryption relying on computationally hard problems (e.g. large integer factorization, discrete logarithm problem or other design criteria)

**Cryptographic systems** consists of an algorithm along with a set of possible **keys** (via a Key Generation Algorithm), a set of all possible **plaintexts** and a set of all possible **ciphertexts**.

**Kerckhoff's Principle:** A cryptosystem should remain secure even if everything about the cipher, except the secret key, is made public

[Image Description: A simple diagram showing "Cryptology" as a parent concept, branching down into two sub-disciplines: "Cryptography" and "Cryptanalysis". An arrow points from Cryptology down to both Cryptography and Cryptanalysis, indicating that Cryptology encompasses both.]

---

## A system for encryption and decryption

**Plaintext:** original form of the message, information in its standard form

**Secret Key(s):** A secret parameter/information used in the encryption process shared among the parties that wish to communicate. It should be known only to the sender and intended recipients

**Encryption (or encipher):** the process of encoding a message so that its meaning is not obvious for an unauthorized person who does not possess the secret key

**Ciphertext (or cryptogram):** the transformed message, resulting form of the original message after being encrypted

**Decryption (or decipher):** the process of transforming an encrypted message back into its original form using the secret key

[Image Description: A flowchart illustrating the encryption and decryption process.
1.  "Plaintext" is the input on the left.
2.  An arrow leads from "Plaintext" to an "Encryption" box. A key icon labeled "Secret Key" points to the "Encryption" box from above, indicating its use in the process.
3.  An arrow leads from the "Encryption" box to "Ciphertext".
4.  An arrow leads from "Ciphertext" to a "Decryption" box. Another key icon labeled "Secret Key" points to the "Decryption" box from above, indicating the same secret key is used.
5.  An arrow leads from the "Decryption" box to "Original Plaintext" on the right, which is the output.

This diagram clearly shows how plaintext is transformed into ciphertext using a secret key, and then back into original plaintext using the same secret key.]

---

## Symmetric key cryptography: A conceptual framework

[Image Description: A diagram illustrating the symmetric key cryptography process involving Alice, Bob, and Charlie (an adversary).

1.  **Shared Key:** Two identical key icons are shown at the top, labeled "Symmetric Key," with a text "Shared key is used to both encrypt text and decrypt cyphertext" indicating that the same key is known to both sender and receiver.
2.  **Encryption (Alice):** "Alice" sends "Plaintext" to an encryption process. A "Symmetric Key" points to this process. The output is "Ciphertext".
3.  **Transmission:** The "Ciphertext" is transmitted.
4.  **Decryption (Bob):** The "Ciphertext" is received by a decryption process. The "Symmetric Key" (same as Alice's) points to this process. The output is "Plaintext," which is then received by "Bob".
5.  **Adversary (Charlie):** "Charlie" is depicted as an oval below the transmission of "Ciphertext," with an arrow pointing from the "Ciphertext" flow to "Charlie."
    *   Text below Charlie: "Cryptoanalysis: Attempt to decrypt without knowing the key"
    *   Text below Charlie: "If successful, can gain access to the message and replace it with a forged version"

The diagram visually represents how symmetric key encryption works and highlights the role of an adversary trying to break it.]

---

## Symmetric key cryptography: Caesar cipher

Roman Emperor Julius Caesar (100- 44BC) developed a simple **transposition cipher**, named “**Caesar cipher**" for secret communication with generals and officials

The messages were written with an alphabet shifted by three positions to the right (e.g. A->D). Every plaintext letter is replaced by the letter located k = 3 positions further to the right in the alphabet

[Image Description: Two diagrams illustrating the Caesar cipher with a shift of k=3.

**Left Diagram:** Shows a sequence of letters "X Y Z A B C D E F" on top, representing the original alphabet. Below it, a sequence "A B C D E F G H I" represents the shifted alphabet. Arrows show how each letter from the top sequence is mapped to a letter in the bottom sequence, specifically A to D, B to E, C to F, etc., demonstrating a shift of 3 positions to the right.

**Right Diagram:** A circular diagram showing two concentric alphabets.
*   The outer circle shows letters X Y Z A B C D E F G H I J K L M N O P Q R S T U V W.
*   The inner circle shows letters Z A B C D E F G H I J K L M N O P Q R S T U V W X Y.
*   A blue rectangle highlights "Z A B" in the outer circle and "C D E" in the inner circle.
*   A large text "Secret Key = 3" is prominently displayed in the center. This visual explicitly shows that if 'A' is the plaintext (outer circle), it maps to 'D' (inner circle) with a key of 3, and so on.]

Source: alamy.com
Source: cscx.org/caesar

---

## Caesar cipher where K=19

**Encryption**
Hello K=19 → Axeeh

**Ciphertext**
Axeeh

**Decryption**
Axeeh K=19 → Hello

*   H → Shift 19 backward → A
*   E → Shift 19 backward → X
*   L → Shift 19 backward → E
*   L → Shift 19 backward → E
*   O → Shift 19 backward → H

[Image Description: A circular diagram representing the Caesar cipher with a key of 19.
*   The outer circle displays the alphabet in uppercase, indicating the "PLAIN TEXT".
*   The inner circle displays the alphabet, shifted, in lowercase, indicating the "cipher text".
*   A pointer with "Key = 19" indicates the shift.
*   For example, if you start at 'H' in the outer ring and shift 19 positions *backward* (or 7 positions forward, since 26-19=7), you land on 'A' in the inner ring. The example provided in the text shows H shifted 19 *backward* goes to A. This is consistent with mapping H (8th letter) - 19 mod 26 = -11 mod 26 = 15 = P if we consider a reverse shift, but the description says "Shift 19 backward", which effectively means substituting H with A. Let's re-evaluate the graphic with the provided example:
    *   H -> A (H is 8th, A is 1st. 8-1=7, not 19. This means 19 is a specific number of *backward* positions to map one to the other, or 26-19 = 7 positions *forward*.)
    *   E -> X (E is 5th, X is 24th. 5-24=-19. This matches "Shift 19 backward" if we consider wrap-around.)
    *   L -> E (L is 12th, E is 5th. 12-5=7. This doesn't match 19 backward directly.)
    *   O -> H (O is 15th, H is 8th. 15-8=7. This also doesn't match 19 backward directly.)

There seems to be a discrepancy between the provided text explanation (H to A, E to X, L to E, O to H by shifting 19 backward) and a standard Caesar cipher definition (where k=19 would be a consistent shift for all letters). The image itself shows the standard shift wheel for K=19 (which means shifting 19 places *forward* for encryption, or 7 places *backward*).
The text example "Hello K=19 → Axeeh" implies a specific mapping where the key 19 is used for decryption or a backward shift for encryption, or a key of 7 for encryption.
Let's assume the text explanation implies a *decryption* key of 19 or an *encryption* key that results in those shifts. If K=19 is the shift *value* for encryption:
H (8) + 19 = 27 = 1 (A)
E (5) + 19 = 24 (X)
L (12) + 19 = 31 = 5 (E)
O (15) + 19 = 34 = 8 (H)
So, "Hello" encrypted with K=19 (shifting 19 *forward*) indeed becomes "Axeeh". The slide text "Shift 19 backward" for each letter for *decryption* is then correct to reverse this. For example, to decrypt 'A' (1) with K=19 (backward shift): 1 - 19 = -18. Add 26 -> 8 (H).
The diagram correctly shows a cipher wheel where plaintext letter (outer) + K=19 (clockwise) gives ciphertext (inner).

So, the example is consistent: "Hello" encrypted with K=19 (meaning shift 19 places *forward*) yields "Axeeh". To decrypt "Axeeh" with K=19, you shift 19 places *backward* (or 7 places *forward, as 26-19=7*) for each letter to get "Hello". The bullet points show the decryption step.]

Source: Nicolas Berne

---

## Cryptanalysis: issues with Symmetric key

Using a **frequency distribution** of letters in the English alphabet, it is possible to statistically determine parts of the plaintext from looking at the ciphertext alone, if the encryption does not effectively mask these frequencies

**Frequency analysis** is the study of letters or groups of letters contained in a ciphertext in an attempt to partially reveal the message

**Brute force attack:** 26 possible keys since English has 26 letters. **Shortcut attack:** The most frequent letter in English is e, so you might guess that g = e + k

[Image Description: A bar chart showing the relative frequency (in percent) of letters in the English language. The vertical axis represents "Relative Frequency (in percent)" from 0 to 12.7. The horizontal axis lists letters of the alphabet.

The most frequent letters, in descending order, are: e, t, a, o, i, n, s, h, r, d, l, c, u, m, w, f, g, y, p, b, v, k, j, x, q, z.
The letter 'e' has the highest frequency, around 12.7%.
The frequencies generally decrease across the alphabet, with letters like 'j', 'x', 'q', 'z' having very low frequencies.]

---

## 3. Asymmetric cryptography

---

## Asymmetric key cryptography

Until mid 20th century, cryptography relied on the **symmetric key paradigm** where the **same key can be used by the sender and the receiver for encryption and decryption**

However, **sharing the key is difficult, risky and impractical** if there is a whole network who need to communicate at long distance. The **key distribution problem** led Alan Turing and his team to break the Enigma machine, a cypher devise employed by Nazi Germany during World War II

[Image Description: Two images related to Alan Turing and the Enigma machine.

**Left Image:** A movie poster for "THE IMITATION GAME," featuring Benedict Cumberbatch and Keira Knightley. The tagline reads: "THE TRUE ENIGMA WAS THE MAN WHO CRACKED THE CODE". The image also shows a person (presumably Benedict Cumberbatch as Alan Turing) interacting with a large, complex mechanical computing machine.

**Right Image:** A black and white photograph of Alan Turing, a young man, looking directly at the viewer. Behind him, a large, intricate mechanical device, likely a part of the Bombe machine used to decipher Enigma messages, is visible.]

Source: thecollector.com

---

## Asymmetric key cryptography

In the 1970s, researchers proposed to use different keys for encryption and decryption called **asymmetric key cryptography**

It relies on two linked keys called **public-key infrastructure:** the **public key** is used to **encrypt** text while the **secret key** is used to **decrypt** cyphertext

A sender can use the receiver's **public key**, available to all, to encrypt the message, while the receiver can use her **secret (or private) key** to decrypt it

Conversely, the sender can use her **secret key to sign a message**, which anyone can verify by applying her **public key**

---

## Asymmetric key cryptography: encryption/decryption paradigm

[Image Description: A flowchart illustrating the asymmetric key encryption and decryption process, involving Alice/Anyone, Bob, and Charlie (an adversary).

1.  **Key Generation (Implicit):** Two distinct key icons are shown at the top: "Bob's Public Key" (an open key) and "Bob's Secret Key" (a closed key).
2.  **Encryption (Alice/Anyone):** "Alice or Anyone" starts with "Plaintext". "Bob's Public Key" points to the encryption process for this plaintext. The output is "Ciphertext".
3.  **Transmission:** The "Ciphertext" is transmitted.
4.  **Decryption (Bob):** The "Ciphertext" is received by Bob's decryption process. "Bob's Secret Key" points to this process. The output is "Plaintext," which is then received by "Bob".
5.  **Adversary (Charlie):** "Charlie" is depicted as an oval below the transmission of "Ciphertext," with an arrow pointing from the "Ciphertext" flow to "Charlie."
    *   Text below Charlie: "Attempt to decrypt without key and possibly replace it with a forged one"

This diagram shows that a public key is used for encryption by anyone, but only the corresponding secret key can decrypt the message.]

---

## Asymmetric key cryptography: encryption/decryption paradigm

1) Bob generates a **secret key** _sk_ and a **public key** _pk_:

(_sk, pk_) := generatekeys();

2) Alice applies the encryption method, which uses her message and **Bob's _pk_** to generate a cipher:

_cipher_ := encrypt (_pk, message_);

3) Bob applies the decryption method which uses the cipher, and his _sk_ to get the plaintext:

_message_ := decrypt (_sk, message_).

The private key must only be known to the user, while the public key is made available to everyone. By encrypting a message with the public key of the recipient, the sender allows **only the recipient to decrypt** the ciphertext with the secret key

---

## Asymmetric key cryptography: digital signature algorithm

[Image Description: A flowchart illustrating the asymmetric key digital signature process, involving Alice, Bob/Anyone, and Charlie (an adversary).

1.  **Key Generation (Implicit):** Two distinct key icons are shown at the top: "Alice's Secret Key" (a closed key) and "Alice's Public Key" (an open key).
    *   Text above Alice's Secret Key: "Secret key is used to sign the message (hash) and verify the sender"
    *   Text above Alice's Public Key: "Public key is used to check signature is from sender"
2.  **Signing (Alice):** "Alice" starts with "Plaintext". "Alice's Secret Key" points to the signing process. The output is "Signed text".
3.  **Transmission:** The "Signed text" is transmitted.
4.  **Verification (Bob/Anyone):** The "Signed text" is received by a verification process. "Alice's Public Key" points to this process. The output is "Plaintext," which is then received by "Bob or Anyone".
5.  **Adversary (Charlie):** "Charlie" is depicted as an oval below the transmission of "Signed text," with an arrow pointing from the "Signed text" flow to "Charlie."
    *   Text below Charlie: "Attempt to create a forged message and pretend that Alice signed it"

This diagram shows that Alice uses her secret key to sign, and anyone (Bob) can use Alice's public key to verify the signature.]

---

## Asymmetric key cryptography: digital signature algorithm

1) Alice generates a **secret key** _sk_ and a **public key** _pk_:

(_sk, pk_) := generatekeys();

2) Alice applies the sign method, which uses a message and her _sk_ to generate a signature:

_sig_ := sign (_sk, message_);

3) Bob verifies if the signature is valid using a message, a signature and Alice's _pk_:

_isValid_ := verify (_pk, message, sig_).

A signature can be uniquely associated with a public key, preventing Charlie from forging message. The senders' secret key can be used as **identity**, confirming that the origin of the message. In theory, Alice can sign a message; in practice, **she signs a shorten version called hash**

---

## Asymmetric key cryptography: digital signature algorithm

[Image Description: A detailed flowchart illustrating the digital signature algorithm with hash functions, involving Alice, Bob, and a channel.

**Alice's Side (Sender):**
1.  **Message Input:** A document with "message m".
2.  **One-way function:** "hash function y = H(m)" box, leading to a fingerprint icon labeled "Digital fingerprint" and "hash value". This represents creating the hash.
3.  **Encryption/Signing:** A key icon labeled "private key" points to an "encryption" process, which uses the "Digital fingerprint" (hash value) and "Alice includes her DS in the message using her private key and sends it to Bob." The output is a "DS" (digital signature).
4.  **Digitally Signed Message:** The "message m" and the "DS" are combined into a "digitally signed message".
5.  **Channel:** This combined message is sent through a "channel".

**Bob's Side (Receiver):**
1.  **Received Message:** The "digitally signed message" (message m and DS) is received.
2.  **DS Verification:** "Bob verifies the signature using Alice's public key." A key icon labeled "public key" points to a "decryption" process which uses the "DS" from the message. The output is a "hash value 1" (a fingerprint icon).
3.  **Hash Generation:** Independently, the received "message m" is passed through "Bob uses the same one-way function used by Alice to generate the digital fingerprint of the original message," i.e., "hash function y = H(m)". The output is a "hash value 2" (a fingerprint icon).
4.  **Comparing System:** A "comparing system" checks if "hash value 1 = hash value 2".

This diagram visually explains how a digital signature, using hash functions and asymmetric keys, provides integrity and authentication.]

---

## Symmetric vs Asymmetric Cryptography

| Property           | Symmetric Encryption                                                                                                   | Asymmetric Encryption                                                                                                                                  |
| :----------------- | :--------------------------------------------------------------------------------------------------------------------- | :----------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Number of Keys** | 1                                                                                                                      | 2                                                                                                                                                      |
| **Key Protection** | The single key must be kept secret.                                                                                    | One key (private key) must remain secret; the other (public key) can be freely shared.                                                                 |
| **Best Uses**      | Secrecy and integrity of individual blocks of data, messages, or files.                                                | Key exchange, authentication, and establishing secure communication channels.                                                                          |
| **Key Distribution** | Must occur **out-of-band** (via a separate, secure method outside the primary network).                              | Public key can be shared freely; private key must be kept secure.                                                                                      |
| **Speed**          | Very fast.                                                                                                             | Slower (approximately 1,000-10,000 times slower than symmetric encryption).                                                                            |

---

## Primes, modular arithmetic, and one-way functions

It should not be possible to deduce the plaintext from knowledge of the ciphertext and the public key (encryption needs to be a “**one-way function**"). This is based on number theory and modular arithmetic

A **prime number** is a whole number with only two factors: 1 and itself (e.g., 2, 7, 23, 127). **Modular arithmetic** involves performing operations not on a line but on a circle, where values remain less than a fixed number called the **modulus**

**Example:** 39/7 is equal to 5.57 in standard arithmetic but assuming **modulus = 7** then 39/7= 5 with a **remainder of 4** thus notation would be **39 mod 7 = 4**. Other examples 7 mod 7 = 0 and 8 mod 7 = 1

Modular arithmetic is used in cryptography as it naturally forms **groups, rings, and fields**, which are fundamental building blocks of most modern public-key cryptosystems

---

## Primes, modular arithmetic, and one-way functions

**Integer factoring problem:** Computational difficulty of factoring large composite integers into their prime factors. This problem becomes exponentially harder as the size of the integers increase

**Discrete logarithm problem:** Given a number _a_ and a prime number _n_, the function _f(b) = a^b mod n_ is a one-way function as calculating _b_ is hard, especially as _n_ gets really large (say 100 digits long)

Using powers of prime numbers in modular arithmetic does not produce systematically bigger results, which is useful for cryptography as it makes the process of decryption very complex

---

## Trapdoor functions & RSA algorithm

**One-way functions** are easy to compute but very difficult to compute their inverse functions. Thus, having data _b_ it is easy to calculate _f(b)_ but, on the other hand, knowing the value of _f(b)_ it is quite difficult to calculate the value of _b_

One-way functions are used in **pseudorandom generators, authentication of messages and digital signatures** allowing two individuals to publicly exchange information without anyone else being able to figure out the message

In 1977, MIT researchers **Rivest, Shamir and Adleman (RSA)** proposed an algorithm using a **trapdoor function**, easy to compute in one direction, yet difficult to compute in the opposite direction **unless additional information is provided**

An RSA user creates and publishes a public key based on **two large prime numbers, along with an auxiliary value**. The **prime numbers are kept secret**. Messages can be encrypted by anyone, via the public key, but can only be **decoded by someone who knows the prime numbers**

[Image Description: A diagram illustrating a "trapdoor function".
*   Two sets, "A" and "Q", are shown with an arrow connecting them.
*   The label "M: A → Q" indicates a mapping from set A to set Q.
*   The arrow from A to Q is labeled "easy", representing the forward computation _M(x)_. An element _x_ from set A maps to _M(x)_ in set Q.
*   A reverse arrow (dashed) from Q back to A is labeled "hard", indicating that computing the inverse function is difficult.
*   Below the hard reverse arrow, text says "easy given t", implying that with a specific "trapdoor" information _t_, the reverse computation becomes easy.

This visual explains the core concept of a trapdoor one-way function, where one direction is easy to compute, but the reverse is hard unless a secret piece of information (the trapdoor) is known.]

Source: Goswami and Chakraborty (2019)

---

## Example: RSA encryption-decryption algorithm

**Integer Factorization Problem:** Difficulty of factoring _n_ into its prime components _p_ and _q_

**Key Generation:**
*   RSA generates two large prime numbers, _p_ and _q_, and computes _n = p × q_ (modulus)
*   The **public key** includes _n_ and an exponent _e_, while the **private key** includes _n_ and an exponent _d_

**Encryption:**
*   The sender encrypts message _M_ (converted into numeric value) using the **public key**: _C_ is the ciphertext

_C = M^e mod n_

**Decryption:**
*   The recipient decrypts _C_ using the **private key**:

_M = C^d mod n_

**One-Way Function:** Computing is straightforward, but reversing it (without the private key _d_) is computationally infeasible for large _n_

The value _d_ is chosen such that _e · d = 1 mod ø(n)_, where _ø(n)_ is Euler's totient function

---

## Example: RSA encryption-decryption algorithm

Let _n_ be the product of two primes _n = pq_. Select a special number _e_ using the greatest common divisor (gcd). Publish the pair of numbers (_n, e_).

The private key _d_ is derived from _p, q_ and _e_. It is the unique number less than _ø(n)_ that when multiplied by _e_ gives you 1 modulo _ø(n)_. Denote the message and the cyphertext as _m_ and _c_. The algorithm proceeds as follows:

1) Bob chooses secret primes _p_ and _q_, and sets _n = pq_;
2) Bob chooses _e_ with gcd(_e, ø(n)_) = 1;
3) Bob computes _d_ so that _de = 1 mod ø(n)_;
4) Bob makes _n_ and _e_ public but keeps _p, q,_ and _d_ secret;
5) Alice encrypts _m_ as _c = m^e mod n_;
6) Alice sends Bob _c_;
7) Bob computes _m = c^d_ and recovers Alice's message _m_.

For a full treatment, consider the example on page 95 which uses the following parameters:

_p = 601, q = 7, n = 4207 = 601 × 7,_
_ø (n) = 3600 = 600 × 6, e = 1463, d = 1127,_
_1463 × 1127 mod 3600 = 1._

---

## Elliptic curve cryptography

Beyond **exponentiation mod n** (used in RSA encryption) alternative trapdoor functions include **discrete logarithms mod p** (El Gamal encryption) and **elliptic curves mod p**

**Modern cryptocurrencies rely on elliptic curve cryptography (ECC)**

ECC is an encryption technique that provides public-key encryption similar to RSA. While the security strength of RSA is based on very large prime numbers, **ECC uses the mathematical theory of elliptic curves to achieve the same security level with much smaller keys**

Bitcoin, Ethereum and many other protocols rely on **asymmetric cryptography to digitally sign messages**, with a valid signature being an irrefutable proof that the signer owns the secret key associated with her public key

**Cryptography proves ownership of assets** tied to a public address, enabling the secure transfer of value to another public address

---

## Elliptic curve digital signature algorithm (ECDSA)

**Secp256k1** is the elliptic curve used by Bitcoin to implement its public key cryptography. All points on this curve are valid Bitcoin public keys

_A = k × G_

When a user wishes to generate a **public key A** using their **private key _k_** (a large number), they multiply this by the **generator point _G_**, a defined point on the secp256k1 curve

Dividing a public key by the Generator Point cannot yield a private key (Discrete Log Problem)

[Image Description: A graph illustrating an Elliptic Curve Digital Signature Algorithm (ECDSA) concept.
*   The graph shows a coordinate system with X-axis from -2 to 4 and Y-axis from -6 to 6.
*   An s-shaped elliptic curve is plotted, showing a symmetrical pattern.
*   Several points and lines are marked on the curve and coordinate plane:
    *   **G:** The generator point, located at approximately (2, 2).
    *   **P=sk x G:** A point derived from the secret key and generator point, located higher up on the curve.
    *   **R=k x G:** Another point derived from a random number k and G, located at approx (0.5, 3.5).
    *   **rxP:** A line representing a calculation involving the x-coordinate of R.
    *   **sxR:** A line representing a calculation involving the x-coordinate of S (which seems to be another point, not explicitly labeled but implied by the line).
    *   **h(m) x G:** A point derived from the hash of a message and G, located at approx (1.5, -2.5).
    *   A dotted line connects P, R, and G.
    *   A horizontal line 'r' is shown near the x-axis, intersecting the rxP line.

The diagram visually represents the geometric operations on an elliptic curve that form the basis of ECDSA, particularly for generating points based on scalar multiplication.]

---

## Comparing digital signature algorithms

RSA relies on **user-supplied parameters**

ECC depends on an elliptic curve **provided by a third party** (US gov is Secp256r1) and a random secret key _k_, **chosen by the user**

A malicious third party (e.g. corrupted government) may insert **backdoors**, allowing to find secret keys associated with public addresses faster than via brute-force attack (a 128-bit key would take billions of years to brute force with current tech)

The Bitcoin protocol addresses this issue by choosing an alternative elliptic curve (**secp256k1**). This curve is so simple that the existence of a backdoor is highly unlikely

**Key length (in bit) of public-key algorithms for equivalent security levels, according to the National Institute of Standards and Technology (NIST)**

| Symmetric (bit) | RSA (bit)    | ECC (bit)    |
| :-------------- | :----------- | :----------- |
| 80              | 1024         | 160          |
| 128             | 3072         | 256          |
| 192             | 7680         | 384          |
| 256             | 15360        | 512          |

**ECC key size is smaller compared to RSA**

---

## Issues with Asymmetric Cryptography

**RSA:** Attacks when _d_ or _e_ is very small or if the message is sent to receivers with the same low _e_. The attacker tries to either determine the key or decrypt without knowing the private key

**Randomness:** Key generation and encryption relies heavily on high-quality random number generators. Weak or predictable randomness can lead to vulnerabilities (e.g., predictable RSA keys)

**Computational costs and scalability:** Public key encryption and decryption are expensive and slow operations

**Quantum computing threats:** Algorithms like Shor's Algorithm could render RSA, ECC, and similar systems insecure by efficiently solving problems like integer factorization and discrete logarithms

---

## 2025-2035: The race to quantum resistance

[Image Description: A diagram comparing "Non-quantum resistant" and "Quantum resistant" cryptographic methods.

**Non-quantum resistant (left side, purple icons):**
*   **RSA encryption:** Represented by an open key icon.
*   **Diffie-Hellman key exchange:** Represented by two interlocking key icons.
*   **Elliptic curve cryptography:** Represented by an s-shaped curve with a crossing point.

**Quantum resistant (right side, green icons):**
*   **Hash-based cryptography:** Represented by a hashtag (#) symbol.
*   **Lattice-based cryptography:** Represented by a grid of dots.
*   **Code-based cryptography:** Represented by a pattern of binary digits (010101 / 101010 / 010101).

The diagram visually categorizes cryptographic algorithms based on their resilience to quantum attacks, highlighting the shift towards quantum-resistant solutions.]

Source: BIS 2023 Project Tourbillon

---

## Breaking blockchain encryption (ECDSA-256, RSA-2048)

[Image Description: A scatter plot titled "Breaking blockchain encryption (ECDSA-256, RSA-2048)" that maps "Logical Qubits" (Y-axis) against "Logical Operations (Gates)" (X-axis) to show the computational requirements for breaking different cryptographic targets.

**Axes:**
*   **Logical Qubits (Y-axis):** Logarithmic scale from 10 to 200K.
*   **Logical Operations (Gates) (X-axis):** Logarithmic scale from 500 to 10Q (10 Quintillion).

**Data Points:**
*   Various colored circles represent "Other Target" (grey), "Achieved Milestone" (black), and "Blockchain Encryption Target" (red with an 'X' or large red circles).
*   **Achieved Milestones (black circles):** Show historical progress in quantum computing.
*   **Blockchain Encryption Targets (red circles with 'X' or large red circles):**
    *   There's a cluster of red 'X' circles (indicating blockchain encryption targets) around 1K-10K Logical Qubits and 1M-1B Logical Operations.
    *   A prominent dashed grey rectangle labeled "Blockchain Threat Zone" encompasses these red 'X' targets, extending to higher logical qubits and operations.
    *   Specific large red circles likely represent ECDSA-256 and RSA-2048, falling within this threat zone.

**Interpretation:** The chart visualizes the gap between current quantum computing capabilities (achieved milestones) and the computational power needed to break blockchain encryption (threat zone), suggesting that as quantum computers advance, they could reach the "Blockchain Threat Zone".]

Source: Cambridge Centre for Alternative Finance

---

## 2025-2035: The race to quantum resistance

[Image Description: Three news snippets highlighting the focus on quantum resistance in the cryptocurrency space.

**Top Left - Bitcoin.com News:**
Headline: "Fixing BTC's Quantum Issue Tops All Bitcoin Development Priorities, Says Willy Woo"
Snippet: "Quantum risk is emerging as a decisive hurdle for bitcoin's institutional future as sovereign investors weigh long-term resilience, pushing gold and BTC into sharper focus amid debt cycles, macro uncertainty, and geopolitical realignment, according to on-chain analyst Willy Woo."

**Top Right - CoinDesk:**
Headline: "Vitalik Buterin lays out 'walkaway test' for a quantum safe Ethereum"
Snippet: "Buterin emphasizes the importance of quantum resistance and scalability, aiming for the Ethereum blockchain to handle thousands of transactions per second."
Publishing Info: By Shaurya Malwa | Edited by Sheldon Reback, Updated Jan 12, 2026, 3:00 p.m., Published Jan 12, 2026, 1:15 p.m.

**Bottom Left - SOLANA logo with text:**
Headline: "+ LATEST: Solana developers have created a quantum-resistant vault on the Solana blockchain to protect user funds from potential threats posed by quantum computers."
Snippet: "The Solana Winternitz Vault is optional, meaning Solana users will need to choose to store their funds in the Winternitz vaults to be quantum-proof."

The page indicates a strong and ongoing effort across major cryptocurrencies to develop quantum-resistant solutions.]

---

## 4. Hash functions, Merkle trees and hash pointers

---

## Cryptographic hash functions

**Cryptographic hash functions** are one-way functions that take any digital input and produce a fixed-length output (e.g., 256 bits long). They are used as integrity checks to detect changes in data. The output of a cryptographic hash function is called a **hash or digest**

It is practically impossible to find another input with the same hash (**collision resistance**). Hash functions reduce the computational burden of cryptographic operations, enabling the **digital signing of the hash of a message** rather than the message itself

Public key signature algorithms like RSA and ECC DSA are slow and generate outputs the same size as the input, making it more efficient to first hash the message and then sign its short hash

A hash is like a **fingerprint**: it reveals nothing about the owner, but the owner can easily prove its authenticity as it is nearly impossible for another person to have the same fingerprint

---

## Cryptographic hash functions

Suppose you want to create a cryptographic hash of your favorite cat picture. The return value is its **hash**. It should not be possible to reconstruct the cat picture from the hash

[Image Description: A diagram illustrating the process of cryptographic hashing.

**Input (Left):**
*   An image of a cute cat's face is shown.
*   Below it, text reads: "Cat.jpg 1.21 MB".

**Process (Middle):**
*   An arrow points from the input to a box labeled "ONE WAY Cryptographic hash function". This signifies that the function is one-way.

**Output (Right):**
*   An arrow points from the hash function box to the output.
*   Text reads: "Hash" followed by a long hexadecimal string:
    *   `dee6a5d375827436ee4b47a`
    *   `930160457901dce84ff0fac`
    *   `58bf79ab0edb479561`
*   Below the hash, a description states: "256-bit binary string (32 bytes) often represented in hexadecimal number (64 digits) for readability".

The diagram visually demonstrates how a digital input (cat picture) is transformed into a fixed-length, unique hash output via a one-way cryptographic hash function.]

Source: manning.com

---

## Cryptographic hash functions

Hash functions are used to verify data against intentional or unintentional modifications (via checksum). They are also used for storing data efficiently, in hash tables

Data can be accessed by finding hash values. It is easy to compute their values based on input data but **having only a hash value one can't determine the original input sequence**

[Image Description: A diagram illustrating the properties of cryptographic hash functions, specifically fixed output size and avalanche effect.

**Left Side (Inputs):**
*   **Same inputs (1):** Two arrows labeled "Hello!" point to the hash function.
*   **Slightly different inputs (2):** An arrow labeled "Hello!" points to the hash function.

**Middle (Hash Function):**
*   A central box labeled "Cryptographic hash function SHA-256".

**Right Side (Outputs):**
*   **Output for "Same inputs (1)":** Two identical hexadecimal strings are shown:
    *   `334d016f755cd6dc58c53a86e1`
    *   `83882f8ec14f52fb05345887c8`
    *   `a5edd42c87b7`
    *   This is followed by "Same hash (1)".
*   **Output for "Slightly different inputs (2)":** A different hexadecimal string is shown:
    *   `185f8db32271fe25f561a6fc93`
    *   `8b2e264306ec304eda518007d1`
    *   `764826381969`
    *   This is followed by "Totally different hash (2)".
*   Below the hashes, a description states: "256-bit / 32 bytes hexadecimal number of 64 digits".

The diagram effectively shows that identical inputs produce identical hashes, while even a slight change in input produces a completely different hash (avalanche effect), all resulting in a fixed-size output.]

Source: manning.com

---

## Properties of Cryptographic Hash Functions:

**Deterministic:** The same input will always produce the same hash
**Avalanche Effect:** Even a small change in the input will produce a completely different hash
**Fixed Output Size:** The hash is always of the same size, regardless of the input length (e.g. 256 bits for SHA-256)
**Pre-image Resistance:** Finding an input that produces a specific hash is computationally infeasible, requiring trial-and-error (brute force)

**Secure Hash Algorithm (SHA)** refers to a set of cryptographic hash functions considered secure and published by the US National Institute of Standards and Technology (NIST)

**SHA-2** is a set of cryptographic hash functions designed by the US National Security Agency (NSA) first published in 2001

---

## Secure hash algorithm (SHA)

Bitcoin employs **SHA-256**, which maps an arbitrary string into a 256-bit (32 bytes) hash value, typically represented as a **hexadecimal number of 64 digits**. In the Bitcoin protocol and most other crypto, **inputs are always hashed twice** as a safety mechanism

_x → y = SHA256 (x) → z = SHA256 (y)_

**Double hashing** is used in **block hashing** (SHA-256 twice for block headers), **address generation** (public key hashed with SHA-256 and RIPEMD-160), and **transactions** (transaction IDs hashed twice with SHA-256)

Although no significant attack on SHA-2 had been demonstrated, in 2012, **Keccak** was announced as the winner for the new **SHA-3** family, which have been **adopted by the Ethereum network**

---

## Merkle tree

**Merkle-Damgård Construction:** Way of processing large input data of varying sizes efficiently
**Merkle Tree:** Data structure that compresses information about multiple transactions into a single **Merkle root**, enabling efficient proof of inclusion for any transaction in the tree

[Image Description: A hierarchical tree diagram representing a Merkle tree.

*   **Root:** At the top, "Root r = H (n0 || n1)" indicating the Merkle root is the hash of the concatenation of its child hashes.
*   **First Level (Children of Root):**
    *   "n0 = H (n00 || n01)"
    *   "n1 = H (n10 || n11)"
*   **Second Level (Children of n0 and n1):**
    *   "n00 = H (tx00)"
    *   "n01 = H (tx01)"
    *   "n10 = H (tx10)"
    *   "n11 = H (tx11)"
*   **Leaves (Bottom Level):**
    *   "tx00"
    *   "tx01"
    *   "tx10"
    *   "tx11"

Each node in the tree is a hash, and non-leaf nodes are hashes of the concatenation of their child nodes' hashes. The leaf nodes are hashes of individual transactions (tx00, tx01, etc.).]

**Usage in Blockchain Protocols:** Verify transaction membership. Both Bitcoin and Ethereum use Merkle trees for transaction verification, hash of transactions are traced from leaves to the Merkle root

---

## The architecture of Merkle tree in blockchain

**Hash pointers** chaining blocks of data together linking the past with the present, **any change in previous blocks will change the hash to a new one**

[Image Description: A diagram illustrating the architecture of Merkle trees within a blockchain, showing how blocks are chained together using hash pointers.

The diagram displays three sequential blocks: "Block Header n", "Block Header n+1", and a partial "Prev Hea" (presumably the header of block n+2).

**For "Block Header n" and "Block Header n+1":**
Each block header contains:
*   "Previous Block Header Hash" (an arrow points from the previous block's hash to this field)
*   "Timestamp"
*   "Merkle Root"
*   "Nonce"

Below each block header, there is a Merkle tree structure:
*   The "Merkle Root" points down to the root of the tree.
*   Nodes are labeled "Hash 0-1", "Hash 2-3", "Hash 0", "Hash 1", "Hash 2", "Hash 3".
*   The leaf nodes are individual "Transactions" labeled "Tx0", "Tx1", "Tx2", "Tx3".
*   Arrows indicate how hashes are computed upwards (e.g., Hash 0 and Hash 1 combine to form Hash 0-1).

**Chaining:**
*   An arrow from the "Block Header n" points to the "Previous Block Header Hash" of "Block Header n+1".
*   Similarly, an arrow from "Block Header n+1" points to the "Prev Hea" of the subsequent block.

**Impact of Changes:** The diagram implies that if any transaction (Tx) in a block is altered, its hash will change, which will propagate up the Merkle tree to the Merkle Root, then to the block header hash, and subsequently affect all future blocks in the chain, highlighting the immutability property of blockchains.]

---

## Summary

**Cryptography** is a mechanism for maintaining the **integrity of computerized record keeping**, making it a foundational tool for building financial and non-financial applications

**Symmetric cryptography** is essential for storing data in a database while **asymmetric cryptography** is the primary instrument to transact in open environments like the internet

**Public-key infrastructure**, which includes public/secret key pair creation, distribution and usage, provides a robust framework for building distributed applications, such as cryptocurrencies and blockchains

For transactional purposes, a **digital signature** is the main instrument. **Hash functions** are particularly useful because they can compress messages efficiently by using hashes that can be included into a **Merkle tree**. These are the building blocks of **peer-to-peer distributed ledgers and digital currencies**

---

## Next Lecture

*   Cybersecurity
*   Digital wallets
*   Key derivation & management
*   Custody