<div align="center">

# Iniyavan K (`CreatorCause`)

**Full-Stack Software Engineer &middot; Distributed &amp; Transactional Systems &middot; Applied AI / Computer Vision &middot; Application Security**

[![INTECHAIGHT Live Demo](https://img.shields.io/badge/Project_1-INTECHAIGHT_Live_Demo-2563eb?style=for-the-badge&logo=githubpages&logoColor=white)](https://creatorcause.github.io/intechaight-showcase/)
[![INTECHAIGHT Repo](https://img.shields.io/badge/GitHub-INTECHAIGHT_Showcase-0f172a?style=for-the-badge&logo=github&logoColor=white)](https://github.com/CreatorCause/intechaight-showcase)
[![FORGEFLOW Live Demo](https://img.shields.io/badge/Project_2-FORGEFLOW_Live_Demo-10b981?style=for-the-badge&logo=githubpages&logoColor=white)](https://creatorcause.github.io/forgeflow-showcase/)
[![FORGEFLOW Repo](https://img.shields.io/badge/GitHub-FORGEFLOW_Showcase-0f172a?style=for-the-badge&logo=github&logoColor=white)](https://github.com/CreatorCause/forgeflow-showcase)

</div>

---

### Engineering Focus

I architect and implement production-structured software systems across **Python (`FastAPI`, `SQLAlchemy 2.x`, `PyTorch`, `OpenCV`)**, **Java 21 LTS (`Spring Boot`, `Hibernate`, `Flyway`)**, **PostgreSQL 18 (`MVCC`, `SKIP LOCKED`, least-privilege RBAC)**, **React + TypeScript**, and **applied cryptography (`Ed25519`, `RS256 JWT`, `HMAC-SHA256`, Merkle trees)** within strict latency, memory, and zero-paid-API budgets.

---

### Project 1 — **INTECHAIGHT V2**

> **Digital Asset Protection, Copyright Intelligence, Image Forensics &amp; Auditable Provenance Platform**  
> *(Core source code maintained in a Private repository to protect IP; architecture specifications, algorithmic complexity &amp; mathematical notes, security design, interactive Merkle verifier, UI screens, and walkthrough video are published openly.)*

- **Live Portfolio &amp; Interactive Merkle Verifier:** https://creatorcause.github.io/intechaight-showcase/
- **Public Technical Showcase Repository:** https://github.com/CreatorCause/intechaight-showcase
- **Systems Architecture:** Modular monolith in **FastAPI + SQLAlchemy 2.x + Alembic (`0001..0004`)**, **PostgreSQL 18 (`103` relational tables + persisted Asset Identity Graph)**, a lease-based single-concurrency **`FOR UPDATE SKIP LOCKED`** background worker, a **React 18 + TypeScript + Vite SPA**, and an ABI-introspected **ZKsync Era Sepolia** provenance adapter.
- **Algorithms, Signal Processing &amp; ML:**
  - **Watermarking (`DWT-DCT-SVD v4` &amp; `DCT-HVS v3`):** 1-level **2D Haar Discrete Wavelet Transform** (`LL1`), `4x4` orthogonal **2D DCT** blocks, **SVD** singular-value adaptive HVS masking, **$	ext{GF}(2^8)$ Reed-Solomon** ECC, `{5, 3, 1}` spatial tile redundancy with soft-margin combining, closed-loop 4-pass encoding verification, and **`CRC-16/CCITT-FALSE` (`0x1021`)**.
  - **Multi-Signal Similarity (`D_4` + Deep Pyramid + Affine Invariance):** 8-orientation dihedral hashing (`pHash`/`dHash`/`wHash`), **6-region EfficientNet-B0** spatial pyramid, **2-region CLIP ViT-B/32** (`512-D` L2-normalized `visual_projection`), **RootSIFT** ($L_1 ightarrow \sqrt{\cdot} ightarrow L_2$) + **Lowe ratio (`0.75`)** + **`USAC_MAGSAC`** homography, HSV Bhattacharyya distance, and exact **Mann-Whitney $U$ ROC-AUC** threshold sweep calibration.
  - **Forensics &amp; Adversarial Cloaking:** **$L_\infty$ PGD** perturbation under Sobel edge saliency masking, `8x8` MAD z-score anomalies across **JPEG ELA (`Q=90`)**, aligned SSIM deltas, Laplacian noise variance, and **ORB (`400` keypoints)** copy-move spatial shift clustering.
- **Security &amp; Verification Rigor:** Fail-closed versioned **`HmacKeyRing`**, PKCS8 encrypted **`Ed25519`** (`0o600`), strict **`OWNER` RBAC &amp; role-capped `X-API-Key`**, **TOCTOU-free SSRF socket IP pinning** without redirects, foreign-key bound **`ProtectionManifest.asset_version_id`**, **`72/72` Python regression tests**, **`7/7` Vitest specs**, **Pyrefly `0` errors / Ruff `0` errors**, **PostgreSQL 18 `alembic check` zero drift (`12/12` disjoint worker claims)**, and **headless Chrome E2E**.

---

### Project 2 — **FORGEFLOW**

> **Deterministic Manufacturing &amp; Supply Chain Control Tower**  
> *(Core source code maintained in a Private repository to protect IP; architecture specs, security design, interactive Two-Pool ATP &amp; 15-bucket PO visualizers, verification report, and full UI walkthrough video are published openly.)*

- **Live Interactive Showcase &amp; Simulators:** https://creatorcause.github.io/forgeflow-showcase/
- **Public Technical Showcase Repository:** https://github.com/CreatorCause/forgeflow-showcase
- **Systems Architecture:** Modular monolith in **Java 21 LTS + Spring Boot 4.2.0** (`WebMVC`, `Spring Data JPA`, `Hibernate 7.4`, `Flyway V1–V8`), **PostgreSQL 18.7**, and a **React 19.3 + TypeScript 7.0 + Vite 8.4** SPA across **12 composite operational views**.
- **Algorithms &amp; Concurrency Engineering:** Chronological **Two-Pool Discrete-Event ATP Engine** in `O((D + S) log(D + S))`, **15-state PO tranche conservation** (`sum b_i = Q_auth`) + physical custody floor, **Two-Phase `REPEATABLE READ` MVCC snapshot capture** with canonical `SHA-256` replay, deterministic sorted **`SELECT ... FOR UPDATE`** locking, per-material allocation guards, and **`pg_advisory_xact_lock`** reversal serialization.
- **Security &amp; Verification Rigor:** First-party `5`-min **`RS256` JWT** (`kid`-pinned) with rotating `HttpOnly` refresh token families, **`BroadcastChannel`** multi-tab sync, **non-hierarchical 9-role RBAC + Separation of Duties**, **4-class PostgreSQL least-privilege allowlists** (`22` append-only relations denying `UPDATE`/`DELETE`/`TRUNCATE`), mandatory `Idempotency-Key` digests, **`57/57` JUnit + PostgreSQL tests**, **`7/7` Vitest specs**, and **`0` `javac -Xlint:all` warnings**.

---

### Core Technical Stack

| Layer | Technologies |
| :--- | :--- |
| **Python &amp; Applied AI** | Python 3.10, FastAPI, Pydantic v2, SQLAlchemy 2.x, Alembic, PyTorch, `torchvision`, Hugging Face `Transformers`, OpenCV, NumPy, SciPy, `PyWavelets`, `reedsolo` |
| **Java &amp; Enterprise Backend** | Java 21 LTS, Spring Boot 4.2, Spring Security 7.2, Spring Data JPA / Hibernate 7, Flyway, Maven, JUnit |
| **Databases &amp; Concurrency** | PostgreSQL 18 (`MVCC`, `REPEATABLE READ`, `FOR UPDATE SKIP LOCKED`, `pg_advisory_xact_lock`), Argon2id, BCrypt |
| **Frontend &amp; E2E** | React 18 / 19, TypeScript, Vite, Tailwind CSS, React Router, TanStack Query, React Hook Form, Zod, Vitest, Playwright |
| **Cryptography &amp; Blockchain** | `Ed25519`, `RS256` JWT, `HMAC-SHA256`, PKCS8, `SHA-256` / `Keccak-256` Merkle Trees, Solidity, Hardhat, `ethers.js`, ZKsync |
| **Quality &amp; Operations** | Git, GitHub Pages, Pyrefly, Ruff, `tsc`, ReportLab, PowerShell Automation |
