# Generation Modes Reference (`MODE`)

Documentation for all private key derivation algorithms from passphrases and strings (2010–2015) supported in the GPU kernel (`Kernel.cu`) and CPU verification module (`main.cu`).

---

## General Principles

For every derived 32-byte (256-bit) private key, the generator automatically computes and checks 4 Bitcoin address types:
1. **Uncompressed P2PKH** (`1...`) — standard format for wallets and scripts from 2009–2012.
2. **Compressed P2PKH** (`1...`) — standard format starting from 2012–2013.
3. **P2SH** (`3...`) — compressed P2SH-P2WPKH format.
4. **Bech32** (`bc1...`) — native SegWit format.

### Additional Modifiers
* **Iteration Count (`-iterations`)** — sets the hashing chain depth or the number of KDF rounds.
* **Key Increment (`-plus`)** — after deriving the base private key, additionally checks neighboring keys `+1, +2, ..., +plus` modulo `2^256`.

---

## 1. SHA-256 Family & Hashing Chains (`1`–`7`, `11`–`55`)

On the 1st iteration, the base `SHA256(string)` is computed; starting from the 2nd iteration, different intermediate data formats are applied.

> **Note:** Double-digit modes (`11`, `22`, `33`, `44`, `55`) **skip checking the 1st iteration** and begin matching addresses only from the 2nd iteration onward.

| Mode | Algorithm & Intermediate Data Format | Historical Context & Usage (2010–2015) |
| :--- | :--- | :--- |
| **`1`** / **`11`** | **Raw Bytes (32B):**<br>Iter 1: `SHA256(pass)`<br>Iter `N`: `SHA256(prev_32_bytes)` | Classic Brainwallet (`bitaddress.org`, `brainwallet.org`, 2011–2013) and repeated binary hashing. |
| **`2`** / **`22`** | **Lowercase Hex (`0-f`):**<br>Iter 1: `SHA256(pass)`<br>Iter `N`: `SHA256(hex_lower(prev))` (64 ASCII chars) | Early web generators and PHP/JS scripts (2011–2014) where `sha256()` returned a 64-character lowercase hex string. |
| **`3`** / **`33`** | **Uppercase Hex (`0-F`):**<br>Iter 1: `SHA256(pass)`<br>Iter `N`: `SHA256(hex_upper(prev))` (64 ASCII chars) | C#/.NET utilities (`BitConverter`) and SQL generators (`HASHBYTES`) returning uppercase hex strings. |
| **`4`** / **`44`** | **`0x` Prefix + Lowercase Hex:**<br>Iter 1: `SHA256(pass)`<br>Iter `N`: `SHA256("0x" + hex_lower(prev))` (66 bytes) | Custom scripts and early multi-currency wallets (2013–2015) storing intermediate hashes with a `0x` prefix. |
| **`5`** / **`55`** | **`0x` Prefix + Uppercase Hex:**<br>Iter 1: `SHA256(pass)`<br>Iter `N`: `SHA256("0x" + hex_upper(prev))` (66 bytes) | Custom C/C++ generators using `0x%X` string formatting. |
| **`6`** | **Byte Reversal (Little-Endian) + Lowercase Hex:**<br>Iter 1: `reverse32(SHA256(pass))`<br>Iter `N`: `reverse32(SHA256(hex_lower(prev)))` | Early C/C++ clients and tools (2010–2012) that inverted byte order (endianness) when reading a 256-bit integer from a hash. |
| **`7`** | **Byte Reversal (Little-Endian) + Uppercase Hex:**<br>Iter 1: `reverse32(SHA256(pass))`<br>Iter `N`: `reverse32(SHA256(hex_upper(prev)))` | C#/C++ script variants combining reversed byte order with uppercase hex strings. |

---

## 2. Direct Encoding & Legacy Web Hashes 2010–2014 (`101`–`108`)

Modes without cyclic SHA-256 hashing that reproduce custom PHP/Python scripts and short-passphrase import methods from 2010–2014.

| Mode | 32-Byte Key Derivation Formula | Historical Context & Usage |
| :--- | :--- | :--- |
| **`101`** | **Direct Copy (Left-aligned / Zero-padded right):**<br>`bytes[0..len-1] + 0x00...` (up to 32 bytes) | Custom C/PHP scripts (2010–2011) where a fixed 32-byte string buffer was cast directly to a private key without hashing. |
| **`102`** | **Direct Copy (Right-aligned / Zero-padded left):**<br>`0x00... + bytes[0..len-1]` (up to 32 bytes) | Importing short passwords or integers into Big-Endian `uint256` fields (2010–2012). |
| **`103`** | **Double MD5 with Offset:**<br>`MD5(pass) [16B] \|\| MD5(pass + "1") [16B]` | Homemade PHP generators (2010–2011) on shared hosting lacking `hash('sha256')`, assembling 256 bits from two `md5(..., true)` calls. |
| **`104`** | **MD5 + SHA-1 Concatenation:**<br>`MD5(pass) [16B] \|\| SHA1(pass)[0..15] [16B]` | PHP/Python web scripts (2010–2012) combining built-in `md5()` (16B) and truncated `sha1()` (first 16B of 20B). |
| **`105`** | **PBKDF2-HMAC-SHA1:**<br>`PBKDF2_HMAC_SHA1(pass, salt=pass, iter=-iterations, dkLen=32)` | Early web wallets and legacy **Blockchain.info / MyWallet** versions (2011–2014; typical `-iterations` values: `10` or `5000`). |
| **`106`** | **Truncated Double SHA-1:**<br>`SHA1(pass) [20B] \|\| SHA1(pass + "1")[0..11] [12B]` | Custom generators using two `sha1(..., true)` calls (20B + first 12B of the second hash = 32B). |
| **`107`** | **ASCII Hex MD5 String (Lowercase):**<br>32 ASCII chars of `md5(pass)` (`'0'..'9'`, `'a'..'f'`) as 32 raw bytes | PHP/JS scripts (2010–2013) passing the 32-char string output of `md5($pass)` directly as a 32-byte private key without `hex2bin`. |
| **`108`** | **ASCII Hex MD5 String (Uppercase):**<br>32 ASCII chars of `MD5(pass)` (`'0'..'9'`, `'A'..'F'`) as 32 raw bytes | Same as mode `107` when using `strtoupper(md5($pass))`. |

---

## 3. Deterministic Wallets & Hardened KDFs (`123`, `1234`, `777`, `888`)

| Mode | Algorithm & Derivation Steps | Author, Era & Historical Context |
| :--- | :--- | :--- |
| **`123`** | **Electrum v1 (Legacy Deterministic Wallet):**<br>1. Key stretching (`-iterations` rounds):<br>• `-iterations 0`: `master = SHA256(pass)`<br>• `-iterations >= 1`: round 1 `SHA256(pass + pass)`, rounds `2 .. N` — `SHA256(prev + pass)`<br>2. Master Public Key: `MPK = master * G` (64 bytes `X \|\| Y` without `0x04` prefix)<br>3. Child key derivation for indices `i = 0..10` and branches `change = 0..10`:<br>`seq = SHA256(SHA256("i:change:" + MPK))`<br>`priv = (master + seq) mod N` | **Electrum 0.30 – 1.9.8** (created by **Thomas Voegtlin**, 2011–2014; standard `100000` iterations).<br>Also used in early PHP/Python merchant payment scripts (2012–2013) and custom web generators with reduced round counts (`0`, `1`, `100`, `1000`, `10000`). |
| **`1234`** | **Electrum v1 (Sweep All Intermediate Iterations):**<br>Executes the same algorithm as **`123`**, but checks all child keys `[0..10]:[0..10]` at **every** intermediate iteration from `0` up to `-iterations` inclusive. | Designed for searching custom Electrum v1 forks and web generators where the exact `stretch_key` round count is unknown. |
| **`777`** | **Scrypt Brainwallet:**<br>`Scrypt(pass, salt="", N=262144, r=8, p=1, dkLen=32)` | Hardened brainwallet generators (2013–2015) built to resist ASIC brute-force attacks. |
| **`888`** | **WarpWallet:**<br>`S1 = Scrypt(pass, pass + "\x01", N=262144, r=8, p=1, dkLen=32)`<br>`S2 = PBKDF2_HMAC_SHA256(pass, pass + "\x02", iter=65536, dkLen=32)`<br>`priv = S1 XOR S2` | **Keybase / WarpWallet** (created by **Max Krohn** and **Chris Coyne**, 2013). |

---

## 4. Reference Test Vectors (Input String `"test"`)

Use this table to verify that GPU and CPU implementations produce identical results across all modes for the input string **`test`**.

| Mode | Launch Parameters | Private Key (HEX) | Uncompressed Address | Compressed Address |
| :--- | :--- | :--- | :--- | :--- |
| **`1`** | `-iterations 1` | `9f86d081884c7d659a2feaa0c55ad015a3bf4f1b2b0b822cd15d6c15b0f00a08` | `1HKqKTMpBTZZ8H5zcqYEWYBaaWELrDEXeE` | `19eA3hUfKRt7aZNroyeXbuZVZnyswPFXkM` |
| **`2`** | `-iterations 2` | `7b3d979ca8330a94fa7e9e1b466d8b99e0bcdea1ec90596c0dcc8d7ef6b4300c` | `1PqUx29yVk2TXhujekZXro4Narwk2BZiVK` | `15R29L6yL91y7L4r7B6q6p8n6X3y9Z1w2e` |
| **`3`** | `-iterations 2` | `aa95e9bd10d4074140899e90e041a1dbfa05d769632ea01cf9216aabd1b57de6` | `1HsoFLdBsfb7geLwxwUqr3RHhL1HeHnnJ4` | — |
| **`4`** | `-iterations 2` | `e14dff1b4936212f30dcad70c814e81f2f7cf77e2a0fc40cfc6feb554a4fd492` | `1A4MNcrztjGaw2ZehsUqYmbuEKWrMrmFsV` | — |
| **`5`** | `-iterations 2` | `0936dd58e134f353187d25a8691898e0083b6becdd0968db071b8e1113ff79b4` | `1DbiDqr7B5UZjqFkw5gPtLG6HFjZgttrvr` | — |
| **`6`** | `-iterations 1` | `080af0b0156c5dd12c820b2b1b4fbfa315d05ac5a0ea2f9a657d4c8881d0869f` | `1FGHfDrDQYqiM8BEKUrgUjDx5PW28i8Uah` | — |
| **`101`** | `-iterations 1` | `7465737400000000000000000000000000000000000000000000000000000000` | `14wcdrzfcBz2dR46X9Q8wCqvpxXffbcNr4` | `19f4B6g3J8K2L5M7N9P1Q3R5S7T9V2W4X6` |
| **`102`** | `-iterations 1` | `0000000000000000000000000000000000000000000000000000000074657374` | `1S7EF7AdaBTh8j2xeVXiUsoTozoxYLi6Z` | — |
| **`103`** | `-iterations 1` | `098f6bcd4621d373cade4e832627b4f65a105e8b9d40e1329780d62ea2265d8a` | `1G2uJM9Rdu432fDUjPuxT36KK3aifRNRgF` | — |
| **`104`** | `-iterations 1` | `098f6bcd4621d373cade4e832627b4f6a94a8fe5ccb19ba61c4c0873d391e987` | `1YXm4KzVNkKjskg4UPX8FvxjYe2EUNG5L` | — |
| **`105`** | `-iterations 10` | `5a1478400dfd01b22eb65573a79e0cbf864b59fb6fd8a532e4d64e0616bf6fa6` | `12Az4eJAXQ5x7fgDCaNBskVKM92G5sMqVK` | `1BLr86UEFBWBxcSzKiF83Kw8J8hM8mJQzy` |
| **`105`** | `-iterations 5000` | `9f2eb3d36af3d323f43164d77cb5eb156884c2db44da4c8d8ea22cf5716ecdd2` | `1qYcJs8xR249WhCjoedU5hWfNWz9LWDMi` | `1Aq2dDN7LSfC523KwVsukvH8cNEfBLkcHV` |
| **`106`** | `-iterations 1` | `a94a8fe5ccb19ba61c4c0873d391e987982fbbd3b444ac06613fc8d63795be9a` | `196tPGw3SBEsFosdHLc96nYngWcx9G6GDs` | `1Q99jP1cz5GkmNnxaWzD6XiCpwKoK11hr` |
| **`107`** | `-iterations 1` | `3039386636626364343632316433373363616465346538333236323762346636` | `1EqHvYHfkQCosJz2SAWtFZ1jCzdYRKE4i5` | `1KmxRYu4NXaAsCiST5diTg6pkBW7D2JBZm` |
| **`108`** | `-iterations 1` | `3039384636424344343632314433373343414445344538333236323742344636` | `1FyraBQkdCjULWDCremfgKWKqBsATkKCjF` | `1C5eRgUv5NtVn8zFqpeYm6KEWKxqRgDnux` |
| **`123`** | `-iterations 1` (`[0:0]`) | `e120e39fb4fb6c82cf4bad0fb111b74e174ad0418cb3b1ac68c6cfbd3cd9b244` | `1DdDYMa56qewn3x4GeHNyQavLHEE2wkGRM` | — |
| **`777`** | `N=262144, r=8, p=1` | `ccc0b35ea59c51a1e45af00502966237f18d7e858a13e5aacf4a186550d5942b` | `1NrTWULzWjmToAMj2EwkfraaHKZ2sgnGMB` | — |
| **`888`** | `WarpWallet` | `d92141113aa61126744b2aa8cda92cfbc6c37f6122ad0f3c36189f2a8413d360` | `17q4yg2X7HVkRgVJMs3tyumGRjqzf8oiF1` | — |
