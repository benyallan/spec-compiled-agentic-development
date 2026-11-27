# AI_CONTEXT.min.md — Semantic Minification Guide & Template

> **Methodology:** SCAD (*Spec-Compiled Agentic Development*)  
> **Document Role:** Machine-Compiled Context Artifact (Zero-Fluff / High-Density)  
> **Purpose:** Eliminate linguistic noise, reduce token consumption per session by ~60–75%, and maximize LLM instruction adherence.

---

## 1. Before vs. After: Practical Example (Anonymized Retail/ERP System)

### BEFORE: Human-Readable Excerpt (`MASTER_SPEC.md` — ~310 tokens)

> During our domain immersion and physical audit, we discovered that the client operates in a retail store with unstable Wi-Fi in the stockroom and older checkout computers with only 4GB of RAM running Windows 10. Furthermore, they use ESC/POS thermal receipt printers connected via USB and serial weighing scales at the checkout counters. Because internet outages happen frequently during peak hours, the point-of-sale cannot depend on a constant cloud connection. Therefore, we decided to build a lightweight native desktop edge agent using Wails that runs locally on each checkout PC, communicates directly with the USB printer and serial scale, stores sales in a local SQLite database when offline, and synchronizes asynchronously with our central PostgreSQL database via a Go REST API hosted on a headless Linux VPS using Redis Streams as the message broker. Additionally, to prepare for future multi-branch expansion and changing tax rules, customer addresses and tax profiles must be stored in separate tables from the main customer record, and all tables must enforce multi-tenancy using a `tenant_id` ULID column. Finally, payment processing must go through an internal `PaymentProviderInterface` (starting with Stripe) so we can add or swap gateways later without touching core business logic.

---

### AFTER: AI-Compiled Context (`AI_CONTEXT.min.md` — ~95 tokens | ~69% reduction)

```text
STATE:PRE-PROD
ARCH:Hexagonal(Transport->App/DTO->Domain/Interface->Infra)
STACK:API=Go(REST/HTTPS);Edge=Wails(LowRAM<=4GB,Win10);LocalDB=SQLite;CloudDB=PostgreSQL;Queue=RedisStreams;Host=HeadlessLinuxVPS
EDGE_HW:Printer=ESC/POS(USB);Scale=Serial(Checkout);Offline=WriteLocalSQLite->AsyncSyncToCloudAPI
DB_RULES:PK=ULID(app-gen);MultiTenancy=SharedDB/SharedSchema(NOT_NULL tenant_id indexed on ALL tenant tables;enforce in repo layer);DecoupledTables=[customers,customer_addresses(1:N),customer_tax_profiles(1:N)]
CONTRACTS:Payment=PaymentProviderInterface(charge,refund,getStatus,verifyWebhookSignature)->Adapter:Stripe(NO direct vendor SDK in Domain/App)
```

---

## 2. Production-Ready `AI_CONTEXT.min.md` Template

*Copy the block below into your project root as `AI_CONTEXT.min.md` and compile your `MASTER_SPEC.md` rules into this dense key-value/symbolic format:*

```text
# SCAD_COMPILED_CONTEXT v1.0
STATE:PRE-PROD # Options: PRE-PROD (migrations editable, DB reset allowed) | PROD (additive migrations ONLY, NO destructive DB ops)
PROJECT:[Project_Code_Name]

# 1. TOPOLOGY & STACK
STACK:Backend=[Lang/Framework];Frontend=[Framework];Edge=[Desktop/Mobile_Stack];PrimaryDB=[DB];CacheQueue=[Broker];Host=[VPS/Cloud/Hybrid]
PROTOCOLS:Client<->API=[REST/GraphQL/gRPC];Realtime=[WS/SSE/None];Edge<->LocalUI=[Protocol:Port]
OFFLINE_CONTINGENCY:[Local_Storage_Strategy -> Sync_Mechanism]
HW_CONSTRAINTS:[Min_RAM/CPU | Peripherals: Printers/Scales/Scanners]

# 2. STRUCTURAL & DATA RULES (INVIOLABLE)
ARCH_LAYERS:[Transport -> Application(DTO) -> Domain(Entities/Interfaces) -> Infrastructure(Repos/Adapters)]
PK_STRATEGY:[ULID | UUIDv7 | AutoInc]
MULTI_TENANCY:[SharedDB_SharedSchema(tenant_id) | SchemaPerTenant | DBPerTenant] -> ENFORCE_AT:[Repository/Middleware]
DECOUPLED_ENTITIES:[EntityA <-> EntityB(1:N); EntityA <-> EntityC(1:1)]
EXTERNAL_INTERFACES:[InterfaceName(method1,method2)->InitialAdapter; Rule:Zero_Vendor_SDK_In_Domain]

# 3. CONVENTIONS & ERROR HANDLING
NAMING:DB=[snake_case];JSON=[snake_case|camelCase];Code=[Language_Idioms]
ERRORS:[TypedDomainErrors -> CentralHTTPMapper(RFC7807)]
SECURITY:[Auth_Mechanism | RBAC_Rules | Audit_Trail_Requirements]

# 4. TOKEN & EXECUTION DIRECTIVES
NAV_MODE:AST/DependencyGraph_First;NO_FullRepoScans;CompressLogs=RTK
SCOPE_RULE:Strict_Card_Boundary;PreExistingTestFailures=LogAndBlock_DO_NOT_FIX
QA_RULE:Diagnostic_Only;Zero_Direct_Code_Edits_In_QA
```

---

## 3. Prompt to Compile `MASTER_SPEC.md` into `AI_CONTEXT.min.md`

Whenever you create or update `MASTER_SPEC.md`, run this exact prompt with your AI architect:

> *"Read `MASTER_SPEC.md` and compile it into `AI_CONTEXT.min.md` following the SCAD Semantic Minification standard. Strip all narrative prose, adjectives, and filler words. Retain 100% of architectural constraints, lifecycle state (`PRE-PROD` vs `PROD`), hardware/offline limits, decoupled database entities, multi-tenancy rules, external interface contracts, and error/naming conventions using dense `KEY:VALUE` and symbolic notation."*
