# Nofil Habib

**B.Sc. Physics @ Technical University of Munich (TUM)** · Avicenna Scholar
Focus: **Statistical Finance**, **Computational Physics**, **Low-Latency Systems & Local AI Engineering**

Munich, Germany · [`nofil.habib@tum.de`](mailto:nofil.habib@tum.de)

---

## Research Background

* **Max Planck Institute for Quantum Optics (MPQ) — Attosecond Physics** *(Group of Prof. F. Krausz)*
  Built a Python statistical calibration pipeline for high-volume spectroscopy time series, combining systematic subsampling with eigenvalue decomposition to isolate dominant signal modes and applying Taylor-expansion drift normalization.
* **Institut für Kernphysik (WWU Münster) / CERN — ALICE & ATLAS Experiments**
  Applied particle identification algorithms for event topology reconstruction, assisted with detector QA for ALICE, and processed large-scale ATLAS (LHC) collision datasets in Python.

---

## Featured Systems Engineering Repositories

### 1. [Titan Stack — High-Performance Protocol Engineering](https://github.com/nofilhabib/titan-stack)
`Swift` · `CryptoKit` · `Security.framework` · `RFC 2617` · `HMAC-SHA1` · `JSON-RPC`
* Modularized SwiftPM systems stack implementing reconstructed **JSON-RPC 2.0** device adapters, **zero-latency preemptive RFC 2617 Digest Auth** + **HMAC-SHA1** pairing handshakes, a **60Hz/120Hz frame-rate-independent sub-pixel kinematic engine**, and C-level **`Security.framework` Keychain** credential storage.
* **Verified Benchmarks:** `43.69 µs` Digest header build (`22,890 ops/s`), `46.4 ns` kinematic tick (`0.00056%` of 120 Hz budget), and **47.5%–49.8% LAN latency reduction** by dropping steady-state requests from 2 RTTs to 1 RTT.

### 2. [High-Throughput Autonomous AI Systems (Digital Twin — MLX)](https://github.com/nofilhabib/digital-twin-mlx)
`Python` · `Apple MLX` · `LoRA` · `SQLite WAL` · `ETL` · `Regex`
* Streaming read-only SQLite ETL pipeline, deterministic **synthetic `chat.db` generator**, regex semantic quality gate & stylistic enforcement engine, **SQLite WAL-synchronized** real-time poller, and **Apple MLX LoRA** (`Llama 3 8B 4-bit`) fine-tuning/inference harness.
* **Verified Benchmarks:** **34,761 normalized pairs** exported from **80,566 scanned rows** in `1.046 s` (**77,022 rows/s**, **33,232 pairs/s**); **48,864 concurrent WAL polls** under active write load at **`0.008 ms` p50 / `0.026 ms` p99** with **0 SQLite lock errors** and **100% capture integrity**.

---

## Core Technical Stack

| Domain | Technologies |
| :--- | :--- |
| **Systems & Languages** | C++, Swift (Combine, CryptoKit, Security.framework), Python (NumPy, SciPy), Bash, Git, LaTeX |
| **AI & Data Systems** | Apple MLX, LoRA Fine-Tuning, High-Throughput Streaming ETL, SQLite WAL Concurrency |
| **Protocols & Security** | Static Binary/APK Protocol Reconstruction, RFC 2617 Digest Auth, HMAC-SHA1, Low-Latency Networking |
| **Quantitative Focus** | Statistical Calibration, Eigenvalue Mode Decomposition, Derivatives Pricing & Quantitative Finance |
