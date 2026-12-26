<div align="center">

# Iniyavan K (`CreatorCause`)

**Systems, Full-Stack &amp; Applied AI Engineer &middot; Distributed &amp; Transactional Architectures &middot; Computer Vision &middot; Application Security**

[![INTECHAIGHT Live Demo](https://img.shields.io/badge/Project_1-INTECHAIGHT_Live_Demo-2563eb?style=for-the-badge&logo=githubpages&logoColor=white)](https://creatorcause.github.io/intechaight-showcase/)
[![INTECHAIGHT Repo](https://img.shields.io/badge/GitHub-INTECHAIGHT_Showcase-0f172a?style=for-the-badge&logo=github&logoColor=white)](https://github.com/CreatorCause/intechaight-showcase)
[![FORGEFLOW Live Demo](https://img.shields.io/badge/Project_2-FORGEFLOW_Live_Demo-10b981?style=for-the-badge&logo=githubpages&logoColor=white)](https://creatorcause.github.io/forgeflow-showcase/)
[![FORGEFLOW Repo](https://img.shields.io/badge/GitHub-FORGEFLOW_Showcase-0f172a?style=for-the-badge&logo=github&logoColor=white)](https://github.com/CreatorCause/forgeflow-showcase)

</div>

---

### Engineering Focus &amp; Design Philosophy

> *"Simplicity and invariants are prerequisites for reliability under concurrency."*

I architect and build verifiable, local-first, production-structured systems across **Python (`FastAPI`, `SQLAlchemy 2.x`, `PyTorch`, `OpenCV`)**, **Java 21 LTS (`Spring Boot 4.2`, `Spring Security 7.2`, `Hibernate 7.4`, `Flyway`)**, **PostgreSQL 18 (`MVCC`, `REPEATABLE READ`, `FOR UPDATE SKIP LOCKED`, `pg_advisory_xact_lock`, 4-class SQL RBAC)**, **React + TypeScript**, and **applied cryptography (`Ed25519`, `RS256` JWT, `HMAC-SHA256`, Merkle trees)** within strict latency, `<= 1 GB` memory, and zero-paid-API constraints.

1. **Mathematical Invariants Before Code:** Zero-sum ledger conservation, discrete-event pool separation, finite-state partitions, and formal invariants are enforced at the domain and SQL layers—never left to UI validation.
2. **Explicit Concurrency Boundaries:** Multi-query analysis runs inside short `REPEATABLE READ, READ ONLY` MVCC snapshots while mutations serialize via deterministic total-order `PESSIMISTIC_WRITE` (`(table_rank, UUID)`), per-key allocation guards, and `FOR UPDATE SKIP LOCKED` leases—eliminating torn reads and `AB-BA` deadlocks.
3. **Defense-in-Depth &amp; Fail-Closed Security:** Non-owner database runtime roles, short in-memory asymmetric tokens, key-ID pinning, SSRF socket pinning, and `SHA-256` payload idempotency fail closed under replay, privilege escalation, or transient network failure.

---

### Flagship Systems at a Glance (Recruiter 10-Second Scan)

| Order | System | Domain &amp; Stack | Core CS, Systems &amp; Verification Proofs | Links |
| :---: | :--- | :--- | :--- | :--- |
| **#1** | **INTECHAIGHT V2** | Digital Asset Forensics &amp; Provenance (`FastAPI`, `PostgreSQL 18`, `PyTorch`, `OpenCV`, `React 18`, `ZKsync`) | `DWT-DCT-SVD v4` watermarking, `RootSIFT` + `USAC_MAGSAC`, `L_∞ PGD` cloaking, `FOR UPDATE SKIP LOCKED` worker, `Ed25519`/`HmacKeyRing`, `72/72` backend specs, `7/7` Vitest specs | [**Live Demo**](https://creatorcause.github.io/intechaight-showcase/) &middot; [**Showcase**](https://github.com/CreatorCause/intechaight-showcase) |
| **#2** | **FORGEFLOW** | Manufacturing &amp; Supply Chain Control Tower (`Java 21`, `Spring Boot 4.2`, `PostgreSQL 18.7`, `React 19`, `TS 7.0`) | `O((D+S) log(D+S))` Two-Pool ATP, `15`-bucket PO conservation, `REPEATABLE READ` MVCC capture, acyclic total-order `PESSIMISTIC_WRITE`, `4`-class SQL RBAC, `5` ADRs + STRIDE, `57/57` backend specs | [**Live Demo**](https://creatorcause.github.io/forgeflow-showcase/) &middot; [**Showcase**](https://github.com/CreatorCause/forgeflow-showcase) |

---

### Systems Architecture Landscape

```mermaid
flowchart LR
    subgraph P1["Project #1: INTECHAIGHT V2 (AI Forensics & Provenance)"]
        CV["DWT-DCT-SVD v4 · CLIP ViT-B/32 · RootSIFT + USAC_MAGSAC · PGD Cloaking"]
        PW["FastAPI · SQLAlchemy 2.x · FOR UPDATE SKIP LOCKED Worker · 103 PG Tables"]
        CR1["Ed25519 + HmacKeyRing + ZKsync Era Provenance + SSRF Socket Pinning"]
        CV --> PW --> CR1
    end

    subgraph P2["Project #2: FORGEFLOW (Deterministic Supply Chain Control Tower)"]
        AL["O((D+S) log(D+S)) Two-Pool ATP · 15-Bucket PO FSM · 0-100 Normalized Ranker"]
        JV["Java 21 + Spring Boot 4.2 · REPEATABLE READ MVCC · Acyclic FOR UPDATE Order"]
        CR2["5-Min RS256 JWT + Refresh Families · 9-Role SoD · 22 Append-Only PG Tables"]
        AL --> JV --> CR2
    end
```

---

### Project 1 — **INTECHAIGHT V2**

> **Digital Asset Protection, Copyright Intelligence, Image Forensics &amp; Auditable Provenance Platform**  
> *(Core source code maintained in a Private repository to protect IP; architecture specifications, algorithmic complexity &amp; mathematical notes, security design, interactive Merkle verifier, UI screens, and walkthrough video are published openly.)*

- **Live Portfolio &amp; Interactive Merkle Verifier:** https://creatorcause.github.io/intechaight-showcase/
- **Public Technical Showcase Repository:** https://github.com/CreatorCause/intechaight-showcase
- **Systems Architecture:** Modular monolith in **FastAPI + SQLAlchemy 2.x + Alembic (`0001..0004`)**, **PostgreSQL 18 (`103` relational tables + persisted Asset Identity Graph)**, a lease-based single-concurrency **`FOR UPDATE SKIP LOCKED`** background worker, a **React 18 + TypeScript + Vite SPA**, and an ABI-introspected **ZKsync Era Sepolia** provenance adapter.
- **Algorithms, Signal Processing &amp; ML:**
  - **Watermarking (`DWT-DCT-SVD v4` &amp; `DCT-HVS v3`):** 1-level **2D Haar Discrete Wavelet Transform** (`LL1`), `4x4` orthogonal **2D DCT** blocks, **SVD** singular-value adaptive HVS masking, **$\text{GF}(2^8)$ Reed-Solomon** ECC, `{5, 3, 1}` spatial tile redundancy with soft-margin combining, closed-loop 4-pass encoding verification, and **`CRC-16/CCITT-FALSE` (`0x1021`)**.
  - **Multi-Signal Similarity (`D_4` + Deep Pyramid + Affine Invariance):** 8-orientation dihedral hashing (`pHash`/`dHash`/`wHash`), **6-region EfficientNet-B0** spatial pyramid, **2-region CLIP ViT-B/32** (`512-D` L2-normalized `visual_projection`), **RootSIFT** ($L_1 \rightarrow \sqrt{\cdot} \rightarrow L_2$) + **Lowe ratio (`0.75`)** + **`USAC_MAGSAC`** homography, HSV Bhattacharyya distance, and exact **Mann-Whitney $U$ ROC-AUC** threshold sweep calibration.
  - **Forensics &amp; Adversarial Cloaking:** **$L_\infty$ PGD** perturbation under Sobel edge saliency masking, `8x8` MAD z-score anomalies across **JPEG ELA (`Q=90`)**, aligned SSIM deltas, Laplacian noise variance, and **ORB (`400` keypoints)** copy-move spatial shift clustering.
- **Security &amp; Verification Rigor:** Fail-closed versioned **`HmacKeyRing`**, PKCS8 encrypted **`Ed25519`** (`0o600`), strict **`OWNER` RBAC &amp; role-capped `X-API-Key`**, **TOCTOU-free SSRF socket IP pinning** without redirects, foreign-key bound **`ProtectionManifest.asset_version_id`**, **`72/72` Python regression tests**, **`7/7` Vitest specs**, **Pyrefly `0` errors / Ruff `0` errors**, **PostgreSQL 18 `alembic check` zero drift (`12/12` disjoint worker claims)**, and **headless Chrome E2E**.

---

### Project 2 — **FORGEFLOW**

> **FORGEFLOW — Intelligent Manufacturing &amp; Supply Chain Control Tower**  
> *(Core source code maintained in a Private repository to protect IP; formal Architecture Decision Records `ADR-001`..`ADR-005`, Wait-For Graph deadlock proof, STRIDE threat model, verification &amp; disaster recovery report, GitHub Actions CI, interactive Two-Pool ATP &amp; 15-bucket PO visualizers, and `2m 29s` UI walkthrough video are published openly.)*

- **Live Interactive Showcase, Simulators &amp; Video:** https://creatorcause.github.io/forgeflow-showcase/
- **Public Technical Showcase Repository:** https://github.com/CreatorCause/forgeflow-showcase
- **Modular Monolith &amp; Precision Boundaries:** Vertical domain isolation (`api` &rarr; `application` &rarr; `domain` &larr; `infrastructure`, zero cross-module repository mutations) across **12 Backend Modules + Shared Kernel** (`identity`, `masterdata`, `supplier`, `bom`, `production`, `inventory`, `procurement`, `shipment`, `risk`, `simulation`, `operations`, `audit`, `shared`) and **12 Composite SPA Views** (*Login, Dashboard, Master Data, BOM &amp; Production, Inventory &amp; Two-Pool Forecast, Procurement &amp; Claims, Logistics &amp; Custody, Production Execution, Risk &amp; Recovery, Exceptions &amp; Notifications, Lazy Analytics, Admin &amp; Audit*), executing within `-Xms256m -Xmx1024m` heap &amp; `HikariCP <= 5` bounds, `NUMERIC(20,6)`/`NUMERIC(19,4)` `BigDecimal` precision, upward `CEILING` BOM rounding, UTC `TIMESTAMPTZ` vs. warehouse IANA `DATE` projection, and `RFC 9457 ProblemDetail` contracts.
- **Functional Specification &amp; Scope Boundaries:** **Core V1** (9-role RBAC/SoD, master data, immutable BOMs, priority production release, Two-Pool ATP, POs/15-bucket tranches, physical custody floor, MVCC scorecards, risk ranking/execution, JSONB audit); **V1.1** (consumption/output/variance closure, pre-acceptance replacements, 10-bucket post-acceptance claims, quantity-specific holds, internal transit transfers, exceptions/notifications/analytics); **V1.2** (snapshot-isolated What-If simulation sandbox with zero live DB writes) — strictly offline/local-first with zero fake external ERP/MES/carrier claims.
- **Software &amp; Pinned Package BOM:** Eclipse Temurin **JDK `21.0.13.1`** LTS, **Spring Boot `4.2.0`** BOM (Spring `7.1.0`, Security `7.2.0`, Hibernate `7.4.15.Final`, Flyway `12.11.0`, JUnit Jupiter `6.1.3`, Mockito `5.24.0`, AssertJ, Maven Wrapper `3.10.3`), Starters (`webmvc`, `data-jpa`, `security`, `security-oauth2-resource-server`, `validation`, `actuator`, `flyway`, `flyway-database-postgresql`, `postgresql`), **PostgreSQL `18.7`** (`V1`–`V8`, `67` tables); **Node.js `26.15.0`** LTS, `react@19.3.1`, `react-dom@19.3.1`, `react-router@8.5.5`, `typescript@7.0.2`, `vite@8.4.4`, `@vitejs/plugin-react@6.3.1`, `tailwindcss@4.3.5` + `@tailwindcss/vite`, `recharts@3.11.3`, `lucide-react@1.93.0`, `vitest@5.1.2`, `@testing-library/react@16.3.3`, `jsdom@31.3.0`.
- **Discrete-Event Algorithms &amp; Finite-State Automata:**
  - **Two-Pool Discrete-Event ATP Sweepline (`O((D + S) log(D + S))` time / `O(D + S)` auxiliary space):** Separates physically earmarked `Reserved` stock from `FreeNetBalance` with an opening overdue partition, demand-before-supply same-timestamp tie-breaking, deterministic priority queueing (`needBy > priority > approvedAt > UUID`), dual aggregate reconciliation (`ProjectedPhysical - UnreservedBacklog == TotalNetBalance`), and a synthetic terminal-horizon guard (`INCOMPLETE_HORIZON` &rarr; `ATP = null`).
  - **Quantity Conservation, Custody Floors &amp; Normalized Ranking:** Bijective **15-bucket PO tranche partition** (`∑ b_i = Q_auth`) routing pre-acceptance remedies inside `Q_auth`, isolated **10-bucket post-acceptance claim ledger** + quantity-specific **Inventory Holds**, monotonic physical custody floor (`effective_dispatched_qty = max(dispatch_evidence_qty, physically_received_qty)`), zero-sum double-entry ledger lines (`∑ signed_qty = 0`), and a `0–100` normalized recovery ranker strictly separating `cost_normalization_scale_INR` from hard `approved_budget_limit_INR` feasibility gates.
- **MVCC Concurrency &amp; Formal Deadlock Freedom:** **Two-Phase `REPEATABLE READ, READ ONLY` MVCC snapshot capture** executing pure computation outside DB locks with canonical `SHA-256` replay, mathematically acyclic **strict total-order `PESSIMISTIC_WRITE` (`(table_rank, UUID)` `O(M log M)` lock sorting)**, per-(warehouse, material) `demand_allocation_guards` phantom-insert serialization under `READ COMMITTED`, **`pg_advisory_xact_lock`** + partial unique index reversal serialization, and write-time `409 Conflict` version-vector freshness validation.
- **Cryptographic Auth, SQL Hardening &amp; Verification:** First-party `5`-min **`RS256` JWT** (`kid`-pinned + boot RSA keypair challenge) stored solely in JS memory + rotating **`HttpOnly` refresh token families** (`BroadcastChannel` multi-tab single-flight sync, `O(1)` reuse revocation), **SPA CSRF**, **`BCrypt(10)` + 5-failure lockout**, **non-hierarchical 9-role RBAC + Separation of Duties**, **4-class PostgreSQL least-privilege allowlists** (`22` append-only relations rejecting `UPDATE`/`DELETE`/`TRUNCATE`, `0` `TRUNCATE` grants), mandatory `SHA-256` `Idempotency-Key` payload locks, **`57/57` JUnit 6 + PostgreSQL 18.7 integration/concurrency tests**, **`7/7` Vitest specs**, **`0` `javac -Xlint:all` warnings across `280` files**, verified `pg_dump`/`pg_restore` balance parity, and automated **GitHub Actions CI (`Showcase Hygiene & Verification`)**.

---

### Core Technical Stack

| Layer | Technologies |
| :--- | :--- |
| **Python &amp; Applied AI** | Python 3.10, `FastAPI`, `Pydantic` v2, `SQLAlchemy` 2.x, `Alembic`, `PyTorch`, `torchvision`, Hugging Face `Transformers`, `OpenCV`, `NumPy`, `SciPy`, `PyWavelets`, `reedsolo` |
| **Java &amp; Enterprise Backend** | Java 21 LTS, Spring Boot 4.2.0, Spring Security 7.2, Spring Data JPA / Hibernate 7.4, Flyway, Maven 3.10.3, JUnit Jupiter 6.1.3 |
| **Databases &amp; Concurrency** | PostgreSQL 18.7 (`MVCC`, `REPEATABLE READ`, `FOR UPDATE SKIP LOCKED`, `pg_advisory_xact_lock`, 4-class SQL RBAC), `Argon2id`, `BCrypt(10)` |
| **Frontend &amp; Verification** | React 18 / 19.3, TypeScript 7.0, Vite 8.4, Tailwind CSS 4.3, React Router 8.5, TanStack Query, React Hook Form, Zod, `Recharts`, Vitest, Playwright |
| **Cryptography &amp; Provenance** | `Ed25519`, `RS256` JWT (`kid`-pinned), `HMAC-SHA256`, PKCS8, `SHA-256` / `Keccak-256` Merkle Trees, Solidity, Hardhat, `ethers.js`, ZKsync |
| **Quality &amp; Operations** | Git, GitHub Actions CI, GitHub Pages, `javac -Xlint:all`, Pyrefly, Ruff, `tsc`, ReportLab, PowerShell Automation |

---

### Selected Architecture Specs, ADRs &amp; Technical Documentation

| System | Engineering Artifact | Focus |
| :--- | :--- | :--- |
| **FORGEFLOW** | [`REQUIREMENTS_AND_STACK.md`](https://github.com/CreatorCause/forgeflow-showcase/blob/main/docs/REQUIREMENTS_AND_STACK.md) | Core V1 / V1.1 / V1.2 Spec, All 12 Domain Modules + `shared`, 12 SPA Views, 12-Step E2E Flow &amp; Pinned Software BOM |
| **FORGEFLOW** | [`ADR_SYSTEM_DESIGN.md`](https://github.com/CreatorCause/forgeflow-showcase/blob/main/docs/ADR_SYSTEM_DESIGN.md) | `ADR-001`–`ADR-005`: Monolith vs Microservices, Two-Pool ATP, Phantom Guards, Custody Floor, SQL Role Separation |
| **FORGEFLOW** | [`ARCHITECTURE_OVERVIEW.md`](https://github.com/CreatorCause/forgeflow-showcase/blob/main/docs/ARCHITECTURE_OVERVIEW.md) | `O((D+S) log(D+S))` Sweepline, Total-Order `(table_rank, UUID)` Wait-For Graph Deadlock Proof &amp; Concurrency Race Catalog |
| **FORGEFLOW** | [`SECURITY_DESIGN.md`](https://github.com/CreatorCause/forgeflow-showcase/blob/main/docs/SECURITY_DESIGN.md) | Full STRIDE Threat-Model Matrix, `RS256` Refresh Families (`BroadcastChannel`), 9-Role SoD &amp; 4-Class PostgreSQL Allowlists |
| **FORGEFLOW** | [`VERIFICATION_REPORT.md`](https://github.com/CreatorCause/forgeflow-showcase/blob/main/docs/VERIFICATION_REPORT.md) | `57/57` Backend Integration/Race Suites, `7/7` Vitest Specs, `0` Warnings (`280` Files) &amp; `pg_dump`/`pg_restore` DR Proof |
| **INTECHAIGHT V2** | [`intechaight-showcase`](https://github.com/CreatorCause/intechaight-showcase) | Interactive Merkle Verifier, Signal Processing Notes, Security Architecture &amp; Benchmark Showcase |
