# MASTER_SPEC — [Project Name]

> **Methodology:** SCAD (*Spec-Compiled Agentic Development*)  
> **Document Role:** Human-Readable Single Source of Truth (SSOT)  
> **Lifecycle State:** `PRE-PROD` *(Change to `PROD` once live with real customer data)*  
> **Last Updated:** YYYY-MM-DD  
> **Architect(s):** [Your Name / Team]

---

## 0. Executive Summary & Lifecycle State

* **System Purpose:** [1–2 sentences describing the core business value delivered to the client.]
* **Current Environment Mode:** `PRE-PROD` | `PROD`
  * *Rule:* If `PRE-PROD`, agents may reset databases and edit existing migrations. If `PROD`, destructive database operations are strictly prohibited and all schema changes must use additive migrations.

---

## Phase I: Reality & Topology Engineering (RTE)

### 1.1. Investigative Domain Immersion
* **Core Business Operation:** [Describe how the client makes money, processes orders, or executes their daily workflow.]
* **Identified Operational Bottlenecks:**
  * [Bottleneck 1: e.g., Manual double-entry between warehouse and billing]
  * [Bottleneck 2: e.g., Lack of real-time stock reservation during peak hours]
* **Legal & Regulatory Compliance Requirements:**
  * [Regulation 1: e.g., Tax invoicing rules (NF-e / VAT), LGPD/GDPR data retention, labor logs]
  * [Regulation 2: e.g., Mandatory audit trails for financial overrides]
* **Contingency & Failure Scenarios (Chaos Engineering):**
  * **Internet Outage:** [e.g., Local SQLite queue syncs automatically when connection returns]
  * **Power Outage:** [e.g., Atomic transactions prevent half-written records; UPS covers edge terminals for 30m]
  * **Human Operator Error:** [e.g., Role-based approval PIN required for discounts > 10% or cancellations]
* **Proactively Proposed Features (Beyond Client Request):**
  * [Feature A: e.g., Automated end-of-day cash reconciliation report]
  * [Feature B: e.g., Offline heartbeat monitor for edge devices]

### 1.2. Physical & Edge Infrastructure Audit
* **Existing Client Hardware:**
  * [Workstations: e.g., 4x Windows 10 PCs, 4GB RAM, Intel i3 — requires low memory footprint]
  * [Mobile/Field: e.g., Android 11+ handheld scanners]
* **Peripherals & Edge Devices:**
  * [Device 1: e.g., ESC/POS Thermal Receipt Printer via USB/Serial]
  * [Device 2: e.g., USB HID Barcode Scanner]
  * [Device 3: e.g., Serial Weighing Scale (Protocol X)]
* **Network & Physical Environment:**
  * [Connectivity: e.g., Unstable Wi-Fi in warehouse; wired LAN at checkout counters]
  * [Environment: e.g., High dust/heat; touch targets must be >= 48px for gloved/fast operation]

### 2.1. Polyglot Ecosystem Selection
| Module / Component | Role & Responsibility | Selected Stack | Rationale (Tied to 1.1 & 1.2) |
| :--- | :--- | :--- | :--- |
| **Core API** | Business rules, auth, billing, multi-tenancy | [e.g., Go / Python / Java] | [High concurrency, strict typing] |
| **Edge Desktop Agent** | Local peripheral bridge (printers/scales) | [e.g., Wails / Tauri / Rust] | [Low RAM usage on 4GB client PCs] |
| **Field Mobile App** | Offline-first inventory & order capture | [e.g., Flutter] | [Native offline SQLite + camera scan] |
| **Primary Database** | Transactional & fiscal records | [e.g., PostgreSQL] | [ACID compliance, relational integrity] |
| **Cache / Queue Store** | Async jobs, rate limiting, ephemeral state | [e.g., Redis] | [Lightweight footprint, low ops cost] |

### 2.2. Topological Refinement & Trade-offs
* **Communication Protocols:**
  * Client $\leftrightarrow$ Core API: [e.g., RESTful JSON over HTTPS]
  * Real-time Events / Notifications: [e.g., WebSockets / Server-Sent Events]
  * Edge Agent $\leftrightarrow$ Local Browser/UI: [e.g., Localhost WebSocket on port `XXXX`]
* **Messaging & Async Processing:**
  * [e.g., Redis Streams chosen over Apache Kafka to avoid cluster maintenance overhead for < 50k events/day.]
* **Hosting & Deployment Topology:**
  * [e.g., Linux VPS (Docker Compose, headless) for Core API + Local Edge Binary on client terminals.]

---

## Phase II: Structural Architecture & Evolutionary Design (SAED)

### 1.1. Strategic Entity Granularity & Decoupling
* **Decoupled Entities (Future-Proofing):**
  * `customers` $\leftrightarrow$ `customer_addresses` (1:N): Separated to support multiple delivery/billing addresses and historical shipping logs.
  * `customers` $\leftrightarrow$ `customer_tax_profiles` (1:1 or 1:N): Isolated to handle changing fiscal regimes without altering core identity records.
  * [Add project-specific entity separations here...]

### 1.2. Multi-Tenancy Strategy & Data Boundaries
* **Isolation Model:** `Shared Database, Shared Schema` | `Schema-per-Tenant` | `Database-per-Tenant`
* **Tenant Resolution Mechanism:** [e.g., Extracted from JWT `tenant_id` claim + verified via `X-Tenant-ID` header / subdomain.]
* **Inviolable Data Rule:** Every tenant-scoped table MUST include a non-nullable `tenant_id` indexed column, and all repository queries MUST enforce `tenant_id` filtering at the data-access layer.

### 2.1. External Service Abstraction (Interfaces & Adapters)
* **Payment Gateway Contract (`PaymentProviderInterface`):**
  * *Initial Adapter:* [e.g., Stripe / Pagar.me / MercadoPago]
  * *Required Methods:* `charge()`, `refund()`, `getStatus()`, `verifyWebhookSignature()`
  * *Rule:* Domain services must NEVER import vendor SDKs directly; all calls go through the interface to allow multi-gateway routing or zero-downtime provider swaps.
* **Other External Integrations:**
  * [e.g., `FiscalInvoiceInterface` (Adapter: FocusNFe), `StorageProviderInterface` (Adapter: S3-compatible)]

### 2.2. Engineering & Maintainability Standards
* **Primary Keys:** [e.g., ULID (time-ordered, URL-safe) generated at the application layer]
* **Layer Architecture:** [e.g., Clean / Hexagonal Architecture: `Transport (HTTP/WS)` $\rightarrow$ `Application (Use Cases / DTOs)` $\rightarrow$ `Domain (Entities / Interfaces)` $\rightarrow$ `Infrastructure (DB / External Adapters)`]
* **Error Handling:** [e.g., Typed domain errors mapped centrally to RFC 7807 Problem Details HTTP responses]
* **Code & Naming Conventions:** [e.g., `snake_case` for DB columns and JSON payloads; `camelCase` / `PascalCase` per language idioms]

---

## Phase III Compilation Notes (For AI Minification)
*When compiling this file into `AI_CONTEXT.min.md`, preserve 100% of:*
1. `Lifecycle State` (`PRE-PROD` vs `PROD`).
2. All entity separations, `tenant_id` rules, and primary key formats.
3. All interface contracts and architectural layer boundaries.
4. All hardware/offline constraints and communication ports/protocols.
