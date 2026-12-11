# -= Brain Wallet Cracker v2.0 (12.12.2026) =-

<div align="center">
  <a href="https://t.me/cuda8" target="_blank"><img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:0d1117,50:00ff88,100:0d1117&height=200&section=header&text=Brain%20Wallet%20Craker&fontSize=60&fontColor=ffffff&fontAlignY=38&desc=The%20fastest%20and%20most%20innovative%20Multi-GPU%20program%20in%20the%20world&descAlignY=58&descSize=18&descColor=00ff88&animation=fadeIn" />
</div>

## 🚀 The fastest and most innovative Multi-GPU program in the world 🚀

## What’s new in BW v2.0
1. Multi-GPU support – each card processes its own chunk.  
2. In mask mode, it now finds the uncompressed address. The string for the detected combination has been fixed (previously it was -1).  
3. A check has been added to the rules to detect cases where identical results are produced by different rules.  
4. Code optimization for rules. Added support for complex M-type rules in hashcat that utilize memory. Significant increase in speed.  
5. A "ETA" indicator for the task has been added to many modes.  
6. The speed of reading passwords from a file has been increased: it went from 4–8M to 45–90M.  
7. Fixed the string-writing process for FOUND.txt; it now correctly records all languages.  
8. Resuming the search is now supported in many modes via Continuation.bat or Continuation.sh (no chmod required)  
9. When resuming, line skipping is accelerated 100-fold. Useful for massive files.  
10. For easier importing, private keys in HEX format have been replaced with WIF format.  
11. New search modes 110, 111, 112, 113, 114, 115, and 116 have been added.  
12. -f folder_name The program will read all files in the folder and all subfolders, line by line. It supports resuming a search.  
13. Fixed the makefile — the program no longer requests CUDA libraries after compilation. Numerous minor improvements  
14. -i dedupKey enabled (duplicate findings will be skipped within a single run).  
-i adr.txt - addresses listed in this file will be ignored in the findings.   
You can also specify -i FOUND.txt the program will then identify addresses embedded within longer strings.  
This is useful for those searching through history or using specific rules, ensuring that only unique findings are returned.  
When duplicate findings occur constantly—potentially reaching hundreds of thousands—the processing speed may decrease.  

### 🏆 What sets it apart from others:  
1. Does not use RAM!!!  
2. Does not use the CPU!!!  
3. A table of precomputed points (24-bit, 5.6 GB) is loaded directly into the GPU.  
4. A binary database containing billions of addresses (hash160) is loaded directly into the GPU.  
5. Automatic creation of a binary hash160 database from a text-based address database.  
6. Intelligent identification of BTC address types based on their hash160.  
7. A user-friendly, intuitive interface, including a toolbar.  
8. Source code, VS2022 project files, and a Makefile (for Linux) are included.
9. Ready-to-use programs for Windows and Linux. Ready-to-use binary address databases.
10. Many modes operate using registers and L1/L2 cache, ensuring high speed.  
11. Supports very long phrases of up to 250 characters, as well as various languages
12. Unique search modes. This is a program that finds things!

[![Windows](https://img.shields.io/badge/Windows_11-0078d4?style=for-the-badge&logo=windows-11&logoColor=white)](https://t.me/cuda8)  [![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)](https://t.me/cuda8) [![Ubuntu](https://img.shields.io/badge/Ubuntu-E95420?style=for-the-badge&logo=ubuntu&logoColor=white)](https://t.me/cuda8) [![C++](https://img.shields.io/badge/C%2B%2B-00599C?style=for-the-badge&logo=c%2B%2B&logoColor=white)](https://t.me/cuda8) [![VS 2022](https://img.shields.io/badge/Visual_Studio%202022-5C2D91?style=for-the-badge&logo=visual%20studio&logoColor=white)](https://t.me/cuda8) [![CUDA 13.3](https://img.shields.io/badge/CUDA-13.3-76B900?style=for-the-badge&logo=nvidia)](https://t.me/cuda8)

> [!NOTE]  
> A historical BTC address database 53.5 GB in its original form, or 29 GB in binary  
> format—will fit onto a 12 GB graphics card (and potentially even an 8 GB card).  
> What if you have a rig with 12x 3090 GPUs, 4 GB of RAM, and a single-core Celeron CPU

<details>
<summary> + Search phrases on the fastest program in the world</summary>  
22,052 passphrases were found, an estimated 5,000 passphrases are lost.  <br>
They were found on a processor with a maximum speed of 100,000 passphrases per second.  <br>
Speed RTX 4090 = 360,000,000 passphrases/sec. It's 3600 times faster.  <br>
The fact that one 4090 GPU runs in 24 hours is a legendary CPU program brainflayer in 10 years.
</details>

#### The program searches for 4 types of addresses simultaneously:  

[![P2PKH_UNCOMPRESSED](https://img.shields.io/badge/P2PKH_UNCOMPRESSED-EAB300?style=for-the-badge&logo=Bitcoin&logoColor=white)](https://t.me/cuda8) 
[![P2PKH](https://img.shields.io/badge/P2PKH-EAB300?style=for-the-badge&logo=Bitcoin&logoColor=white)](https://t.me/cuda8) 
[![P2SH](https://img.shields.io/badge/P2SH-EAB300?style=for-the-badge&logo=Bitcoin&logoColor=white)](https://t.me/cuda8) 
[![Bech32](https://img.shields.io/badge/Bech32-EAB300?style=for-the-badge&logo=Bitcoin&logoColor=white)](https://t.me/cuda8) 


## 🧮 Card speed table

| GPU card | -bits | Speed max* | minikeys |
|--------------------------|-------|-------------|--------|
| [![RTX 5090](https://img.shields.io/badge/NVIDIA-RTX%205090-76B900?style=for-the-badge&logo=nvidia&logoColor=white)](https://t.me/cuda8)    | 24	| 540 Mkeys/s |  |
| [![RTX 4090](https://img.shields.io/badge/NVIDIA-RTX%204090-76B900?style=for-the-badge&logo=nvidia&logoColor=white)](https://t.me/cuda8)    | 24	| 360 Mkeys/s | 15.9 Gkeys/s |
| [![A100](https://img.shields.io/badge/NVIDIA-A100-76B900?style=for-the-badge&logo=nvidia&logoColor=white)](https://t.me/cuda8) | 24 | 180 Mkeys/s |  |
| [![A6000](https://img.shields.io/badge/NVIDIA-A6000-76B900?style=for-the-badge&logo=nvidia&logoColor=white)](https://t.me/cuda8) | 24 | 180 Mkeys/s |  |
| [![RTX 3090](https://img.shields.io/badge/NVIDIA-RTX%203090-76B900?style=for-the-badge&logo=nvidia&logoColor=white)](https://t.me/cuda8) | 24 | 180 Mkeys/s |  |
| [![RTX 3080 Ti](https://img.shields.io/badge/NVIDIA-RTX%203080%20Ti-76B900?style=for-the-badge&logo=nvidia&logoColor=white)](https://t.me/cuda8) | 24 | 170 Mkeys/s |  |
| [![RTX 3080](https://img.shields.io/badge/NVIDIA-RTX%203080-76B900?style=for-the-badge&logo=nvidia&logoColor=white)](https://t.me/cuda8) | 24 | 150 Mkeys/s |  |
| [![RTX 3070 Ti](https://img.shields.io/badge/NVIDIA-RTX%203070%20Ti-76B900?style=for-the-badge&logo=nvidia&logoColor=white)](https://t.me/cuda8) | 24 | 120 Mkeys/s |  |
| [![RTX 3070](https://img.shields.io/badge/NVIDIA-RTX%203070-76B900?style=for-the-badge&logo=nvidia&logoColor=white)](https://t.me/cuda8) | 24 | 110 Mkeys/s |  |
| [![RTX 3060](https://img.shields.io/badge/NVIDIA-RTX%203060-76B900?style=for-the-badge&logo=nvidia&logoColor=white)](https://t.me/cuda8) | 24 | 70 Mkeys/s |  |
| [![RTX 2080 S](https://img.shields.io/badge/NVIDIA-RTX%202080%20S-76B900?style=for-the-badge&logo=nvidia&logoColor=white)](https://t.me/cuda8) | 24 | 70 Mkeys/s |  |
| [![RTX 2070](https://img.shields.io/badge/NVIDIA-RTX%202070-76B900?style=for-the-badge&logo=nvidia&logoColor=white)](https://t.me/cuda8) | 24 | 50 Mkeys/s |  |
| [![CMP HX](https://img.shields.io/badge/NVIDIA-CMP%20HX-76B900?style=for-the-badge&logo=nvidia&logoColor=white)](https://t.me/cuda8) | 24 | work |  |
| [![AMD Cards not supported](https://img.shields.io/badge/amd%20not%20supported-ED1C24?style=for-the-badge&logo=amd&logoColor=white)](https://t.me/cuda8) | --- | --- | --- |

* 1 MKey = 1000000 passwords or words per sec.
* In some modes, the speed may vary.

# <img width="48" height="48" alt="15949799" src="https://github.com/user-attachments/assets/e598638d-e0e4-44ea-a1d9-1413b541993d" /> Use Hashcat rules  

[![rules](https://github.com/user-attachments/assets/99dcfc63-28c7-462d-9b25-9fd7aeb2e4d7)](https://t.me/cuda8)
<br>

`
BW.exe -a adr.bin -file dic.txt -r big.rule
`

> [!NOTE]  
> You can also use -iterations num  
> You can also use -mode 1, 2, 3, 11, 22, 33  
> The toolbar displays the last line of the chunk. 

---

# <img width="48" height="48" alt="15949799" src="https://github.com/user-attachments/assets/e598638d-e0e4-44ea-a1d9-1413b541993d" /> USE Hashcat MASK  
<img width="1358" height="1061" alt="mask" src="https://github.com/user-attachments/assets/c1832be2-f8fc-42e0-8e86-6788049baabd" />

### Built-in charsets
```
?l = abcdefghijklmnopqrstuvwxyz
?u = ABCDEFGHIJKLMNOPQRSTUVWXYZ
?d = 0123456789
?h = 0123456789abcdef
?H = 0123456789ABCDEF
?s = <<space>>!"#$%&'()*+,-./:;<=>?@[\]^_`{|}~
?a = ?l?u?d?s
?b = 0x00 - 0xff
```
### Custom charsets ex. 
```
-1 7890OJBHFTYDerckb 
-2 ghjklcvpbn
-3 1234567890OKNVBGFDS
-4 fgj1234567890zxcvbnm
```

THEpassword123

`
BW.exe -a adr.bin -mask ?u?u?upas?l?lord?d?d?d
`

James D'Angelo

`
BW.exe -a adr.bin -mask "?uames ?u?a?ung?llo"
`

> [!NOTE]  
> You can also use -iterations num  
> You can also use -mode 1, 2, 3, 11, 22, 33

---

# 🪙 Cassascius Minikeys v1 (22 symbols)  
[![casasscius](https://github.com/user-attachments/assets/7dd0f2c1-607f-4cc7-b445-0ed5a5be8437)](https://t.me/cuda8) 
<br>

> [!WARNING]  
> Searches only for P2PKH_UNCOMPRESSED addresses.  
> Do not use an excessively large database more than 210 million.  
> Use original list Serrie1.txt or P2PKH and P2PKH_UNCOMPRESSED addresses.  
> Important: the program searches only for valid minikeys.  
> For testing purposes, use only valid minikey  


#### MODE 1  
SEED-based timing, test mode! Upon restart, the keys are generated randomly, but in the same sequence.

[![mode_1](https://github.com/user-attachments/assets/85199ef4-ce20-4e9b-a4ea-5666546beae1)](https://t.me/cuda8)
<br>

`
BW.exe -a adr.bin -minikeys -mode 1
`

---

#### MODE 2  
CPU random Oussama4422 (every 2 seconds new key) + sequential key search  

[![mode_2](https://github.com/user-attachments/assets/28136541-1627-4d4d-80ec-6f60d3197d84)](https://t.me/cuda8)
<br>

`
BW.exe -a adr.bin -minikeys -mode 2
`

---

#### MODE 3  
##### USE -root S.....  Sequential key search from input key

`
BW.exe -a adr.bin -minikeys -mode 3 -root SuhFhkcyaWss8mu6Rg7WP5
`

---

#### MODE 4  
##### -root S.....  -part <num> (Complete rearrangement of the symbols)

`
BW.exe -a adr.bin -minikeys -mode 4 -root SuhFhkcyaWss8mu6Rg7WP5 -part 14
`

SuhFhkcy - This part is fixed  
aWss8mu6Rg7WP5 - This part(14) covers all possible permutations of the symbols.

---

#### MODE 5  
##### Random minikey: permutation of a segment + the following part USE -part <num>
<img width="1493" height="878" alt="mini5" src="https://github.com/user-attachments/assets/b10419f9-4f2a-4b7f-b9b3-e594a70aec52" />

`
BW.exe -a adr.bin -minikeys -mode 5 -part 14
`

> [!TIP]
> A minikey is generated randomly.  
> Within the specified length -part 14 , all possible characters are permuted.  
> You can set a length from 2 to 21.  
> Once it finishes, a new mini-key will be generated.  

---

# 🧠 Rapid character generation  
Various languages ​​with incrementing  
Required symbols, special characters, digits, and hieroglyphs in the file, each on a new line  
<img width="1600" height="891" alt="Untitled" src="https://github.com/user-attachments/assets/0ac8edeb-82af-459b-946f-a3a5549d2519" />
<br>

`
BW.exe -a adr.bin -words alphabet.txt
`

# 🧠 Rapid phrase generation  
The file contains words (and more), each on a new line.  
The modes below show how these word will be combined into a phrase.

#### MODE 1  
wordwordword...

[![mode_11](https://github.com/user-attachments/assets/6477ee12-f23d-4fc9-9f46-1d201e64e21e)](https://t.me/cuda8)
<br>

`
BW.exe -a adr.bin -words words.txt -mode 1
`

---

#### MODE 2  
word word word ...

`
BW.exe -a adr.bin -words words.txt -mode 2
`

---

#### MODE 3  
Wordwordword...

`
BW.exe -a adr.bin -words words.txt -mode 3
`

---

#### MODE 4  
Word word word ...

`
BW.exe -a adr.bin -words words.txt -mode 4
`

---

#### MODE 5  
WordWordWord...

`
BW.exe -a adr.bin -words words.txt -mode 5
`

---

#### MODE 6  
Word Word Word ...

`
BW.exe -a adr.bin -words words.txt -mode 6
`

---

#### You can also use a prefix -root  
Thewordwordword...

`
BW.exe -a adr.bin -words words.txt -mode 1 -root The
`

The word word word ...

`
BW.exe -a adr.bin -words words.txt -mode 2 -root "The "
`

---

## 🧠 Rapid brute-force attack on two different files  
The file contains words (and more), each on a new line.  
The first line from `words.txt` is taken, and all lines from `words2.txt` are added to it.  
Then the second line, the third line, and so on... There is no incrementing involved here.  
Once there are no more lines in the first file, the program will stop.  
[![example](https://github.com/user-attachments/assets/52023cfb-f7ad-4387-a800-845ca86830da)](https://t.me/cuda8)
<br>

`
BW.exe -a adr.bin -words words.txt -words2 words2.txt
`

---

You can also use a prefix -root

`
BW.exe -a adr.bin -words words.txt -words2 words2.txt -root The
`


`
BW.exe -a adr.bin -words words.txt -words2 words2.txt -root "The hello "
`

---

# 🧠 Read from file  
[![read_from_fil](https://github.com/user-attachments/assets/c3d9e5a5-5a71-450f-9249-6d283a388a27)](https://t.me/cuda8)

`
BW.exe -a adr.bin -file dic.txt
`

---

## Use sha256 iterations:

#### MODE 1  
Check all iterations of raw bytes:

`
BW.exe -a adr.bin -file dic.txt -iterations 10 -mode 1
`

---

#### MODE 2  
Check all iterations for the lower-case hex (0–f):

`
BW.exe -a adr.bin -file dic.txt -iterations 10 -mode 2
`

---

#### MODE 3  
For all iterations check the upper HEX (0–F):

`
BW.exe -a adr.bin -file dic.txt -iterations 10 -mode 3
`

---

#### MODE 4  
For all iterations check 0x + lowercase hex -> sha256:

`
BW.exe -a adr.bin -file dic.txt -iterations 10 -mode 4
`

---

#### MODE 5  
For all iterations check 0x + Uppercase HEX -> sha256:

`
BW.exe -a adr.bin -file dic.txt -iterations 10 -mode 5
`

---

#### MODE 6  
Byte Reversal (Little-Endian) + Lowercase hex:

`
BW.exe -a adr.bin -file dic.txt -iterations 10 -mode 6
`

---

#### MODE 7  
Byte Reversal (Little-Endian) + Uppercase HEX:

`
BW.exe -a adr.bin -file dic.txt -iterations 10 -mode 7
`

---

## The modes below skip the first iteration.  
This is designed to make it easier to search through iterations within the historical database.

#### MODE 11  
Check the raw bytes for all iterations (except the first):

[![mode_11](https://github.com/user-attachments/assets/78d8ce44-6a50-4f1c-93d5-2559bf95b2aa)](https://t.me/cuda8)  
<br>

`
BW.exe -a adr.bin -file dic.txt -iterations 10 -mode 11
`

---

#### MODE 22  
Check all iterations (except the first). Lower hex (0–f):

`
BW.exe -a adr.bin -file dic.txt -iterations 10 -mode 22
`

---

#### MODE 33  
For all iterations (except the first), check the upper hex (0–F):

`
BW.exe -a adr.bin -file dic.txt -iterations 10 -mode 33
`

---

#### MODE 44  
For all iterations check 0x + lowercase hex -> sha256:

`
BW.exe -a adr.bin -file dic.txt -iterations 10 -mode 4
`

---

#### MODE 55  
For all iterations check 0x + Uppercase hex -> sha256:

`
BW.exe -a adr.bin -file dic.txt -iterations 10 -mode 5
`

---

## 🧠 OTHER MODES - Reading from a file  
#### MODE 6  
Byte Reversal (Little-Endian) + Lowercase hex:

`
BW.exe -a adr.bin -file dic.txt -mode 6
`

---

#### MODE 7  
Byte Reversal (Little-Endian) + Uppercase HEX:

`
BW.exe -a adr.bin -file dic.txt -mode 7
`

---

### Direct Encoding & Legacy Web Hashes 2010–2014 (101–108)  
#### Modes without cyclic SHA-256 hashing that reproduce custom PHP/Python scripts and short-passphrase import methods from 2010–2014.

#### MODE 101  
Direct Copy (Left-aligned / Zero-padded right):

`
BW.exe -a adr.bin -file dic.txt -mode 101
`

---

#### MODE 102  
Direct Copy (Right-aligned / Zero-padded left):

`
BW.exe -a adr.bin -file dic.txt -mode 102
`

---

#### MODE 103  
Double MD5 with Offset: MD5(pass) + MD5(pass + "1"):

`
BW.exe -a adr.bin -file dic.txt -mode 103
`

---

#### MODE 104  
MD5 + SHA-1 Concatenation: MD5(pass):

`
BW.exe -a adr.bin -file dic.txt -mode 104
`

---

#### MODE 105  
PBKDF2-HMAC-SHA1: PBKDF2_HMAC_SHA1(pass, salt=pass, iter=-iterations, dkLen=32):

`
BW.exe -a adr.bin -file dic.txt -mode 105
`

---

#### MODE 106  
Truncated Double SHA-1: SHA1(pass):

`
BW.exe -a adr.bin -file dic.txt -mode 106
`

---

#### MODE 107  
ASCII Hex MD5 String (Lowercase):

`
BW.exe -a adr.bin -file dic.txt -mode 107
`

---

#### MODE 108  
ASCII Hex MD5 String (Uppercase):

`
BW.exe -a adr.bin -file dic.txt -mode 108
`

---

#### MODE 109  
md5 hash + md5 hash = private key:

`
BW.exe -a adr.bin -file dic.txt -mode 109
`

---

#### MODE 110  
STR -> Sha256 -> PUB 04+X+Y = 2 privkey(x,y) | PUB 04+X+Y -> sha256 = privkey3  
| PUB 02/03+X -> sha256 = privkey4

`
BW.exe -a adr.bin -file dic.txt -mode 110
`

---


#### MODE 111  
STR -> Sha256 -> PubKey -> 4 address types -> 4 linear chains of -iterations  
The -iterations <num> option can be used for next adr to sha256

`
BW.exe -a adr.bin -file dic.txt -mode 111
`

---


#### MODE 112  
STR -> sha256 -> PubKey -> 3 types of Hash160 (20 bytes) -> Sha256 -> 3 privkey  
The -iterations <num> option can be used for next Hash160 to sha256

`
BW.exe -a adr.bin -file dic.txt -mode 112
`

---


#### MODE 113  
STR -> SHA-512 = 2 privkey, 64 bytes -> sha256 = privkey3

`
BW.exe -a adr.bin -file dic.txt -mode 113
`

---


#### MODE 114  
STR -> Sha256 = two WIF private keys (C and U) -> sha256 = 2 privkey

`
BW.exe -a adr.bin -file dic.txt -mode 114
`

---


#### MODE 115  
STR -> Sha256 = two WIF private keys (K-L and 5) -> sha256  
The -iterations <num> option can be used for next WIF to sha256

`
BW.exe -a adr.bin -file dic.txt -mode 115
`

---


#### MODE 116  
Reads 64-character hex private keys from a file.  
The -iterations <num> option can be used for sha256.

`
BW.exe -a adr.bin -file private_keys_hex.txt -mode 116
`

---

## Deterministic Wallets & Hardened KDFs  
### MODE 123  
##### Electrum v1 (Legacy Deterministic Wallet):* 1. Key stretching (-iterations 100000):  
Child key derivation for indices i = 0-10 and branches change = 0-10:  
Checks only the specified iteration.

`
BW.exe -a adr.bin -file dic.txt -mode 123 -iteration 100000
`

---

### MODE 1234  
##### Electrum v1 (Sweep All Intermediate Iterations):  
Also used in early PHP/Python merchant payment scripts (2012–2013),  
and custom web generators with reduced round counts (0, 1, 100, 1000, 10000)  
Checks all iterations:

`
BW.exe -a adr.bin -file dic.txt -mode 1234 -iteration 10000
`

---

## MODE Warp  
Scrypt Brainwallet (N=16384, r=8, p=1):
 
`
BW.exe -a adr.bin -file dic.txt -warp
`

---

## MODE Warp2  
WarpWallet (Scrypt N=262144 XOR PBKDF2 c=65536)

`
BW.exe -a adr.bin -file dic.txt -warp2
`

> [!WARNING]  
> Speed ​​may vary depending on different launch conditions.  
> Work is underway to speed up this mode!

---

# Key Increment  
Special mode: pass->sha256=hex + 1 = Privaye_key + 1...  
Use the `-plus 100` argument.  
This will iteratively add 1 to the private key and check each iteration.  
The addition is performed in hex format, with a left-shift (big-endian) approach.

`
BW.exe -a adr.bin -file dic.txt -plus 16
`

or

`
BW.exe -a adr.bin -file dic.txt -plus 16 -mode 2
`

or

`
BW.exe -a adr.bin -file dic.txt -plus 16 -mode 3
`

Example (`-plus 10`)  
The `-plus <num>` flag sequentially adds `+1` (up to `<num>`) to every derived private key with full 256-bit carry propagation.  
Note that higher `-plus` values proportionally reduce overall throughput.

| Offset | Private Key (HEX) | Address | Type | Iteration | Passphrase |
| :---: | :--- | :--- | :--- | :---: | :--- |
| Base | `A95F765E8664EC9B2926B80887B912DFB1EAF0581DC8B703C6550F2DD16BAA4A` | `1Q8JAgSjS2jzokCTABSfy3uPwDXD2QKCB2` | `U` | `1` | `Nabeel Siddiqui` |
| `+1` | `A95F765E8664EC9B2926B80887B912DFB1EAF0581DC8B703C6550F2DD16BAA4B` | `1P7c4ALx4fRTnw47DrVarvk4UAUsF268TJ` | `U` | `1` | `Nabeel Siddiqui` |
| `+2` | `A95F765E8664EC9B2926B80887B912DFB1EAF0581DC8B703C6550F2DD16BAA4C` | `1K6Tbk1fp2TSSvc5bGxtgio6SJsXi3mTMD` | `U` | `1` | `Nabeel Siddiqui` |


## Standard Input Pipe (`-inputIn`)  
Receives candidate passphrases from an external generator via `stdin` (slower due to pipe overhead):

`
py gen.py | BW.exe -a adr.bin -inputIn
`

---

### [![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)](https://t.me/cuda8) [![Ubuntu](https://img.shields.io/badge/Ubuntu-E95420?style=for-the-badge&logo=ubuntu&logoColor=white)](https://t.me/cuda8)  

`
chmod +x BW
`
  
`
python3 gen.py | ./BW -a adr.bin -inputIn
`

Additionally, you can use:

`-iterations` `-plus` `-mode` `-warp` `-warp2`

---

# 📜 List of CMD arguments

```
-= Brain Wallet Cracker v2.0 (12.12.2026) t.me/cuda8 or @phrutis =-

 General & Input Options:
   -a <file>          File.bin or list.txt of BTC addresses (one per line)
   -file <file>       File.txt for reading phrases from a file
   -f <folder>        The name of the folder containing the text files
   -words <file>      File.txt with letters or words on new lines
   -words2 <file>     File2.txt with letters or words on new lines
   -inputIn           Receive a stream of phrases from an external generator
   -r <file>          File.rule hashcat rules list
   -i                 Activating the Finds Deduplication Mode
   -i <file>          List of addresses to ignore, one per line or use FOUND.txt.
   -o <file>          Output file for saving results (default: FOUND.txt)
   -suffix <num>      Combination/line to start or resume from (e.g. -suffix 0)

 Generation & Mask Options:
   -mode <num>        Selection of operating mode (1..7, 11..55, 101..114, 123)
   -iterations <num>  Number of iterations (SHA256 / PBKDF2 / Chains)
   -plus <num>        Specify how much to add to the private key (+1)
   -root <text>       Fixed left part in generation or fixed part of minikey
   -mask <pattern>    Hashcat-style mask (e.g. ?da?lss?uor?a)
   -1 .. -4 <chars>   Insert custom character sets for -mask (?1, ?2, ?3, ?4)
   -minikeys          Search mode: Casascius minikeys v1 (22 characters)
   -part <num>        Length of a part minikey
   -warp              Scrypt Brainwallet (N=16384, r=8, p=1)
   -warp2             WarpWallet (Scrypt N=262144 XOR PBKDF2 c=65536)

 GPU & Performance Options:
   -d <num>           Select GPU device ID (-d 0, -d 1 or -d 1,5,8,9,11)
   -b <num>           Number of GPU blocks (default: auto)
   -t <num>           Number of GPU threads per block (default: auto)
   -bits <num>        Number of bits to generate table (8, 16, 20, 24)

 Examples:
   BW.exe -a adr.bin -words file.txt -mode 1
   BW.exe -a addresses.txt -minikeys -mode 5
   BW.exe -a addresses.txt -words file.txt -words2 file2.txt
   BW.exe -a addresses.bin -file phrases.txt -mode 111 -iterations 5
```

# 🗣️ Frequently Asked Questions (FAQ)

**How do I specify the required cards when launching?**

Specify the required items, separated by commas. Example: -d 0,1,5,6,7,11

---

**What are the differences between Windows and Linux programs?**

The core algorithms are the same. There may be some minor visual differences.  
During testing, the Linux version of the program ran slightly faster.

---

**What is "-i ignore"?**

When you perform a search against a historical database based on specific rules, the program may return 1,000,000 results within a few hours.  
Out of these 1 million results, 980,000 will be duplicates—do you really need those?  
Furthermore, as the program generates a large number of results, its performance slows down.  
If you enable the `-i` flag, the program will return only unique results, excluding any duplicates within a single execution session.  
Note that if you run the program again, it counts as a new session, and the program will then provide unique results relative to that second session.

If you specify `-i adr.txt`, the program will add the addresses contained in that file to an "ignore list."  
Consequently, any new results will be unique and free of duplicates.

For convenience, you can use `-i FOUND.txt`;  
the program will load the previously discovered addresses from that file and ensure that only unique results are returned.

---
**The program has consumed 4 GB of RAM!**

It seems you’ve loaded a text-based database of BTC addresses.  
The program converts these addresses into Hash160 format and creates a binary database.  
Please wait for the process to finish; the program will free up the RAM once it begins the search phase.  
Next time you run it, use the binary (.bin) database instead.  
You can also download pre-made databases at t.me/cuda8

---

**I started the program, and it’s been stuck for 10–12 minutes now!!!!**

Upon its first launch, the program generates a table of precomputed points on an elliptic curve.  
This typically takes 12 minutes (or up to 20 minutes on a slower CPU).  
Once the database is created, it will be saved as `eclum_24.bin`.  
During subsequent launches, loading the existing table will take less than 1 second.  
One table is generated for 12 cards, then loaded into each card in turn.

---

**I can't get it to run with my 4GB or 8GB card.** 

Use the `-bits 4` or `-bits 8` argument.  
Use a standard address database with a positive balance.  
Program support from RTX 20xx  
For the GTX 1050, you need to compile the program with sn_61 using CUDA 11.7.

---

**Why doesn't the program search for Ethereum addresses?**

A version with support for Ethereum addresses might be released later.  
In practice, Ethereum addresses are almost always empty or contain only negligible amounts (cents).  
You won't find large sums in modern Ethereum wallets—and certainly not in Ethereum "brainwallets."  
Obtaining a database of Ethereum addresses is difficult.  
It is more promising to search for BTC P2PKH or P2PKH_UNCOMPRESSED addresses.

---

**The same password has been sitting in the toolbar for anywhere from 5 to 100 minutes.**  
**Has the generation process frozen?**

No, everything is fine. In certain modes, the toolbar receives a string of false-positive results.  
At low speeds, this happens very rarely—keep looking.

---

**How do I search alphabetically?**

Add symbols, characters, etc., to the dic.txt file, each on a new line.  
-words dic.txt

---

**What is the maximum length of a phrase?**  
**Which languages ​​are supported?**

Supports up to 250 characters.  
Includes all languages, logograms (hieroglyphs), Cyrillic script, etc.  
Some languages, such as Japanese and Spanish, may present issues with longer phrases.  
Be sure to test your specific language.

---

**How to buy the program?**
    
[![Telegram @phrutis](https://img.shields.io/badge/Telegram-@phrutis-26A5E4?logo=telegram)](https://t.me/phrutis)  
To buy the program online  
[![Telegram @phrutis](https://img.shields.io/badge/Telegram-@cuda8-26A5E4?logo=telegram)](https://t.me/cuda8) 

---

**How can I resume the search?**

For Windows, run Continuation.bat (double-click it).  
For Ubuntu (Linux), run ./Continuation.sh  
A checkpoint is saved every minute.  
Please note that not all modes support resuming.  
If the previous mode was "random," the process will restart using the same parameters.

---

**What address formats can be uploaded?**

BTC bc.., 3.., 1.., in a text file from a new line  

---

**How to start with long 9 characters or words?**

Count the number of characters in the alphabet and choose the one you need.  
Example 9 characters (alphabet 64 characters or 64 words)  
64 * 64 * 64 * 64 * 64 * 64 * 64 * 64 = 281474976710656  
Use `-suffix 281474976710656`  

---

**Explain what we are looking for?**   
**How it works? What's this?**

Here is a good example of work for you.  
Enter passphrase: fhqyqzhao123 pay attention to the address 1MVFUmYLKmLyC1m3WfyHkEJTZfoHjwDeXE  
The difference is that instead of requests to the blockchain.  
The program checks against the database of addresses with a positive balance.

---

**What is a brain wallet?**

These are passwords or phrases converted to sha256; the output is a private key to the address.  
At the address, people stored coins there, a passphrase in their heads.  
This method was used 10-15 years ago. At that time, coins were worth almost nothing.  
Passwords were lost and forgotten. Do you remember your password 12 years ago? Are you sure?  
One character, dot or register is wrong and the entire wallet is lost. There is no restore button.  
Look for more information about brain wallet on the Internet.  
See hire generation [brainwalletx](https://brainwalletx.github.io)

---

**What does Brain Wallet look like?**

Were there any finds at all?

Here is a white [list of passwords, phrases, balances, study](https://privatekeyfinder.io/brainwallet/bitcoin/)  
ALL FOUNDS brain wallet [**Download**](https://github.com/kupridis/BW/blob/main/Brainwallet_Found.txt)

---

**Why does the program use a lot of RAM?**

The program creates the necessary tables and stores them in memory -bits 24 = 5.6 GB RAM.  
RAM is also used to store the address database and RIPEMD-160 hashes.

---

**Unable to launch using the BTC history database.**  
**The database contains only 1... P2PKH and P2PKH_UNCOMPRESSED addresses.**

To fit this database onto a 24 GB card, specify `-bits 8` or `-bits 4`  
The processing speed will be lower, but the program will be able to run using the history data.  
There are no issues with 32 GB cards.  
64 GB of RAM will not be enough; increase the page file size.

---

**Does the program require an internet connection?**

No, the program is looking for the key offline.

---

**Unable to load a dictionary containing 2 billion lines.**

-words and -words2  
The program loads file lines into high-speed memory, which has a limit of 50 million lines.  
Use -file big_file.txt to read files up to 256 TB line by line.

---

**How many coins have been issued in total?**

Number of minikeys Serie1 = 4907  
Denomination of coins 1, 5, 10, 25, 500, 1000 BTC  
More information on the [Casascius tracker](https://casasciustracker.com)

---

**Where can I get real minikeys Casascius Serie1?**

[PHOTO 1](https://github.com/kupridis/BW/blob/main/photo_2026-11-08_18-33-20.jpg)  
[PHOTO 2](https://github.com/kupridis/BW/blob/main/photo_2026-11-08_18-33-14.jpg)

They are hard to find, I only know 5  
SMgKFRQ6n64w8gV2dUwYte - emply  
S4b3N3oGqDqR5jNuxEvDwf - 2013 ???  
SkGh5HHYsweYWVidWasX7r - original  
SG64GZqySYwBm9KxE3wJ29 - ok  
SkK5VPtmTm3mQKYaJQFRZP - ok  

---

**In what modes is the program looking for?**
    
She is looking for everyone at once.  
Addresses 1.. (uncompressed + compressed), addresses 3... and bc...

---

**Is the source code included?**  

Yes, **Brain Wallet Cracker** is distributed with the original C++/CUDA source code:  
(`Makefile` for Linux and Visual Studio project files for Windows).  
Ready-to-run programs: BW.exe (for x64) and BW (for Linux)  

---

## Compilation

### [![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)](https://t.me/cuda8) [![Ubuntu](https://img.shields.io/badge/Ubuntu-E95420?style=for-the-badge&logo=ubuntu&logoColor=white)](https://t.me/cuda8) [![CUDA 13.3](https://img.shields.io/badge/CUDA-13.3-76B900?style=for-the-badge&logo=nvidia)](https://t.me/cuda8) [![Makefile](https://img.shields.io/badge/Makefile-064F8C?style=flat&logo=cmake&logoColor=white)](https://t.me/cuda8)


#### Requirements: [CUDA Toolkit `CUDA 13.3`](https://developer.nvidia.com/cuda-13-3-0-download-archive?target_os=Linux) recommended for RTX 4090 / 5090  
#### Build:  

```
sudo apt update && sudo apt upgrade -y 
sudo apt install -y build-essential wget
wget https://developer.download.nvidia.com/compute.......
sudo dpkg -i cuda-keyring_1.1-1_all.deb
sudo apt-get update
sudo apt-get -y install cuda-toolkit-13-3
make
```

---

#### [![Windows](https://img.shields.io/badge/Windows_11-0078d4?style=for-the-badge&logo=windows-11&logoColor=white)](https://t.me/cuda8)  [![VS 2022](https://img.shields.io/badge/Visual_Studio%202022-5C2D91?style=for-the-badge&logo=visual%20studio&logoColor=white)](https://t.me/cuda8)  [![C++](https://img.shields.io/badge/C%2B%2B-00599C?style=for-the-badge&logo=c%2B%2B&logoColor=white)](https://t.me/cuda8) [![CUDA 13.3](https://img.shields.io/badge/CUDA-13.3-76B900?style=for-the-badge&logo=nvidia)](https://t.me/cuda8)
### Requirements: Visual Studio 2022 + CUDA 13.3

Install Visual Studio 2022 community: [VS2022](https://learn.microsoft.com/en-us/visualstudio/install/install-visual-studio?view=vs-2022) click the big Download button

Install Nvidia CUDA 13.3: [CUDA 13.3](https://developer.nvidia.com/cuda-13-3-0-download-archive)  
choose Windows version, exe(local), install...

Install [OpenSSL](https://slproweb.com/products/Win32OpenSSL.html) Win64 OpenSSL v4.1.0 EXE | MSI or a newer version

Run `BW.sln` solution files and build in `x64 Release` mode.

---



