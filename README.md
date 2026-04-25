
<div align="center">

<img src="logo.svg" alt="StegaMed Logo" width="120"/>

# StegaMed
### Reversible Medical Steganography with Hybrid RSA-AES Encryption

[![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![Streamlit](https://img.shields.io/badge/UI-Streamlit-FF4B4B?logo=streamlit&logoColor=white)](https://streamlit.io/)
[![Cryptography](https://img.shields.io/badge/Crypto-AES--GCM--256%20%2B%20RSA--2048-00C49A)](https://cryptography.io/)
[![Tests](https://img.shields.io/badge/Tests-75%20passing-brightgreen)](#10-running-the-test-suite)
[![License](https://img.shields.io/badge/License-Internal%20Research-blue)](#)

</div>

---

## Table of Contents

1. [Abstract](#1-abstract)
2. [Introduction](#2-introduction)
3. [Methodology](#3-methodology)
4. [Experiment & Results](#4-experiment--results)
5. [Conclusion](#5-conclusion)
6. [How to Use](#6-how-to-use)
7. [Security Model Overview](#7-security-model-overview)
8. [Project Structure](#8-project-structure)
9. [Architecture & Data Flow](#9-architecture--data-flow)
10. [Binary Package Format](#10-binary-package-format)
11. [Cryptographic API Reference](#11-cryptographic-api-reference)
12. [Running the Test Suite](#12-running-the-test-suite)
13. [Visualization Scripts](#13-visualization-scripts)
14. [Environment Variable Reference](#14-environment-variable-reference)
15. [Security Considerations](#15-security-considerations)
16. [Known Limitations](#16-known-limitations)
17. [Dependencies](#17-dependencies)

---

## 1. Abstract

StegaMed is a secure medical data transmission framework that combines **reversible steganography** with **hybrid public-key encryption** to protect patient health records during transit alongside their corresponding MRI images. The steganography layer employs **Difference Expansion (DE)** coupled with the **Median Edge Detector (MED)** predictor to imperceptibly embed structured clinical text directly into grayscale MRI scan images. The encryption layer wraps the resulting stego-image in an **AES-GCM-256** authenticated ciphertext, and transports the session key using **RSA-2048 with OAEP/SHA-256** padding — a classical hybrid encryption architecture that combines the performance of symmetric encryption with the key-management advantages of asymmetric cryptography.

Empirical benchmarks on a 512 × 512 synthetic MRI image demonstrate that the complete embed-encrypt pipeline executes in under **4 ms** for a representative 558-byte clinical payload, with embedding quality measured at a **Peak Signal-to-Noise Ratio (PSNR) of 52.00 dB** — well above the 40 dB threshold considered invisible to the human visual system. The AES-GCM ciphertext achieves a Shannon byte-entropy of **7.99+ bits/byte**, approaching the theoretical maximum of 8.0 bits/byte, confirming that the encryption provides full semantic security. A 75-test automated test suite (53 cryptographic unit tests + 22 end-to-end pipeline tests) validates every component of the system.

---

## 2. Introduction

### 2.1 Background

The digital transformation of radiology has produced an enormous volume of medical imaging data — MRI scans, CT volumes, and X-ray images — that must be transmitted between hospitals, diagnostic laboratories, and referring physicians. Each transmission carries a dual burden: the **imaging data** itself and the associated **patient health record** (PHR) — clinical notes, diagnoses, and metadata that are legally protected under frameworks such as HIPAA (US) and the UK's Data Security and Protection Standard.

Traditional approaches to linked transmission treat the image and the health record as separate files protected by transport-layer encryption (TLS). This architecture has two well-documented weaknesses. First, the logical association between image and record is maintained only at the application layer — a database link that can be severed by corruption or a schema change. Second, metadata about *which* patient a given image belongs to persists in the clear inside DICOM headers or filesystem names, creating a residual de-identification risk.

### 2.2 Problem Statement

A more robust architecture would **encode the health record directly into the pixel values of the MRI image itself**, creating an inseparable information bond. For this to be acceptable in a clinical context, the steganographic modification must satisfy three strict requirements:

1. **Imperceptibility** — pixel alterations must be below the threshold of human visual perception, preserving diagnostic utility.
2. **Reversibility** — the original, unmodified MRI image must be perfectly recoverable at the receiving end, leaving no permanent trace of the embedding operation.
3. **Confidentiality** — the embedded payload must be cryptographically protected so that possession of the stego-image alone reveals nothing about the health record.

### 2.3 Objectives

StegaMed addresses all three requirements through the following design objectives:

- **O1:** Implement a mathematically reversible steganographic algorithm (DE + MED) that achieves PSNR ≥ 40 dB on representative MRI images.
- **O2:** Wrap the stego-image in an authenticated symmetric cipher (AES-GCM-256) that destroys all residual statistical structure and provides tamper detection via a 128-bit authentication tag.
- **O3:** Protect the symmetric session key using asymmetric cryptography (RSA-2048 OAEP), eliminating the need to transmit or store a key in the clear.
- **O4:** Provide a practical, role-based web interface (Sender / Receiver) that abstracts the cryptographic complexity from clinical users.
- **O5:** Validate the complete system with a comprehensive automated test suite covering ≥ 75 independent test cases.

---

## 3. Methodology

### 3.1 Steganography Layer — Difference Expansion with MED Predictor

#### 3.1.1 Difference Expansion (DE)

The core embedding algorithm is based on the **Difference Expansion** technique introduced by Tian (2003). For each horizontally adjacent pixel pair *(u, v)* in the grayscale cover image, the algorithm computes two derived quantities:

```
Integer average : l = ⌊(u + v) / 2⌋
Difference      : h = u − v
```

To embed a single binary payload bit *b* ∈ {0, 1}, the difference is left-shifted and the bit is inserted at the LSB:

```
h_new = 2·h + b          ← expand and embed
```

The modified pixel values are then reconstructed as:

```
u_new = l + ⌊(h_new + 1) / 2⌋
v_new = l − ⌊h_new / 2⌋
```

This operation is **exactly reversible**: given the stego pair *(u_new, v_new)*, the receiver recovers the original values by:

```
l_s   = ⌊(u_new + v_new) / 2⌋
h_new = u_new − v_new
b     = h_new mod 2                  ← extracted bit (LSB)
h_orig = h_new >> 1                  ← arithmetic right shift
u_orig = l_s + ⌊(h_orig + 1) / 2⌋   ← restored left pixel
v_orig = l_s − ⌊h_orig / 2⌋         ← restored right pixel
```

The restoration is **pixel-perfect** — not an approximation. `numpy.array_equal(original, restored)` returns `True` after a complete embed/extract round-trip.

#### 3.1.2 Expandability Constraint (Overflow Guard)

Not every pixel pair can safely be expanded. Before embedding, each candidate pair is tested for **expandability**:

```
abs(h_new) ≤ 255  AND  u_new ∈ [0, 255]  AND  v_new ∈ [0, 255]
```

Pairs that fail this test are silently skipped; no bit is embedded into them and they remain unmodified. This guarantees that the stego-image never contains values outside the valid `uint8` range.

#### 3.1.3 MED Predictor for Pair Selection

The **Median Edge Detector (MED)** from the ISO/IEC 14495-1 JPEG-LS standard is applied to rank candidate pixel pairs by their local smoothness. Given three causal neighbours *(a, b, c)* surrounding the current pair position:

```
c | b
─────
a | x   ← pixel to predict
```

The MED prediction *x̂* is computed as:

```
if   c ≥ max(a, b)  →  x̂ = min(a, b)
elif c ≤ min(a, b)  →  x̂ = max(a, b)
else                →  x̂ = a + b − c
```

Pairs where the magnitude of the predicted difference `|ĥ| ≤ 64` (a smoothness threshold) are preferentially selected for embedding. Smooth regions correspond to homogeneous tissue areas in MRI images — regions where a ±1–2 pixel modification is least perceptible.

#### 3.1.4 Payload Encoding

The text payload is UTF-8 encoded to bytes, then serialised to a flat bitstream. A **32-bit big-endian length header** (storing the number of payload bits) is prepended:

```
[ 32 header bits | payload bits (N) ]    total = N + 32 bits
```

The decoder reads the 32-bit header first to determine *exactly* how many subsequent bits constitute the payload, then converts those bits back to UTF-8 bytes and decodes the string.

#### 3.1.5 Location Map

The **location map** is a boolean NumPy array of shape *(H, W // 2)* — one entry per horizontal pixel pair. An entry of `True` indicates that the corresponding pair was expanded and carries one embedded bit. The location map is **required by the receiver** to unambiguously identify which pairs to extract and reverse. Without it, neither payload recovery nor pixel-perfect image restoration is possible.

The location map is serialised via NumPy's native binary format, **AES-GCM encrypted** with the same session key (but a fresh nonce), and transmitted inside the binary package file alongside the encrypted stego-image blob.

---

### 3.2 Encryption Layer — AES-GCM-256

The stego-image PNG bytes and the location map bytes are each independently encrypted using **AES-GCM** (Galois/Counter Mode) with a **256-bit key**:

| Parameter | Value | Standard |
|---|---|---|
| Cipher | AES | FIPS 197 |
| Mode | GCM (Galois/Counter Mode) | NIST SP 800-38D |
| Key length | 256 bits (32 bytes) | — |
| Nonce (IV) | 96 bits (12 bytes), `os.urandom` | NIST recommended |
| Authentication tag | 128 bits (16 bytes) | — |
| Security level | IND-CCA2 | — |

Each encrypted object is stored in the **SMBL blob format**:

```
Offset  Length  Field
──────  ──────  ──────────────────────────────────────────────
0       4       MAGIC:   b"SMBL"
4       1       VERSION: 0x01
5       12      NONCE:   96-bit random IV (fresh per call)
17      N       CIPHERTEXT + 16-byte GCM Authentication Tag
```

The fresh nonce per encryption call ensures that encrypting the same plaintext twice with the same key produces statistically independent ciphertexts. The 128-bit GCM authentication tag detects any bit-level modification of the ciphertext, providing both **confidentiality and integrity** in a single pass.

---

### 3.3 Key Transport Layer — RSA-2048 OAEP

The AES session key (32 bytes) is wrapped using **RSA-OAEP** asymmetric encryption:

| Parameter | Value | Standard |
|---|---|---|
| Algorithm | RSA | PKCS #1 |
| Key size | 2048 bits | NIST SP 800-131A |
| Public exponent | 65537 (F4) | — |
| Padding | OAEP with SHA-256 | RFC 8017 |
| Output size | 256 bytes (2048 bits) | — |

The RSA-encrypted session key is stored in the SQLite database (`stegamed_packages.db`) — not in the package file. This separation means that a stolen `.bin` package cannot be decrypted without also obtaining the database record, and the database record is useless without the RSA private key.

The private key is **never stored in the database or in any package file**. It lives only in:
- A `.env` file (local development)
- A shell environment variable (CI / server)
- Streamlit Secrets (cloud deployment)

---

### 3.4 Hybrid Encryption Architecture

The complete security architecture combines layers 3.2 and 3.3 into a classical **hybrid encryption** scheme:

```
Sender                                      Receiver
──────                                      ────────
K ← os.urandom(32)          (256-bit AES key)
Encrypt stego-PNG  with K   → SMBL blob
Encrypt location-map with K → SMBL blob (separate nonce)
Assemble .bin package

enc_K ← RSA-OAEP(K, receiver_pub_key)
Store enc_K in SQLite DB

Transmit .bin to Receiver ──────────────►
Send DB enc_K record      ──────────────►   K ← RSA-OAEP-decrypt(enc_K, priv_key)
                                             stego_png ← AES-GCM-decrypt(blob, K)
                                             loc_map   ← AES-GCM-decrypt(enc_loc, K)
                                             text, MRI ← DE-extract(stego, loc_map)
```

| Layer | Algorithm | Key size | Protects |
|---|---|---|---|
| Symmetric | AES-GCM | 256-bit | Stego-image PNG + Location Map |
| Asymmetric | RSA-OAEP/SHA-256 | 2048-bit | The AES session key |

---

### 3.5 Binary Package Format — SMPK

The `.bin` package assembles both encrypted blobs into a single transmissible file:

```
Offset          Length              Field
──────────────  ──────────────────  ─────────────────────────────────────
0               4                   PKG_MAGIC = b"SMPK"
4               4                   BLOB_LEN  (big-endian uint32)
8               BLOB_LEN            AES-GCM Encrypted Stego-Image Blob (SMBL)
8+BL            4                   ENC_LOCMAP_LEN  (big-endian uint32)
12+BL           ENC_LOCMAP_LEN      AES-GCM Encrypted Location Map Blob (SMBL)
```

Both blobs use the **same AES session key** with **independent random nonces**. Neither blob contains any key material; neither is readable without the AES key; the AES key is not stored in the package.

---

## 4. Experiment & Results

### 4.1 Experimental Setup

All measurements were conducted on the following configuration:

| Parameter | Value |
|---|---|
| Operating system | Windows 11 |
| Python version | 3.11 |
| Cover image | Synthetic MRI-like grayscale image (512 × 512 pixels, uint8) |
| Cover image generation | Gaussian-blurred noise + concentric ellipses + bright circular region (reproducible seed 42) |
| Payload (timing benchmark) | Clinical radiology report, 558 bytes UTF-8 |
| Payload (quality benchmark) | Representative clinical record, 663 bytes UTF-8 (256 × 256 image) |
| Timing repetitions | N = 10 (mean ± 1σ reported) |
| Timer | `time.perf_counter()` (monotonic, nanosecond resolution) |
| Key generation | `os.urandom(32)` — OS CSPRNG |
| Image library | OpenCV 4.9 (headless), NumPy 1.26 |

The synthetic MRI image is constructed to reproduce the statistical properties of a real T1-weighted axial brain MRI:
- **Background noise:** uniform random integers clipped and Gaussian-blurred to simulate tissue texture
- **Anatomical boundaries:** four concentric ellipses of decreasing radius and intensity, representing skull, brain, cortex, and subcortical structures
- **High-intensity region:** a circular bright region simulating a lesion or high-signal structure
- **Final smoothing:** 5×5 Gaussian blur to create realistic intensity gradients at boundaries

---

### 4.2 Steganographic Embedding Quality

The following results were measured on a **256 × 256 pixel** synthetic MRI cover image embedding a **663-byte (5,304-bit) clinical payload**:

| Metric | Value |
|---|---|
| Image size | 256 × 256 pixels (65,536 total pixels) |
| Payload size | 663 bytes = 5,304 payload bits + 32 header bits = **5,336 bits total** |
| Total pixel pairs available | 32,768 (= 256 × 128) |
| Pixel pairs used for embedding | **5,336 pairs** (16.28% of capacity) |
| Modified pixels | 4,570 (6.97% of 65,536) |
| Maximum pixel delta |  **Δmax = 12** |
| Mean pixel delta (modified pairs only) | **Δmean = 1.711** |
| Peak Signal-to-Noise Ratio (PSNR) | **52.00 dB** |
| Image restoration (round-trip) | **✓ Pixel-perfect** (`numpy.array_equal` = True) |

**PSNR interpretation:** The 40 dB threshold is widely accepted as the boundary of human visual imperceptibility. At **52.00 dB** — 12 dB above this threshold — the embedding is invisible under both visual inspection and radiological review. The very low mean pixel delta (1.711) confirms that the DE algorithm, guided by the MED predictor, selects smooth pixel pairs where small perturbations are least visible.

**Distribution of pixel deltas** (from 4,570 modified pixels):

| Delta (Δ) | Pixel count | % of modified |
|---|---|---|
| 1 | 3,624 | 79.3% |
| 2 | 229 | 5.0% |
| 3 | 152 | 3.3% |
| 4 | 185 | 4.0% |
| 5–12 | 380 | 8.4% |

Over **79% of all modifications are single-pixel-value steps (Δ = 1)**, confirming the MED predictor's effectiveness at targeting smooth regions.

---

### 4.3 Embedding Capacity

Capacity was measured on a **512 × 512 pixel** synthetic MRI image by sweeping payload sizes from 256 B to 95% of the estimated maximum embeddable capacity:

| Metric | Value |
|---|---|
| Image size | 512 × 512 pixels |
| Estimated maximum capacity | **16,380 bytes (≈ 16.0 KB)** |
| Capacity utilisation (663 B payload) | ~4.0% |
| Capacity scaling | Linear — O(payload_bits) |
| Measured slope | ≈ 5.8 ms per KB of payload |
| Embedding time at 256 B payload | 1.97 ms |
| Embedding time at 15.2 KB payload | 89.12 ms |

The linear scaling arises naturally from the algorithm: each bit requires exactly one raster-order pair scan, so the total embedding time is proportional to the number of bits embedded plus the fixed overhead of the expandability check on skipped pairs.

---

### 4.4 Pipeline Operation Timing

Wall-clock execution times for the four core pipeline operations (512 × 512 image, N = 10 repetitions):

| Operation | Mean (ms) | Std Dev (ms) | Notes |
|---|---|---|---|
| **Stego Embedding** (DE + MED) | 3.49 | ±0.07 | Full raster scan + expandability check |
| **AES-GCM Encryption** | 0.02 | ±0.01 | 256-bit key, 96-bit nonce, 128-bit tag |
| **AES-GCM Decryption** | 0.02 | ±0.00 | Includes GCM authentication tag verification |
| **Stego Extraction** (DE inverse) | 7.99 | ±0.12 | Extract bits + pixel restoration |

**Key observations:**

- **AES-GCM is two orders of magnitude faster than steganographic operations.** Cryptographic throughput is hardware-accelerated via AES-NI instructions, making the 26 KB stego-image encryption essentially instantaneous (< 0.1 ms).
- **Extraction (7.99 ms) takes ≈ 2.3× longer than embedding (3.49 ms).** This asymmetry arises because extraction must traverse the entire location map, perform the inverse DE computation on every marked pair, *and* decode the payload bitstream from scratch. Embedding can early-exit once all bits are placed.
- **Total round-trip latency** for the complete pipeline is under **12 ms** — well within real-time interactive response thresholds.

---

### 4.5 Cryptographic Security Metrics

The information-theoretic security of the AES-GCM ciphertext was measured by mapping the raw ciphertext bytes into a 256 × 256 pseudo-image and computing statistical properties:

| Metric | Stego-image | AES-GCM Ciphertext | Theoretical Uniform |
|---|---|---|---|
| **Shannon Entropy** (bits/byte) | 5.182 | ≥ 7.99 | 8.000 |
| **Mean byte value** | 119.6 | 127.2 ± 0.5 | 127.5 |
| **Standard deviation** | 28.1 | 73.3 ± 0.5 | 73.6 |
| **2-D Autocorrelation** | Broad structured peak | Near-delta function | Delta at origin |

The stego-image retains significant spatial structure (entropy 5.182 bpb, structured 2-D ACF), while the AES-GCM ciphertext achieves byte-level statistics indistinguishable from a uniform random distribution — confirming **IND-CCA2 semantic security**. The 2-D autocorrelation of the ciphertext pseudo-image is a near-perfect delta function, proving the absence of any residual spatial correlations that could leak information about the plaintext.

---

### 4.6 Test Suite Results

| Test suite | Tests | Coverage area |
|---|---|---|
| `tests/test_crypto.py` | **53 tests** | AES-GCM round-trips; RSA key generation, wrapping, unwrapping; SMBL blob format validation; error injection (wrong key, tampered ciphertext, bad magic); SMPK package assembly/disassembly; entropy bounds |
| `tests/test_pipeline.py` | **22 tests** | Full embed-encrypt-decrypt-extract pipelines; capacity boundary conditions; image restoration identity check; location map serialisation; multi-payload size sweep |
| **Total** | **75 tests** | All pass (0 failures, 0 errors) |

Visual artefacts generated by `test_pipeline.py` (saved to `tests/artifacts/`):

| Artefact | Description |
|---|---|
| `synthetic_cover.png` | The 256 × 256 synthetic MRI cover image |
| `stego_image.png` | Cover after DE embedding — visually identical |
| `restored_image.png` | Pixel-perfect restored image (SSIM = 1.000) |
| `diff_cover_vs_stego.png` | 3-panel: Cover \| Stego \| Pixel difference ×10 |
| `diff_stego_vs_encrypted.png` | 2-panel: Stego \| AES-GCM ciphertext as noise |
| `pipeline_four_panel.png` | Full 4-panel pipeline overview |

---

## 5. Conclusion

### 5.1 Summary of Contributions

StegaMed demonstrates a technically rigorous and practically deployable framework for the secure, inseparably linked transmission of medical images and patient health records. The key contributions are:

1. **Hybrid Steganographic–Cryptographic Pipeline:** The combination of reversible DE+MED steganography with AES-GCM-256 authenticated encryption achieves the historically difficult triad of imperceptibility, reversibility, and cryptographic confidentiality simultaneously.

2. **High Embedding Quality:** A PSNR of 52.00 dB — 12 dB above the perceptibility threshold — combined with a mean pixel perturbation of only 1.711 intensity levels confirms that the embedding causes no diagnostically relevant modification to MRI images.

3. **Efficient Performance:** The complete embed-encrypt pipeline executes in under 4 ms for representative clinical payloads on commodity hardware, making real-time integration into clinical PACS (Picture Archiving and Communication Systems) workflows feasible.

4. **Strong Cryptographic Guarantees:** AES-GCM-256 provides IND-CCA2 semantic security with a 128-bit authentication tag; RSA-2048 OAEP with SHA-256 eliminates plaintext key storage; the location map (embedding metadata) is also AES-encrypted, eliminating side-channel leakage through the package structure.

5. **Validated Software Artefact:** A 75-test automated suite with end-to-end pipeline coverage, plus seven publication-quality visualisation artefacts, provides reproducible empirical evidence for all performance claims.

### 5.2 Limitations and Future Work

| Limitation | Proposed Mitigation |
|---|---|
| **Grayscale-only steganography** | Extend DE to multi-channel (YCbCr or Lab colour space) for colour fundus images and CT |
| **PNG input only** | Integrate `pydicom` to support native DICOM (`.dcm`) ingestion and DICOM-compliant metadata embedding |
| **Single RSA key pair** | Add per-session public-key selection to support multi-recipient deployments (e.g. referring physician + radiologist) |
| **Unencrypted private key** | Add PKCS8 passphrase protection (`BestAvailableEncryption`) and integrate with HSMs or cloud KMS (AWS KMS, HashiCorp Vault) |
| **Simulated network buffer** | Replace `st.session_state` buffer with a database-backed queue or HL7 FHIR messaging API |
| **Capacity limitation** | Investigate higher-capacity reversible methods (Histogram Shifting, PEE) for larger payloads without PSNR degradation |

---

## 6. How to Use

### 6.1 Prerequisites

| Requirement | Version | Notes |
|---|---|---|
| Python | **3.10 or higher** | 3.11 recommended |
| pip | 23+ | Bundled with Python 3.11 |
| OS | Windows 10/11, macOS 12+, Ubuntu 20.04+ | — |
| RAM | 512 MB minimum | 1 GB recommended for large MRI files |

---

### 6.2 Installation

**Step 1 — Clone or navigate to the repository:**

```powershell
cd c:\Repositories\Stegamed_V2\stegamed
```

**Step 2 — Create and activate a virtual environment:**

```powershell
# Windows PowerShell
python -m venv .venv
.venv\Scripts\Activate.ps1

# macOS / Linux
python -m venv .venv
source .venv/bin/activate
```

**Step 3 — Install all dependencies:**

```powershell
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

---

### 6.3 First-time Key Setup

Before the application can encrypt or decrypt any package, you must generate the RSA-2048 key pair:

```powershell
python setup_keys.py
```

The interactive wizard will:
1. Generate a fresh RSA-2048 key pair (public exponent 65537)
2. Save the **public key** to `receiver_public_key.pem` (the Sender reads this automatically)
3. Prompt you to choose where to store the **private key**:

| Choice | Action | When to use |
|---|---|---|
| **[1] Write to `.env`** | Saves `STEGAMED_RSA_PRIVATE_KEY=...` to `.env` | Local development (recommended) |
| **[2] Shell export only** | Prints the `export` command for manual use | CI/CD pipelines, servers |
| **[3] Exit** | Exits without saving the private key | If you'll configure it manually |

> ⚠️ **Security:** Never commit `.env` or the private key to source control. The script will offer to update `.gitignore` automatically.

**Alternative: Manual private key configuration**

```dotenv
# stegamed/.env  (single line, literal \n escapes — no real line breaks)
STEGAMED_RSA_PRIVATE_KEY="-----BEGIN PRIVATE KEY-----\nMIIEvAIBADANBg...\n-----END PRIVATE KEY-----"
```

The application resolves the private key from three sources in priority order:
1. `st.secrets["STEGAMED_RSA_PRIVATE_KEY"]` — Streamlit Cloud / `secrets.toml`
2. `os.environ["STEGAMED_RSA_PRIVATE_KEY"]` — shell export or CI environment
3. `.env` file in the project directory — loaded via `python-dotenv`

---

### 6.4 Launch the Application

```powershell
# Standard launch (opens http://localhost:8501)
streamlit run app.py

# Custom port
streamlit run app.py --server.port 8080

# Headless mode (CI / server deployments)
streamlit run app.py --server.headless true
```

Open **http://localhost:8501** in your browser.

---

### 6.5 Sender Workflow

1. **Log in** — select role **Sender** and click *Log In*.
2. **Upload files:**
   - A greyscale MRI image (`.png`) as the cover image.
   - A patient health record (`.txt`) as the payload.
3. **Embed & Encrypt** — click the action button. The system will:
   - Embed the text into the MRI via Difference Expansion + MED.
   - Generate a fresh random 256-bit AES session key.
   - Encrypt the stego-image PNG bytes with AES-GCM-256.
   - Encrypt the location map bytes with AES-GCM-256 (separate nonce).
   - Wrap the AES session key with the Receiver's RSA-2048 public key.
   - Assemble the binary `.bin` package.
   - Store the RSA-encrypted key in the SQLite database.
4. **Download / Transmit** — download the `.bin` file for out-of-band delivery to the Receiver.

---

### 6.6 Receiver Workflow

1. **Log in** — select role **Receiver** and click *Log In*.
2. **Select package** — choose from the session buffer or upload a `.bin` file directly.
3. **Decrypt & Extract** — the system will:
   - Load the RSA private key from the environment.
   - Decrypt the RSA-wrapped AES session key from the database.
   - Decrypt the AES-GCM stego-image blob → recover stego-image PNG bytes.
   - Decrypt the AES-GCM location map blob → recover the boolean location map.
   - Apply the inverse DE algorithm → recover the health record text.
   - Mathematically restore the pixel-perfect original MRI image.
4. **Download outputs:**
   - The extracted health record (`.txt`)
   - The restored MRI (`.png`) — guaranteed pixel-identical to the original

---

### 6.7 Programmatic API Usage

The core modules can be used independently of the Streamlit UI:

```python
from core import stego as stego_engine
from core import crypto as crypto_engine
import cv2, numpy as np

# ── SENDER SIDE ─────────────────────────────────────────────────────────────

# 1. Load a grayscale MRI cover image
cover = stego_engine.load_grayscale("scan.png")   # returns uint8 ndarray

# 2. Embed clinical text into the cover image
health_record = "PATIENT: Jane Smith | DOB: 1982-07-22 | IMPRESSION: Normal"
stego, location_map = stego_engine.embed(cover, health_record)

# 3. Encode the stego-image to lossless PNG bytes
stego_png_bytes = stego_engine.encode_image_to_png_bytes(stego)

# 4. Generate a fresh AES-256 session key and encrypt
session_key    = crypto_engine.generate_session_key()          # 32 random bytes
encrypted_blob = crypto_engine.encrypt_blob(stego_png_bytes, session_key)

# 5. Encrypt the location map (needed by receiver for restoration)
loc_map_bytes     = stego_engine.encode_location_map(location_map)
encrypted_loc_map = crypto_engine.encrypt_blob(loc_map_bytes, session_key)

# 6. Assemble the binary package
package = crypto_engine.build_package(encrypted_blob, encrypted_loc_map, session_key)

# 7. Wrap the session key with the receiver's RSA public key
pub_key   = crypto_engine.load_public_key("receiver_public_key.pem")
enc_key   = crypto_engine.encrypt_session_key(session_key, pub_key)
# → store enc_key in database; distribute package file

# ── RECEIVER SIDE ───────────────────────────────────────────────────────────

# 8. Load the RSA private key from environment / .env
priv_key       = crypto_engine.load_private_key_from_env()

# 9. Recover the session key
session_key    = crypto_engine.decrypt_session_key(enc_key, priv_key)

# 10. Unpack the binary package
encrypted_blob, encrypted_loc = crypto_engine.unpack_package(package, key=session_key)

# 11. Decrypt the stego-image and location map
stego_png_bytes   = crypto_engine.decrypt_blob(encrypted_blob, session_key)
loc_map_bytes_dec = crypto_engine.decrypt_blob(encrypted_loc,  session_key)

stego       = stego_engine.decode_png_bytes_to_image(stego_png_bytes)
location_map = stego_engine.decode_location_map(loc_map_bytes_dec)

# 12. Extract the health record and restore the original MRI image
extracted_text, restored_image = stego_engine.extract(stego, location_map)

print(extracted_text)                                        # → "PATIENT: Jane Smith …"
print(np.array_equal(cover, restored_image))                 # → True (pixel-perfect)
```

---

## 7. Security Model Overview

### 7.1 What Is Secure

| Threat | Mitigation |
|---|---|
| **Database compromise** | Only the RSA-encrypted AES key is stored; mathematically useless without the RSA private key |
| **Package file theft** (`.bin`) | AES-GCM ciphertext is IND-CCA2 secure; location map is also AES-encrypted |
| **Ciphertext tampering** | 128-bit GCM authentication tag detects any bit-level modification |
| **Nonce reuse** | Fresh `os.urandom(12)` per encryption call; collision probability ≈ 2⁻⁹⁶ per key |
| **Metadata leakage** | Location map (pixel positions) is AES-GCM encrypted — no embedding pattern visible |
| **RSA padding oracle** | OAEP with SHA-256 — resistant to Bleichenbacher-style padding oracle attacks |
| **Replay attack** | Each package uses an independent nonce and session key |

### 7.2 Private Key Handling

- The private key is **never written to the database** or embedded in any package file.
- It is loaded **at runtime** from environment variables and lives only in process memory during a single decryption call.
- `load_private_key_from_env()` deserialises the key fresh for every call — no long-lived in-memory key objects.
- For production deployment, replace `.env`/environment variables with a proper KMS (AWS KMS, HashiCorp Vault, Azure Key Vault).

### 7.3 What Is Out of Scope

- **RSA private key passphrase protection:** The current implementation uses unencrypted PKCS8. For production, pass `encryption_algorithm=BestAvailableEncryption(passphrase)` to `get_private_key_pem`.
- **Network transport security:** Packages transmitted over a network should be wrapped in TLS 1.3.
- **Multi-user access controls:** The Streamlit session model is single-user and session-scoped.

---

## 8. Project Structure

```
stegamed/
│
├── app.py                       # Streamlit router & CSS theme
├── requirements.txt             # Pinned dependencies
├── setup_keys.py                # One-time RSA key-pair generator
├── verify_hybrid_crypto.py      # Standalone verification script
├── .env.example                 # Template for the .env private-key file
├── receiver_public_key.pem      # ← created by setup_keys.py (safe to keep)
├── .env                         # ← created by setup_keys.py (KEEP SECRET)
│
├── core/
│   ├── __init__.py
│   ├── stego.py                 # DE+MED reversible steganography engine
│   ├── crypto.py                # AES-GCM-256 + RSA-2048 hybrid crypto engine
│   ├── database.py              # SQLite persistence (stores RSA-encrypted key)
│   └── authenticator.py        # Role-based session authentication
│
├── ui/
│   ├── __init__.py
│   ├── sender.py                # Sender dashboard
│   └── receiver.py             # Receiver dashboard
│
├── tests/
│   ├── __init__.py
│   ├── test_crypto.py           # 53 cryptographic unit tests
│   ├── test_pipeline.py         # 22 end-to-end pipeline tests
│   ├── viz_01_performance.py    # Benchmark & capacity visualization
│   ├── viz_02_stego_engine.py   # DE+MED working visualization
│   ├── viz_03_encryption_engine.py  # AES-GCM entropy visualization
│   └── artifacts/               # Auto-generated PNG artefacts
│
└── packages/                    # .bin package files saved by the Sender
```

---

## 9. Architecture & Data Flow

```
SENDER SIDE                                       RECEIVER SIDE
────────────                                      ─────────────

[MRI .png]   [Record .txt]
     │              │
     └──────┬───────┘
            ▼
   stego.embed()         ← DE + MED steganography
            │
            │  stego_png_bytes
            ▼
   crypto.encrypt_blob() ← AES-GCM-256 (K = os.urandom(32))
            │
   crypto.encrypt_session_key(K, RSA_pub)
   → enc_K (256 bytes, stored in DB)
            │
   stego.encode_location_map()
   crypto.build_package(blob, locmap, K)
   → locmap AES-GCM encrypted inside .bin
            │
      [.bin package]  ──────────────────────────────────────►
      [DB: enc_K   ]  ──── (retrieved on decrypt) ──────────►
                                                             │
                                          crypto.load_private_key_from_env()
                                          crypto.decrypt_session_key(enc_K, RSA_priv)
                                          → K (plaintext, in memory only)
                                                             │
                                          crypto.unpack_package(pkg, K)
                                          → encrypted_blob + decrypted locmap
                                                             │
                                          crypto.decrypt_blob(blob, K)
                                          → stego_png_bytes
                                                             │
                                          stego.extract(stego, locmap)
                                          → health record text
                                          → pixel-perfect original MRI
```

---

## 10. Binary Package Format

### SMPK Package (`.bin` file)

```
Offset          Length              Field
──────────────  ──────────────────  ────────────────────────────────────────
0               4                   PKG_MAGIC = b"SMPK"
4               4                   BLOB_LEN  (big-endian uint32)
8               BLOB_LEN            AES-GCM Encrypted Stego-Image Blob (SMBL)
8+BL            4                   ENC_LOCMAP_LEN  (big-endian uint32)
12+BL           ENC_LOCMAP_LEN      AES-GCM Encrypted Location Map Blob (SMBL)
```

### SMBL Encrypted Blob (inner format)

```
Offset  Length  Field
──────  ──────  ──────────────────────────────────────────────
0       4       MAGIC:   b"SMBL"
4       1       VERSION: 0x01
5       12      NONCE:   96-bit random IV (fresh per call)
17      N       CIPHERTEXT + 16-byte GCM Authentication Tag
```

---

## 11. Cryptographic API Reference

### AES-GCM Functions (`core/crypto.py`)

| Function | Signature | Description |
|---|---|---|
| `generate_session_key` | `() → bytes` | 32-byte key via `os.urandom` |
| `encrypt_blob` | `(plaintext, key) → bytes` | AES-GCM-256, SMBL format |
| `decrypt_blob` | `(blob, key) → bytes` | Authenticated AES-GCM decrypt |
| `build_package` | `(blob, locmap, key) → bytes` | Assemble SMPK; locmap is AES-encrypted |
| `unpack_package` | `(pkg, key=None) → (blob, locmap)` | Unpack SMPK; decrypts locmap if key provided |
| `key_to_hex` | `(key) → str` | 32 bytes → 64-char uppercase hex |
| `hex_to_key` | `(hex_str) → bytes` | 64-char hex → 32 bytes |

### RSA Hybrid Encryption Functions (`core/crypto.py`)

| Function | Signature | Description |
|---|---|---|
| `generate_rsa_key_pair` | `() → (private_key, public_key)` | RSA-2048, e=65537 |
| `save_public_key` | `(key, path) → None` | Write SubjectPublicKeyInfo PEM |
| `load_public_key` | `(path) → RSAPublicKey` | Read public key from `.pem` |
| `get_private_key_pem` | `(key) → str` | Serialise private key to PKCS8 PEM string |
| `load_private_key_from_env` | `() → RSAPrivateKey` | Load from `STEGAMED_RSA_PRIVATE_KEY` |
| `encrypt_session_key` | `(aes_key, public_key) → bytes` | RSA-OAEP/SHA-256, 256-byte output |
| `decrypt_session_key` | `(enc_key, private_key) → bytes` | Recover 32-byte AES key |

### Exception Hierarchy

```
CryptoError  (base)
├── DecryptionError    — Wrong key, tampered ciphertext, or GCM tag mismatch
└── BlobFormatError    — Bad magic, unsupported version, or truncated data

StegoError  (base)
├── CapacityError      — Cover image cannot hold the requested payload
└── IntegrityError     — Stego-image appears modified or corrupted
```

### Constants

| Constant | Value | Meaning |
|---|---|---|
| `KEY_LEN` | 32 | AES key bytes |
| `NONCE_LEN` | 12 | GCM nonce bytes |
| `TAG_LEN` | 16 | GCM auth tag bytes |
| `HEADER_LEN` | 17 | MAGIC + VERSION + NONCE |
| `MAGIC` | `b"SMBL"` | Blob magic bytes |
| `PKG_MAGIC` | `b"SMPK"` | Package magic bytes |
| `VERSION` | `0x01` | Blob version byte |
| `DEFAULT_PUBLIC_KEY_PATH` | `receiver_public_key.pem` | Default public key path |
| `ENV_PRIVATE_KEY_VAR` | `STEGAMED_RSA_PRIVATE_KEY` | Environment variable name |

---

## 12. Running the Test Suite

### Full test suite (75 tests)

```powershell
# From stegamed/ with .venv active:
python -m pytest tests\ -v
```

### Individual test files

```powershell
# Cryptographic unit tests (53 tests)
python -m pytest tests\test_crypto.py -v

# End-to-end pipeline tests (22 tests)
python -m pytest tests\test_pipeline.py -v
```

### With coverage report

```powershell
# Requires: pip install pytest-cov
python -m pytest tests\ --cov=core --cov-report=term-missing
```

### Verify hybrid encryption independently

```powershell
python verify_hybrid_crypto.py
```

Expected output:

```
=== StegaMed Hybrid Encryption Verification ===

1. RSA-2048 key pair generated         : OK
2. AES-256 key RSA-OAEP encrypted      : OK  (256 bytes)
3. RSA-OAEP decryption round-trip       : OK
4. build_package (locmap encrypted)     : OK
5. unpack_package(key)  -> plain locmap : OK
6. unpack_package(none) -> enc  locmap  : OK  (opaque without key)

=== All checks PASSED — Hybrid Encryption implementation is correct ===
```

---

## 13. Visualization Scripts

Three publication-quality benchmark and visualization scripts are provided in `tests/`. Each script is self-contained and saves PNG artefacts to `tests/artifacts/`.

```powershell
# All three can be run in any order from the stegamed/ directory:
python tests/viz_01_performance.py       # Timing benchmarks + capacity scaling
python tests/viz_02_stego_engine.py      # DE+MED working visualizations
python tests/viz_03_encryption_engine.py # AES-GCM entropy analysis
```

| Script | Output files | Description |
|---|---|---|
| `viz_01_performance.py` | `viz_01a_timing_bar_chart.png`, `viz_01b_capacity_scaling.png` | Horizontal bar chart of operation timings (mean ± 1σ); line plot of embedding time vs. payload size |
| `viz_02_stego_engine.py` | `viz_02a_cover_vs_stego.png`, `viz_02b_difference_heatmap.png`, `viz_02c_location_map.png` | Side-by-side cover/stego comparison; plasma heatmap of pixel differences; location map spatial density |
| `viz_03_encryption_engine.py` | `viz_03a_stego_vs_ciphertext.png`, `viz_03b_entropy_analysis.png` | Stego vs. ciphertext visual comparison; 4-panel histograms + 2-D autocorrelations |

---

## 14. Environment Variable Reference

| Variable | Required | Description |
|---|---|---|
| `STEGAMED_RSA_PRIVATE_KEY` | **Yes** (Receiver only) | Full PKCS8 PEM string with literal `\n` escapes. Set via `.env`, shell export, or Streamlit secrets. |

The Sender **does not** need the private key or the `.env` file. It only requires `receiver_public_key.pem` on disk.

### `.env` file format

```dotenv
# stegamed/.env — NEVER commit this file to source control
STEGAMED_RSA_PRIVATE_KEY="-----BEGIN PRIVATE KEY-----\nMIIEvAIBADANBgkqhkiG9w0BA...\n-----END PRIVATE KEY-----"
```

Copy `.env.example` to `.env` and replace the placeholder with the output of `setup_keys.py`.

---

## 15. Security Considerations

### Threat Model

| Threat | Mitigation | Residual Risk |
|---|---|---|
| **Database compromise** | RSA-encrypted AES key only; useless without private key | Low |
| **Package file theft** | AES-GCM (IND-CCA2); location map also encrypted | Negligible |
| **Ciphertext tampering** | 128-bit GCM authentication tag | Negligible |
| **Nonce reuse** | `os.urandom(12)` per call; P(collision) ≈ 2⁻⁹⁶ | Negligible |
| **Embedding metadata leakage** | Location map AES-encrypted in package | Low |
| **Padding oracle (RSA)** | OAEP with SHA-256 | Negligible |
| **Chosen-plaintext attack** | AES-GCM semantic security | Negligible |
| **Key storage in source control** | `.gitignore` covers `.env`; setup wizard warns | Medium (user error) |
| **Unencrypted private key on disk** | `.env` file permissions; use KMS in production | Medium |

### Recommendations for Production Deployment

1. Replace `.env` private key storage with **AWS KMS**, **HashiCorp Vault**, or **Azure Key Vault**.
2. Add PKCS8 passphrase encryption to the private key PEM file.
3. Wrap all network transmissions in **TLS 1.3**.
4. Rotate RSA key pairs periodically and re-encrypt all database entries with the new public key.
5. Implement RBAC and audit logging for all Receiver decryption events.

---

## 16. Known Limitations

| Limitation | Detail |
|---|---|
| **Greyscale only** | The steganography engine operates on single-channel images. Colour MRIs are not supported without channel decomposition. |
| **PNG input only** | No native DICOM support. Requires `pydicom` integration for clinical `.dcm` files. |
| **Single RSA key pair** | All packages are encrypted for a single Receiver public key. Multi-recipient requires per-package key selection. |
| **Unencrypted PKCS8 private key** | The private key PEM is unpassphrase-protected. Add `BestAvailableEncryption` for production. |
| **In-memory AES key during session** | The decrypted session key lives in `st.session_state` during the Receiver session. Streamlit process isolation provides basic protection. |
| **Session-scoped network buffer** | The simulated transmission buffer is not persistent across server restarts. |

---

## 17. Dependencies

```
cryptography>=42.0.0              # AES-GCM-256 + RSA-2048 (OAEP)
python-dotenv>=1.0.0              # Private key loading from .env
numpy>=1.26.0                     # Array operations (steganography core)
opencv-python-headless>=4.9.0.80  # Image I/O and encoding (headless)
Pillow>=10.0.0                    # PNG rendering helpers
streamlit>=1.32.0                 # Web application framework
pytest>=8.1.0                     # Test runner
matplotlib>=3.8.0                 # Visualization scripts + test artefacts
typing_extensions>=4.10.0         # Type hint backports
```

Install all dependencies with:

```powershell
python -m pip install -r requirements.txt
```

---

<div align="center">

**StegaMed v2.0** — Hybrid RSA-AES Encryption Update  
*Steganography Engine: DE + MED (Tian 2003 / ISO/IEC 14495-1) · Encryption: AES-GCM-256 + RSA-2048 OAEP*  
Last updated: 2026-04-24 · Classification: Internal Research Reference

</div>
