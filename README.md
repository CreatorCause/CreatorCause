<div align="center">

# Iniyavan K (`CreatorCause`)

**Full-Stack Software Engineer &middot; Distributed &amp; Transactional Systems &middot; Applied AI / Computer Vision &middot; Application Security**

[![FORGEFLOW Live Demo](https://img.shields.io/badge/Live_Demo-FORGEFLOW_Showcase-10b981?style=for-the-badge&logo=githubpages&logoColor=white)](https://creatorcause.github.io/forgeflow-showcase/)
[![FORGEFLOW Repo](https://img.shields.io/badge/GitHub-FORGEFLOW_Repo-0f172a?style=for-the-badge&logo=github&logoColor=white)](https://github.com/CreatorCause/forgeflow-showcase)
[![INTECHAIGHT Live Demo](https://img.shields.io/badge/Live_Portfolio-INTECHAIGHT_Showcase-2563eb?style=for-the-badge&logo=githubpages&logoColor=white)](https://creatorcause.github.io/intechaight-showcase/)
[![INTECHAIGHT Repo](https://img.shields.io/badge/GitHub-INTECHAIGHT_Repo-0f172a?style=for-the-badge&logo=github&logoColor=white)](https://github.com/CreatorCause/intechaight-showcase)

</div>

---

### Engineering Focus

I design and build end-to-end, production-structured web platforms combining **Java 21 + Spring Boot** and **Python backend systems**, **React + TypeScript interfaces**, **deterministic database &amp; MVCC architectures**, **applied computer vision**, and **cryptographic security** engineered to run reliably within strict memory, cost, and operational constraints.

---

### Flagship Project 1 — **FORGEFLOW**

> **Deterministic Manufacturing &amp; Supply Chain Control Tower**  
> *(Core source code maintained in a Private repository to protect IP; architecture specs, security design, interactive Two-Pool ATP &amp; 15-bucket PO visualizers, verification report, and full UI walkthrough video are published openly.)*

- **Live Interactive Showcase &amp; Simulators:** https://creatorcause.github.io/forgeflow-showcase/
- **Public Technical Showcase Repository:** https://github.com/CreatorCause/forgeflow-showcase
- **Systems Architecture:** Modular monolith in **Java 21 LTS + Spring Boot 4.2.0** (`WebMVC`, `Spring Data JPA`, `Hibernate 7.4`, `Flyway V1–V8`), **PostgreSQL 18.7**, and a **React 19.3 + TypeScript 7.0 + Vite 8.4** SPA across **12 composite operational views**.
- **Algorithms &amp; Concurrency Engineering:** Chronological **Two-Pool Discrete-Event ATP Engine** in `O((D + S) log(D + S))`, **15-state PO tranche conservation** (`&Sigma; b_i = Q_auth`) + physical custody floor, **Two-Phase `REPEATABLE READ` MVCC snapshot capture** with canonical `SHA-256` replay, deterministic sorted **`SELECT ... FOR UPDATE`** locking, per-material allocation guards, and **`pg_advisory_xact_lock`** reversal serialization.
- **Security &amp; Verification Rigor:** First-party `5`-min **`RS256` JWT** (`kid`-pinned) with rotating `HttpOnly` refresh token families, **`BroadcastChannel`** multi-tab sync, **non-hierarchical 9-role RBAC + Separation of Duties**, **4-class PostgreSQL least-privilege allowlists** (`22` append-only relations denying `UPDATE`/`DELETE`/`TRUNCATE`), mandatory `Idempotency-Key` digests, **`57/57` JUnit + PostgreSQL tests**, **`7/7` Vitest specs**, and **`0` `javac -Xlint:all` warnings**.

---

### Flagship Project 2 — **INTECHAIGHT V2**

> **Digital Asset Protection, Copyright Intelligence, Image Forensics &amp; Auditable Provenance Platform**  
> *(Core source code maintained in a Private repository to protect IP; architecture, security design, benchmark reports, UI screenshots, and full walkthrough are published openly.)*

- **Live Portfolio &amp; Interactive Walkthrough:** https://creatorcause.github.io/intechaight-showcase/
- **Public Technical Showcase Repository:** https://github.com/CreatorCause/intechaight-showcase
- **Architecture:** Modular monolith across **React 18 + TypeScript + Vite**, **FastAPI + SQLAlchemy 2.x + Alembic**, **PostgreSQL 18 (103 tables)**, a single-concurrency **`FOR UPDATE SKIP LOCKED`** lease worker, and a **ZKsync Era Sepolia** provenance adapter.
- **Applied AI &amp; Signal Processing:** CPU-optimized lazy loading for **CLIP ViT-B/32 (`512-D`)**, **EfficientNet-B0**, **RootSIFT + `USAC_MAGSAC`** homography alignment, 8-orientation perceptual hashing, **`DWT-DCT-SVD v4` / `DCT-HVS v3`** watermarking (`Reed-Solomon` + `crc16_ccitt()`), HVS-PGD adversarial cloaking, and localized ELA/SSIM/ORB forensics.
- **Security &amp; Verification Rigor:** Fail-closed versioned **`HmacKeyRing`**, Ed25519 asymmetric signing (`0o600` PKCS8), strict **`OWNER` RBAC &amp; `ApiKey` privilege ceilings**, SSRF DNS-IP pinned outbound webhooks, **`72/72` Python regression specs**, **`7/7` Vitest specs**, **PostgreSQL 18 `alembic check` zero drift**, and **Playwright Chrome E2E** verification.

---

### Core Technical Stack

| Layer | Technologies |
| :--- | :--- |
| **Java &amp; Enterprise Backend** | Java 21 LTS, Spring Boot 4.2, Spring Security 7.2, Spring Data JPA / Hibernate 7, Flyway, Maven, JUnit 6 |
| **Python Backend &amp; Data** | Python, FastAPI, Pydantic, SQLAlchemy 2.x, Alembic, PostgreSQL 18, `psycopg 3`, Argon2id, BCrypt |
| **Frontend** | React 18 / 19, TypeScript 7, Vite 8, Tailwind CSS 4, React Router, TanStack Query, Recharts, Vitest, Playwright |
| **Computer Vision &amp; ML** | PyTorch, `torchvision`, Hugging Face `Transformers`, OpenCV, NumPy, SciPy, PyWavelets, Pillow, `reedsolo` |
| **Security &amp; Blockchain** | RS256 JWT, Ed25519, HMAC-SHA256, PKCS8, SPA CSRF, PostgreSQL RBAC Allowlists, Solidity, Hardhat, `ethers.js`, ZKsync |
| **Tooling &amp; Quality** | Git, GitHub Pages, Ruff, JUnit, AssertJ, ReportLab, PowerShell Automation |