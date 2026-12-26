# <p align="center"> Asymmetric Cryptography & RSA </p>

## Hybrid Encryption (Key Exchange)
Asymmetric encryption is mathematically heavy and significantly slower than symmetric encryption. In practice, systems use **hybrid encryption**:
* **Asymmetric encryption** is used once at the start of a session to securely negotiate and share a symmetric key.
* **Symmetric encryption** is then used for the rest of the communication to maintain high speed.

### The Padlock Analogy
| Analogy Component | Cryptographic Equivalent | Role |
| :--- | :--- | :--- |
| **Secret Code** | Symmetric Cipher & Key | Used for fast, ongoing private communication. |
| **Open Padlock** | Public Key | Shared openly; anyone can use it to lock (encrypt) data. |
| **Padlock's Key** | Private Key | Kept strictly secret; only the owner can unlock (decrypt) data. |

> **Real-World Note:** Simply encrypting with a public key does not prove *who* sent you the lock. In real-world TLS/HTTPS, **Digital Signatures** and **Certificates** are used alongside this process to verify identity.

---

# <p align="center"> RSA </p>
**RSA** is an asymmetric encryption algorithm that allows secure data transmission over insecure networks. 

### The Core Math: Prime Factorization
RSA relies on a **trapdoor function**—an operation that is easy to compute in one direction, but practically impossible to reverse without secret information:
* **Easy:** Multiplying two massive prime numbers together ($p \times q = n$).
* **Hard:** Taking the resulting product ($n$) and figuring out which two prime numbers were multiplied to create it.
* In real-world implementations, $p$ and $q$ are at least **300 digits long** each, producing a modulus ($n$) of over **600 digits**, which modern computers cannot factorize in a reasonable timeframe.

### Step-by-Step RSA Algorithm
1. **Choose Primes:** Pick two distinct prime numbers, $p$ and $q$ (e.g., $p = 157$, $q = 199$).
2. **Compute Modulus ($n$):** Multiply them together:
   $$n = p \times q = 31243$$
3. **Compute Totient ($\phi(n)$):** Calculate the count of numbers from $1$ to $n$ that share no common factors with $n$:
   $$\phi(n) = (p - 1)(q - 1) = 156 \times 198 = 30888$$
4. **Select Public Exponent ($e$):** Pick an integer $e$ that is coprime to $\phi(n)$ (shares no factors other than 1), such as $e = 163$.
5. **Calculate Private Exponent ($d$):** Find $d$ such that $(e \times d) \bmod \phi(n) = 1$. Here, $d = 379$.
6. **Key Pair Generation:**
   * **Public Key:** $(n, e) = (31243, 163)$ — *Used to encrypt.*
   * **Private Key:** $(n, d) = (31243, 379)$ — *Used to decrypt.*
7. **Encryption & Decryption:**
   * **Encrypting plaintext ($m = 13$):** 
     $$c = m^e \bmod n = 13^{163} \bmod 31243 = 16341$$
   * **Decrypting ciphertext ($c = 16341$):** 
     $$m = c^d \bmod n = 16341^{379} \bmod 31243 = 13$$

---

 
### Standard CTF Variables
When solving RSA challenges, problems almost always use these exact variable names:
* `p`, `q` — The two secret prime numbers.
* `n` — The modulus ($p \times q$).
* `e` — The public exponent (commonly `65537` in real-world/CTF setups).
* `d` — The private exponent.
* `m` — The original plaintext message (converted to an integer).
* `c` — The encrypted ciphertext.

### Common Attack Tools
* **RsaCtfTool:** Automated tool for attacking weak RSA implementations (small $e$, factorable $n$, Wiener's attack, etc.).
* **rsatool:** Useful for generating private keys when given $p$, $q$, and $e$.


# <p align="center"> Diffie-Hellman Key Exchange </p>

## Overview
Diffie-Hellman (DH) key exchange lets two parties establish a shared secret over an insecure channel without a pre-existing shared secret or exposing the key to eavesdroppers[cite: 5]. The resulting secret can then be used as a symmetric encryption key[cite: 5].

## Core Intuition
* **Paint-mixing analogy:** Alice and Bob share a base color, mix in their private colors, swap mixtures, and add their own private color again; observers see only the mixtures and cannot separate them[cite: 5].
* **Assumptions:** Combining secrets is practically irreversible, and combination order does not affect the final result[cite: 5].

## Protocol Walkthrough
1. **Public parameters:** Agree on prime $p$ and generator $g$ (example: $p = 29$, $g = 3$)[cite: 5, 6].
2. **Private keys:** Alice picks $a = 13$; Bob picks $b = 15$ (never shared)[cite: 5, 6].
3. **Compute public keys:** Alice computes $A = g^a \bmod p = 19$; Bob computes $B = g^b \bmod p = 26$[cite: 5, 6].
4. **Exchange:** Send $A$ and $B$ over the channel[cite: 5, 6].
5. **Shared secret:** Alice computes $B^a \bmod p = 10$ and Bob computes $A^b \bmod p = 10$, matching $g^{ab} \bmod p$[cite: 5, 6].

## Quick Calculation Reference
* **Public keys:** Alice uses $g^a \bmod p$; Bob uses $g^b \bmod p$[cite: 6].
* **Shared secret:** Alice uses $B^a \bmod p$; Bob uses $A^b \bmod p$[cite: 6].
* **CLI helper:** Use Python's `pow(base, exponent, modulus)` rather than basic calculators to avoid rounding errors (for example, `python3 -c "print(pow(3, 13, 29))"`)[cite: 6].

## DH + RSA in Real Systems
* **DH:** Handles key agreement[cite: 6].
* **RSA:** Supports digital signatures, authentication, and identity verification to help counter man-in-the-middle attacks[cite: 6].
* **Security note:** Example values are intentionally small; production deployments require much larger parameters[cite: 5, 6].
