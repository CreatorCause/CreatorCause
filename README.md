<div align="center">

# Iniyavan K (`CreatorCause`)

**Full-Stack Software Engineer &middot; Applied AI / Computer Vision &middot; Application Security**

[![Portfolio Showcase](https://img.shields.io/badge/Live_Portfolio-INTECHAIGHT_Showcase-2563eb?style=for-the-badge&logo=githubpages&logoColor=white)](https://creatorcause.github.io/intechaight-showcase/)
[![Showcase Repo](https://img.shields.io/badge/GitHub-Showcase_Repo-0f172a?style=for-the-badge&logo=github&logoColor=white)](https://github.com/CreatorCause/intechaight-showcase)

</div>

---

### Engineering Focus

I design and build end-to-end, production-structured web platforms combining **Python backend systems**, **React + TypeScript interfaces**, **applied computer vision**, and **cryptographic security** engineered to run reliably within strict memory, cost, and operational constraints.

---

### Flagship Project — **INTECHAIGHT V2**

> **Digital Asset Protection, Copyright Intelligence, Image Forensics & Auditable Provenance Platform**  
> *(Core source code maintained in a Private repository to protect IP; architecture, security design, benchmark reports, UI screenshots, and full walkthrough are published openly.)*

- **Live Portfolio & Interactive Walkthrough:** https://creatorcause.github.io/intechaight-showcase/
- **Public Technical Showcase Repository:** https://github.com/CreatorCause/intechaight-showcase
- **Architecture:** Modular monolith across **React 18 + TypeScript + Vite**, **FastAPI + SQLAlchemy 2.x + Alembic**, **PostgreSQL 18 (103 tables)**, a single-concurrency **`FOR UPDATE SKIP LOCKED`** lease worker, and a **ZKsync Era Sepolia** provenance adapter.
- **Applied AI & Signal Processing:** CPU-optimized lazy loading for **CLIP ViT-B/32 (`512-D`)**, **EfficientNet-B0**, **RootSIFT + `USAC_MAGSAC`** homography alignment, 8-orientation perceptual hashing, **`DWT-DCT-SVD v4` / `DCT-HVS v3`** watermarking (`Reed-Solomon` + `crc16_ccitt()`), HVS-PGD adversarial cloaking, and localized ELA/SSIM/ORB forensics.
- **Security & Verification Rigor:** Fail-closed versioned **`HmacKeyRing`**, Ed25519 asymmetric signing (`0o600` PKCS8), strict **`OWNER` RBAC & `ApiKey` privilege ceilings**, SSRF DNS-IP pinned outbound webhooks, **`72/72` Python regression specs**, **`7/7` Vitest specs**, **PostgreSQL 18 `alembic check` zero drift**, and **Playwright Chrome E2E** verification.

---

### Core Technical Stack

| Layer | Technologies |
| :--- | :--- |
| **Backend & Data** | Python, FastAPI, Pydantic, SQLAlchemy 2.x, Alembic, PostgreSQL 18, `psycopg 3`, Argon2id |
| **Frontend** | React 18, TypeScript, Vite, Tailwind CSS, TanStack Query, React Hook Form, Zod, Vitest, Playwright |
| **Computer Vision & ML** | PyTorch, `torchvision`, Hugging Face `Transformers`, OpenCV, NumPy, SciPy, PyWavelets, Pillow, `reedsolo` |
| **Security & Blockchain** | Python `cryptography` (Ed25519, HMAC-SHA256, PKCS8), Solidity, Hardhat, `ethers.js`, ZKsync |
| **Tooling & Quality** | Git, Ruff, Python `unittest`, ReportLab, PowerShell Automation |
