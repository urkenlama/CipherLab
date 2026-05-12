# CipherLab — Encryption Detection & ML Analysis

**CY499 Capstone Project**

A client-side cryptanalysis tool that detects, classifies, and cracks 24 cipher and encoding types using a browser-trained Random Forest ML model, Kasiski/Friedman auto-cracking, and 62-feature statistical analysis. Runs entirely offline — open `index.html`, no server required.

---

## Quick Start

```
Open index.html in any browser. That's it.
```

No Python, no server, no terminal, no installs. Everything runs in JavaScript. Your trained models and knowledge base persist in localStorage across sessions.

---

## Project Structure

```
cipherlab/
├── index.html         # HTML structure — loads everything below
├── style.css          # All styling (dark theme, components, responsive)
│
└── js/
    ├── ciphers.js     # 15 cipher implementations
    ├── encoders.js    # 9 encoding implementations
    ├── ml.js          # Decision Forest ML + 62-feature extraction
    ├── kb.js          # Knowledge base + feature tooltips
    ├── crackers.js    # Vigenère auto-cracker + smart decrypt pipeline
    ├── cyber.js       # CTF toolkit, deobfuscator, incident response
    └── ui.js          # Corpus, training engine, all page handlers
```

**Load order:** `ciphers → encoders → ml → kb → crackers → cyber → ui`
Each file only depends on the ones loaded before it.

---

## Features

### Cipher Implementations (15 types)

| Cipher | Category | Encrypt | Auto-Crack | Attack Method |
|--------|----------|---------|------------|---------------|
| Caesar | Monoalphabetic substitution | ✅ | ✅ | Brute-force 25 shifts + frequency scoring |
| Vigenère | Polyalphabetic substitution | ✅ | ✅ | Kasiski examination + Friedman IC test |
| Atbash | Monoalphabetic substitution | ✅ | ✅ | Self-inverse detection |
| Beaufort | Polyalphabetic substitution | ✅ | ✅ | Same as Vigenère (reciprocal) |
| Porta | Polyalphabetic substitution | ✅ | — | 13-alphabet, self-reciprocal |
| Affine | Monoalphabetic substitution | ✅ | — | 312 keys, brute-forceable |
| Rail Fence | Transposition | ✅ | — | Try all rail counts |
| Columnar | Transposition | ✅ | — | Column permutation search |
| Playfair | Digraph substitution | — | — | Simulated annealing |
| Simple Substitution | Monoalphabetic substitution | ✅ | — | Hill-climbing |
| ROT47 | Modern obfuscation | ✅ | ✅ | Self-inverse, no key |
| XOR Single-Byte | Modern broken | ✅ | ✅ | Brute-force 256 keys |
| XOR Repeating-Key | Modern broken | ✅ | ✅ | Hamming distance + stream splitting |
| RC4 | Modern broken (stream cipher) | ✅ | ✅ | Brute-force short keys |
| Enigma | Electromechanical | ✅ | — | 3-rotor Wehrmacht simulation |

### Encoding Implementations (9 types)

| Encoding | Encode | Decode | Auto-Detect |
|----------|--------|--------|-------------|
| Binary (8-bit) | ✅ | ✅ | ✅ |
| Hexadecimal | ✅ | ✅ | ✅ |
| Base64 | ✅ | ✅ | ✅ |
| Morse Code | ✅ | ✅ | ✅ |
| Octal | ✅ | ✅ | ✅ |
| Decimal ASCII | ✅ | ✅ | ✅ |
| URL Encoding | ✅ | ✅ | ✅ |
| Bacon's Cipher | ✅ | ✅ | ✅ |
| Multi-Layer | ✅ | ✅ | ✅ (auto-peels) |

### Machine Learning

- **Model:** Random Forest (15 decision trees, max depth 12, Gini impurity splits)
- **Features:** 62-dimensional vector per text sample
  - 30 frequency/IC/n-gram features (alpha-level)
  - 22 per-letter frequency deviations (a-v)
  - 10 byte-level features (byte entropy, printable ratio, control chars, high bytes, null bytes, byte frequency std, distinct byte ratio, space/digit/punctuation ratios)
- **Training:** In-browser, non-blocking (async with UI yields)
- **Adversarial testing:** 20% of training samples are deliberately short (3-6 words) to test robustness
- **Persistence:** Model saves/loads from localStorage as JSON; export/import for portability
- **Feature importances:** Extracted from tree split frequencies

### Auto-Cracking Pipeline

The decrypt page runs all crackers in parallel and picks the best result:

1. **Encoding detection** → Binary, hex, base64, morse, octal, decimal, URL, bacon
2. **Multi-layer peeling** → Recursively decodes stacked encodings
3. **Cipher cracking** (all run, best score wins):
   - Caesar brute-force (25 shifts)
   - Atbash self-inverse check
   - ROT47 self-inverse check
   - Vigenère Kasiski + Friedman auto-crack
   - Beaufort auto-crack (same algorithm, different formula)
   - XOR single-byte brute-force (256 keys)
   - XOR repeating-key (Hamming distance key-length detection)
4. **ML classification** → Random Forest predicts cipher type from 62 features
5. **Runner-up display** → Shows what other ciphers were tried and their scores

### Knowledge Base

- **24 cipher/encoding entries** with seed knowledge (descriptions, encryption/decryption procedures, known weaknesses, historical context)
- **Learns through training:** IC ranges, entropy means, classification rates, and auto-generated insights per type
- **Discovery log:** Records statistical findings per training iteration
- **Clickable feature tooltips:** Every statistical metric (IC, chi-squared, entropy, etc.) can be clicked for a plain-language explanation with value-specific interpretation

---

## Pages

| Page | Purpose |
|------|---------|
| **Decrypt** | Paste any ciphertext → auto-detect encoding, ML classify, crack, show full pipeline |
| **Encrypt / Encode** | 10 ciphers + 9 encodings with config options, "Send to Decrypt" round-trip |
| **CTF Toolkit** | Auto-solve challenges (tries all decodings + cracks + flag patterns), recipe builder for chaining operations |
| **Deobfuscator** | Detect and strip malware obfuscation: XOR, char code arrays, hex/unicode escapes, PowerShell encoded commands, Base64 stacking, reversed strings, known-plaintext crib attacks |
| **Incident Response** | Extract IOCs from evidence: JWTs, Base64 commands, IPs, URLs, emails, hashes (MD5/SHA1/SHA256), timestamps (Unix/FILETIME), registry keys, file paths, HTTP Basic auth |
| **Training** | Generate data, train ML model, live log, per-type accuracy bars |
| **Knowledge** | Browse 24 cipher/encoding entries with full detail panels |
| **ML Model** | Model status, feature importances, test classification, export/import |

---

## How It Works

### Adding a New Cipher

1. Implement encrypt/decrypt in `js/ciphers.js`
2. Add a `case` in `genSample()` in `js/ui.js`
3. Add a KB entry in `js/kb.js`
4. Add an encrypt button + config in `selC()` and handler in `doEnc()` in `js/ui.js`
5. Retrain the ML model — it learns the new type's statistical fingerprint automatically

### Data Storage

All data lives in the browser's `localStorage`:
- `cipherlab_ml` — Serialized Decision Forest (all 15 trees as JSON)
- `cipherlab_kb` — Knowledge base with observed statistics and discoveries

No data leaves your machine. Export/import via JSON files for portability.

---

## Technical Details

- **Zero dependencies:** No npm, no pip, no build step, no CDN (except Google Fonts)
- **Pure JavaScript:** All ciphers, ML, and training implemented from scratch
- **File size:** ~114 KB total across 8 files
- **Browser support:** Any modern browser (Chrome, Firefox, Safari, Edge)
- **Responsive:** Single-column collapse at 700px viewport width

---

## Capstone Requirements Coverage

### Functional Requirements

| FR | Description | Status |
|----|-------------|--------|
| FR-1–3 | Input processing & normalization | ✅ |
| FR-4–7 | Encoding detection (10 types including bacon, URL) | ✅ |
| FR-8–10 | Encoding/decoding operations | ✅ |
| FR-11–13 | Classical cipher encrypt/decrypt (15 types) | ✅ |
| FR-17–19 | Cipher classification (ML Random Forest, 62 features) | ✅ |
| FR-20–22 | Unified pipeline with auto-detection and auto-cracking | ✅ |

### Improvements

| # | Description | Status |
|---|-------------|--------|
| 1 | Vigenère auto-crack (Kasiski + Friedman) | ✅ |
| 2 | Substitution solver (ML classification) | ✅ |
| 3 | Multi-layer recursive decoding | ✅ |
| 4 | Adaptive learning (Decision Forest trains on generated data) | ✅ |
| 5 | Confidence scoring (ensemble vote probabilities) | ✅ |
| 6 | Persistent learning history (localStorage) | ✅ |
| 7 | Columnar transposition cipher | ✅ |
| 8 | Beaufort, Porta, and ROT47 ciphers | ✅ |
| 9 | XOR single/repeating + RC4 (modern broken ciphers) | ✅ |
| 10 | Bacon's cipher + URL encoding | ✅ |
| 11 | 62-feature statistical analysis with byte-level features | ✅ |
| 12 | Clickable feature explanations with value interpretations | ✅ |
| 13 | Model export/import (JSON portability) | ✅ |
| 14 | Per-type accuracy visualization during training | ✅ |
| 15 | Round-trip encrypt→decrypt testing | ✅ |
| 16 | Adversarial short-text training (20% short samples) | ✅ |
| 17 | Knowledge base with auto-generated insights | ✅ |
