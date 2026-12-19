# Ledger Lock

**PayLink Digital Wallet & Utility Bill-Payment Platform**

Ledger Lock is an Egyptian EGP digital wallet and utility bill-payment platform engineered for strict financial correctness, concurrency safety, and full operational auditability. It enables customers and retail agents to top up wallets, inquire about utility bills, and settle recurring payments while guaranteeing zero double charges, zero negative balances, and an immutable append-only financial ledger across concurrent requests and unreliable external biller networks.

---

## Repositories

| Repository | Stack | Purpose |
|:-----------|:------|:--------|
| [Ledger-Lock/back-end](https://github.com/Ledger-Lock/back-end) | Java 25, Spring Boot 4.1.2, PostgreSQL 17, Apache Kafka 3.9 | Modular monolith core platform: append-only ledger, 2-TX idempotent payment state machine, fraud rules, fee/commission engine, multi-protocol biller adapters, Kafka notifications, and settlement reconciliation. |
| [Ledger-Lock/front-end](https://github.com/Ledger-Lock/front-end) | Angular 22, Tailwind CSS v4, TypeScript, Vitest, Vercel | Role-aware Single Page Application for customers, retail agents, support staff, and administrators (`landing`, `auth`, `dashboard`, `wallet`, `payments`, `support`, `reconciliation`, `admin`). |

---

## Core Architecture & Guarantees

- **Immutable Append-Only Ledger:** Wallet `availableBalance` and `heldBalance` are never overwritten directly; every balance movement appends an immutable `LedgerEntry` (`TOP_UP`, `HOLD`, `RELEASE`, `CAPTURE`, `FEE_REVENUE`, `AGENT_COMMISSION`, `COMMISSION_REVERSAL`, `COMMISSION_RECOVERY`, `REFUND`) protected by PostgreSQL immutability triggers.
- **Strict Money Precision:** All monetary amounts, fees, and percentages use `BigDecimal` (`RoundingMode.HALF_UP`, scale `2` for EGP, `NUMERIC(19,2)` in PostgreSQL) on the backend and formatted `tabular-nums` EGP values on the frontend.
- **Concurrency & Idempotency:** Pessimistic row locking (`PESSIMISTIC_WRITE`) with a deterministic lock DAG, unique `idempotency_key` enforcement, and `409 Conflict` payload-mismatch protection prevent double charges and race conditions.
- **Payment State Machine & Timeout Safety:** Transitions follow `INITIATED` -> `FUNDS_HELD` / `REJECTED` -> `SENT_TO_BILLER` -> `COMPLETED` / `FAILED` / `UNKNOWN` -> `REFUNDED` (plus `COMPLETED` -> `REFUND_REQUESTED` -> `COMPLETED` / `REFUNDED`). Timed-out biller calls enter `UNKNOWN` with funds held and are re-queried (`1m`, `5m`, `15m`) rather than auto-refunded.
- **Multi-Protocol Biller Isolation:** Protocol-isolated adapters for `ElectroCo` (REST/JSON v1 & v2 with HMAC-SHA256), `AquaCo` (SOAP/XML), `TopUpNet` (async REST with deduplicated webhook callbacks), and `NetCo` (CSV batch export/ingestion).
- **Decoupled Eventing & Auditability:** After-commit Kafka events (`ledgerlock.payments.*`) drive bounded notification retries (`SMS`, `PUSH`, `EMAIL`), while every ledger movement and admin mutation writes an immutable `audit_logs` entry.
- **Role-Based Access Control (RBAC):** Self-contained stateless HS256 JWT authentication supporting `CUSTOMER`, `AGENT`, `SUPPORT`, and `ADMIN` roles.

---

## Live Endpoints

- **Web Application:** [Ledger Lock Front-End (Vercel)](https://github.com/Ledger-Lock/front-end)
- **Backend API & Swagger UI:** `https://ledger-lock-api.eyadsharkawy.tech/swagger-ui/index.html`

---

## Engineering & Quality Standards

- **Automated CI/CD:** GitHub Actions pipelines enforce formatting (`Spotless` / `Prettier`), linting (`Checkstyle` / `ESLint`), unit and integration tests (`JUnit 5` + `Testcontainers` + `ArchUnit` / `Vitest`), coverage gates, `SonarQube` quality gates, and automated deployments.
- **Documentation & ADRs:** Architecture Decision Records, Phase 1 Design Pack diagrams, requirements, and performance benchmarks are maintained in [Ledger-Lock/back-end/docs](https://github.com/Ledger-Lock/back-end/tree/main/docs).
