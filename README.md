<div align="center">

# Iniyavan K (`CreatorCause`)

**Full-Stack Software Engineer · Distributed &amp; Transactional Systems · Applied AI / Computer Vision · Application Security**

[![INTECHAIGHT Live Demo](https://img.shields.io/badge/Project_1-INTECHAIGHT_Live_Demo-2563eb?style=for-the-badge&logo=githubpages&logoColor=white)](https://creatorcause.github.io/intechaight-showcase/)
[![INTECHAIGHT Repo](https://img.shields.io/badge/GitHub-INTECHAIGHT_Showcase-0f172a?style=for-the-badge&logo=github&logoColor=white)](https://github.com/CreatorCause/intechaight-showcase)
[![FORGEFLOW Live Demo](https://img.shields.io/badge/Project_2-FORGEFLOW_Live_Demo-10b981?style=for-the-badge&logo=githubpages&logoColor=white)](https://creatorcause.github.io/forgeflow-showcase/)
[![FORGEFLOW Repo](https://img.shields.io/badge/GitHub-FORGEFLOW_Showcase-0f172a?style=for-the-badge&logo=github&logoColor=white)](https://github.com/CreatorCause/forgeflow-showcase)

</div>

---

### Engineering Focus &amp; Architectural Philosophy

I design and build deterministic, verifiable software systems across **Python (`FastAPI`, `SQLAlchemy 2.x`, `PyTorch`, `OpenCV`)**, **Java 21 LTS (`Spring Boot`, `Hibernate`, `Flyway`)**, **PostgreSQL 18 (`MVCC`, `FOR UPDATE SKIP LOCKED`, least-privilege RBAC)**, **React + TypeScript**, and **applied cryptography (`Ed25519`, `RS256 JWT`, `HMAC-SHA256`, Merkle trees)** within strict memory, latency, and `$0/mo` paid-API budgets.

- **Invariants Over Heuristics:** Separate cryptographic truth, signal recovery, statistical similarity, and legal claims — never blend independent proofs into one opaque heuristic.
- **Fail-Closed Cryptography &amp; Tenant Isolation:** Bind signed artifacts to immutable version IDs, isolate keys from SQL rows, pin SSRF socket IPs against TOCTOU rebinding, and enforce central RBAC.
- **Observable, Concurrency-Safe Persistence:** Back async pipelines with row-level `SKIP LOCKED` leases, idempotency keys, and reversible schema migrations verified against live PostgreSQL 18.

---

### Project 1 — **INTECHAIGHT V2**

> **Digital Asset Protection, Copyright Intelligence, Image Forensics &amp; Auditable Provenance Platform**  
> *(Full backend, AI/CV engines, React SPA, and Solidity contracts are maintained in a **Private** repository to protect IP; formal requirements, module boundaries, ADRs, algorithmic specifications, interactive Merkle simulator, UI captures, and walkthrough video are published openly.)*

| Reviewer Entry Point | What You Can Inspect Immediately | Link |
| :--- | :--- | :--- |
| **Interactive Portfolio &amp; Merkle Verifier** | Live WebCrypto SHA-256 Merkle proof simulator, interactive module/stack explorer, lightbox UI gallery, and full demo video | [**creatorcause.github.io/intechaight-showcase**](https://creatorcause.github.io/intechaight-showcase/) |
| **Public Technical Repository** | Executive README, Recruiter Fast-Scan Index, and CI-verified showcase artifacts | [**CreatorCause/intechaight-showcase**](https://github.com/CreatorCause/intechaight-showcase) |
| **Requirements, Modules &amp; Stack BOM** | Functional (`FR-01..12`), Hardware/Security NFRs, all `18` routers / `16` services / `103` DB tables, &amp; pinned versions | [**`REQUIREMENTS_AND_STACK.md`**](https://github.com/CreatorCause/intechaight-showcase/blob/main/docs/REQUIREMENTS_AND_STACK.md) |
| **ADRs, Algorithms &amp; Security Specs** | `ADR-001..006`, math invariants, STRIDE threat model, &amp; live PG18 verification evidence | [**`ARCHITECTURE_OVERVIEW.md`**](https://github.com/CreatorCause/intechaight-showcase/blob/main/docs/ARCHITECTURE_OVERVIEW.md) |

- **Modular Monolith &amp; Scale Topology:**
  - **API &amp; Domain Services (`FastAPI 0.162 + Pydantic 2.14`):** **`18`** versioned `/api/v1` router modules (**`162`** OpenAPI paths / **`207`** total operations including `/healthz`) delegating cleanly to **`16`** service modules, **`3`** repositories (`asset_repo`, `audit_repo`, `job_repo`), **`7`** core CV/crypto/PDF/blockchain kernels (`core/*`), and **`7`** scoped deterministic specialist agents (`asset_intelligence`, `similarity_investigation`, `forensics`, `provenance`, `monitoring`, `evidence`, `workflow`) behind mandatory human approval gates.
  - **Database &amp; Async Worker (`PostgreSQL 18.7 + SQLAlchemy 2.0.59 + Alembic 1.20.1`):** **`103`** tenant-isolated tables across `7` ORM modules (`identity` 12, `assets` 13, `protection` 9, `intelligence` 11, `rights_blockchain` 15, `investigations` 23, `platform` 20) managed by 4 reversible migrations (`0001..0004`), persisting an explicit **Asset Identity Graph** and driving a lease-based single-concurrency **`SELECT ... FOR UPDATE SKIP LOCKED`** worker.
  - **Frontend &amp; Blockchain Adapter:** **React `18.3` + TypeScript `5.9` + Vite `5.4` + Tailwind CSS + TanStack Query + Zod** spanning **`21`** route-protected &amp; public views (`AppShell`, Vault, Watermark/Protection Studios, Visual Search, Forensics, Rights, Discovery, Investigations, Provenance, Blockchain, Evidence, Public Verifier) + an ABI-introspected **ZKsync Era Sepolia (`Chain 300`)** provider adapter.
- **Requirements &amp; Resource Envelope (`$0/mo` Paid APIs &middot; Intel i5 / `8 GB RAM`):**
  - Strictly enforces **Category A (Free &amp; Local)** core runtime with **zero mandatory paid AI, vector DB, cloud storage, or RPC SaaS**; supports `HF_HUB_OFFLINE=1` local weight caching, `20 MB` / `40 MP` decompression-bomb upload caps, UUID-keyed `LocalStorageAdapter`, and `worker_concurrency=1` CPU scheduling.
- **Algorithms, Signal Processing &amp; Applied Computer Vision:**
  - **Watermarking (`DWT-DCT-SVD v4` &amp; `DCT-HVS v3`):** `YCrCb` luma isolation &rarr; 1-level **2D Haar DWT (`LL1`)** &rarr; `4x4` orthonormal **2D DCT** blocks &rarr; **SVD** dominant singular value adaptive HVS modulation + **`GF(2^8)` Reed-Solomon ECC** (`t_header=3`, `t_payload=5` bytes) + `{5, 3, 1}` spatial tile soft-combining + 4-pass closed-loop encoding verify + **`CRC-16/CCITT-FALSE` (`0x1021`)** &amp; legacy `v1..v4` backward decoding.
  - **Multi-Signal Similarity &amp; Geometric Alignment:** $D_4$ dihedral `8`-orientation hashing (`pHash`/`dHash`/`wHash`), **`6`-region `EfficientNet-B0`** (`[6, 6]`), **`2`-region `CLIP ViT-B/32`** (`512-D` `L2`-normalized `visual_projection`, `[2, 2]`), **`RootSIFT`** ($L_1 \rightarrow \sqrt{\cdot} \rightarrow L_2$) + Lowe `0.75` ratio + **`USAC_MAGSAC`** homography, `HSV` Bhattacharyya distance, and exact **Mann-Whitney $U$ `ROC-AUC`** threshold sweep calibration (`55..85`).
  - **Adversarial Cloaking &amp; Forensics:** $L_\infty$ **PGD** perturbations under Sobel edge saliency masking (quantified per-model feature drift), plus `8x8` MAD z-score anomalies across **JPEG ELA (`Q=90`)**, aligned SSIM deltas, Laplacian noise variance, and **ORB (`400` keypoints)** copy-move shift clustering.
- **Security, Cryptography &amp; Verification Rigor:**
  - Fail-closed versioned **`HmacKeyRing`**, PKCS8-encrypted **`Ed25519`** keys (`0o600` outside SQL rows), FK-locked **`ProtectionManifest.asset_version_id`**, strict non-escalating **`OWNER` RBAC &amp; `max_role` `X-API-Key`**, and TOCTOU-free socket IP-pinned webhook dispatch (`_PinnedHTTPSConnection`, redirects disabled).
  - **Observed Proof:** **`72/72`** Python unit/regression tests, **`7/7`** Vitest specs, **Pyrefly `0` / Ruff `0` / `tsc` `0` errors**, **PostgreSQL 18.7 `alembic check` zero drift (`12/12` disjoint `SKIP LOCKED` worker claims)**, and **headless Chrome Playwright E2E (`0` unexpected errors)**.
- **Software, Applications &amp; Pinned Packages (`INTECHAIGHT` Stack BOM):**
  - *Python (`3.10.9`):* `FastAPI 0.162.5`, `Uvicorn 0.54.0`, `Pydantic 2.14.4`, `SQLAlchemy 2.0.59`, `Alembic 1.20.1`, `psycopg 3.3.10`, `argon2-cffi 25.1.0`, `cryptography 51.0.1`, `PyTorch 2.11.0`, `torchvision 0.26.0`, `Transformers 5.5.0`, `OpenCV 4.13.0.92`, `NumPy 2.2.6`, `SciPy 1.15.3`, `PyWavelets 1.8.0`, `reedsolo 1.7.0`, `ImageHash 4.3.2`, `Pillow 12.2.0`, `ReportLab 4.4.10`, `Streamlit 1.56.0` (preserved 6-tab console), `pytest 9.2.0`, `Ruff 0.17.8`, `Pyrefly`.
  - *Frontend &amp; Chain:* `React 18.3.1`, `TypeScript 5.9.3`, `Vite 5.4.21`, `Tailwind CSS 3.4.19`, `React Router 6.30.6`, `TanStack Query 5.108.8`, `React Hook Form 7.93.0`, `Zod 3.25.76`, `Lucide React 0.468.0`, `Sonner 1.7.4`, `Vitest 2.1.9`, `Playwright`, `PostgreSQL 18.7`, `Solidity ^0.8.20`, `@matterlabs/hardhat-zksync ^1.6.2`, `ethers ^6.16.0`, `zksync-ethers ^6.21.0`.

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

| Domain | Verified Technologies &amp; Runtimes |
| :--- | :--- |
| **Python &amp; Applied AI / CV** | Python 3.10.9, FastAPI 0.162, Pydantic 2.14, SQLAlchemy 2.0, Alembic 1.20, PyTorch 2.11, `torchvision 0.26`, Hugging Face `Transformers 5.5` (`CLIP ViT-B/32`), OpenCV 4.13, NumPy, SciPy, `PyWavelets`, `reedsolo`, `ImageHash`, `ReportLab` |
| **Java &amp; Enterprise Backend** | Java 21 LTS, Spring Boot 4.2, Spring Security 7.2, Spring Data JPA / Hibernate 7, Flyway, Maven, JUnit |
| **Databases &amp; Concurrency** | PostgreSQL 18.7 (`MVCC`, `REPEATABLE READ`, `FOR UPDATE SKIP LOCKED`, `pg_advisory_xact_lock`), Argon2id, BCrypt |
| **Frontend &amp; Browser Testing** | React 18 / 19, TypeScript 5.9 / 7.0, Vite 5.4 / 8.4, Tailwind CSS, React Router, TanStack Query, React Hook Form, Zod, Vitest, React Testing Library, Playwright |
| **Cryptography &amp; Blockchain** | `Ed25519`, `RS256` JWT, `HMAC-SHA256` (`HmacKeyRing`), PKCS8, `SHA-256` / `Keccak-256` Merkle Trees, Solidity, Hardhat, `ethers.js`, ZKsync |
| **Tooling, Ops &amp; QA** | Git, GitHub Actions CI, GitHub Pages, Pyrefly, Ruff, `tsc`, PowerShell Ops Scripts |
