# Ledgeway AWS Architecture

## Platform Overview

Ledgeway is a gateway-first fintech platform for digital wallets and cross-currency transfers. Users register, complete KYC, hold balances in wallets, organize savings into "pots," spend via virtual cards, and send money to beneficiaries domestically or cross-currency via FX-quoted transfers, either one-time or scheduled/recurring.

Every request from the browser goes through a single API gateway, which authenticates the caller against the auth domain and fans the request out to one of six domain services, each owning a distinct slice of platform state:

| Service | What it does | Owns |
|---|---|---|
| `auth-service` | Handles signup, login, and checking that a session token is still valid | users, sessions, token issuance/introspection |
| `customer-service` (repo: `ledgeway-user-profile-service`) | Manages user profiles, identity verification (KYC), and saved transfer recipients | profiles, KYC state, beneficiaries |
| `wallet-ledger-service` | Holds every user's money balances, savings pots, cards, and the transaction ledger | wallets, balances, pots, cards, ledger entries |
| `transfers-service` (repo: `ledgeway-transfer-orchestrator-service`) | Coordinates sending money between users, including currency conversion and scheduling | quotes, FX rates, transfers, schedules, idempotency |
| `notifications-service` | Sends and stores in-app notifications about account activity | notification records, delivery state, in-app inbox |
| `operations-service` (repo: `ledgeway-audit-service`) | Internal tool for auditing activity and checking the platform is behaving correctly | audit events, reconciliation runs, feature flags |

Money movement follows a **reserve → settle/release** pattern so funds are never double-spent while a transfer is in flight, and every financial state change leaves an audit trail. Notification delivery and scheduled-transfer processing are asynchronous; everything else in the request path is synchronous, fronted by the single gateway.

## Functional Requirements

- Users can register, log in, and maintain an authenticated session.
- Users can complete KYC and see their verification/risk status before moving money.
- Users can create wallets, top up, view available/reserved balance, and view/export statements (CSV/PDF/JSON).
- Users can create pots and move money between wallet and pots.
- Users can create and manage virtual cards (freeze/unfreeze, simulate spend).
- Users can add beneficiaries and initiate transfers, including FX quotes for cross-currency transfers.
- Users can schedule one-time or recurring transfers.
- Users receive in-app notifications about account/transfer activity and can read/mark them.
- Ops/admin users can inspect audit events, run reconciliation checks, and manage feature flags.
- The platform must guarantee a transfer never loses or duplicates funds, even if a step fails mid-flight (idempotency + reserve/release/settle).

## Non-Functional Requirements

- **Security:** credentials and PII (KYC data, banking details) are the highest-sensitivity data in the system; auth is the single point every protected call depends on. Encryption in transit (TLS at the ALB) and at rest (RDS, S3, Secrets Manager). Only the load balancer is internet-facing; every service and data store sits in private subnets.
- **Scalability:** the gateway and domain services are stateless and must scale independently under load. The wallet/transfer path sees the highest and spikiest traffic (paydays, FX volatility events).
- **Availability:** auth-service and wallet-ledger-service are on the critical path of nearly every user action; an outage there effectively takes down the product. These get the strongest resilience posture: Multi-AZ, health-checked, auto-recovering.
- **Reliability/consistency:** the reserve/release/settle contract must be transactionally safe; async transfer processing must not lose jobs (queue durability) or double-process them (idempotency keys).
- **Observability:** with 6+ services in a single request path, distributed tracing and centralized logs/metrics are required to debug a single user-facing failure.
- **Auditability:** every financial state change must be traceable (who, what, when) and retained for compliance review.

## Back-of-the-Envelope Calculations

No production traffic data exists for this platform yet, so the following are reasoned assumptions for a realistic early-stage fintech (launched, real users, not yet at scale).

**User base**
- Registered users: 50,000
- Daily active users (DAU): 8,000 (~16%)
- Peak concurrent users: ~400 (5% of DAU)
- Growth: 2x over 12 months (50,000 → 100,000)

**Request volume**
- 8,000 DAU × 1.2 sessions/day × 15 calls/session = **~144,000 requests/day**
- 144,000 ÷ 86,400 seconds/day ≈ **1.7 req/s average throughput**; traffic isn't flat (it clusters around mornings/evenings/paydays), so applying an ~8-10x peak factor gives **~15-20 req/s sustained peak**, with occasional bursts to **~50 req/s**

**Transfers (the critical financial path)**
- 8,000 DAU × 0.3 transfers/active-user/day = **~2,400 transfers/day**
- 86,400 seconds/day ÷ 2,400 transfers ≈ **1 transfer every 36 seconds** on average. In reality transfers cluster around paydays, so the design needs to absorb bursts well above this average, not just the average itself

**Notifications**
- 2,400 transfers × ~1.5 notifications/transfer ≈ 3,600, plus other account activity (KYC updates, card actions) pushes the range to **~3,500-5,000/day**; trivial queue load, but the queue must be durable (no silent job loss)

**Storage growth**
- Ledger + audit entries: ~8MB/day → **~3GB/year** in Postgres: small enough that storage is not the sizing constraint (RDS minimum allocated storage is 20 GB, autoscaling enabled, covers years of this).
- Database instance size instead comes from connection count, not data volume: 6 domain services × 2-3 tasks each × ~10 pooled connections per task ≈ **120-180 concurrent connections** at worst case → **`db.t4g.medium`** (2 vCPU/4GB, ~340 max connections) gives comfortable headroom; its burstable (T-class) credit model also matches our traffic shape (mostly low, occasional payday spikes).
- KYC artifacts: ~400MB/day → **~145GB/year** in S3: the fastest-growing storage line, and exactly why it's object storage rather than in the relational database. This assumes self-hosted, compressed document storage (~100 new signups/day × ~4MB); it would be far lower if the KYC provider hosts documents itself (Ledgeway storing only a reference ID), or several times higher with uncompressed images or video liveness checks.

**What this tells us:** request/transfer volume is genuinely small for this design. This is not a "need Kubernetes on day one" scale: a modest auto-scaled container setup (2-3 tasks per service) comfortably covers peak. wallet-ledger-service and transfers-service are the components to scale/harden first, since payday bursts hit them hardest.

## Proposed AWS Architecture

See [`diagrams/ledgeway-aws-architecture.png`](../diagrams/ledgeway-aws-architecture.png) for the full diagram.

### Network layer

One VPC (`10.0.0.0/16`) across 2 Availability Zones:
- **Public subnets** (1 per AZ): only the Application Load Balancer, NAT Gateway, and Internet Gateway attachment live here.
- **Private application subnets** (1 per AZ): `ledgeway-web-app`, `ledgeway-api-gateway`, and all 6 domain services run here as ECS Fargate tasks. None have a public IP; only the ALB is internet-facing.
- **Private data subnets** (1 per AZ): RDS and ElastiCache, reachable only from the app subnets' security group.

### Compute: ECS Fargate

One Fargate service per repo, 2+ tasks each spread across both AZs for HA, autoscaling on ALB request count / CPU target tracking. wallet-ledger-service and transfers-service get higher task ceilings since they absorb payday bursts hardest.

**Why Fargate over EKS:** at ~15-20 req/s sustained peak this is genuinely small-scale traffic. Every service already ships a Dockerfile, so Fargate is a direct fit with no new deployment artifact needed. EKS adds a fixed control-plane cost (~$0.10/hr regardless of load) and real operational surface (cluster/node upgrades, RBAC, networking policies) that isn't justified when nothing in the codebase uses Kubernetes today. Fargate also removes server patching entirely, which a small team building a first AWS design shouldn't be carrying. EKS would make more sense if this were expected to grow into dozens of services across multiple teams. That's not where the current numbers point.

### How traffic enters / public vs private

Route 53 → Internet Gateway → public ALB (TLS termination) → path-based routing: `/` → web-app target group, `/api/*` → gateway target group. The gateway is the *only* way into the six domain services. They communicate over private service discovery (ECS Service Connect / Cloud Map internal DNS) and are never reachable from the ALB or the internet directly.

### Data / stateful components

- **RDS for PostgreSQL:** one Multi-AZ instance, private data subnet, encrypted at rest, automated backups + point-in-time recovery. **Schema-per-service with separate least-privilege credentials per service** (stored in Secrets Manager), rather than either a single shared schema or fully separate instances; see Trade-offs below for why.
- **ElastiCache for Redis:** one replication group (primary + replica, cross-AZ), used for exactly three things: auth session storage, the transfers due-job queue, and the notifications dispatch queue.
- **S3:** KYC artifact storage (versioned, encrypted, lifecycle policy to Infrequent Access after a retention window). This is the fastest-growing storage line per the calculations above.
- **SQS** (optional): standard queue, matching the SQS delivery-mode code already present in `notifications-service` (`src/routes/domain.js`, using the `@aws-sdk/client-sqs` `SQSClient`/`SendMessageCommand`). No DLQ: notifications aren't on the money-critical path, so a failed notification simply expiring after retries is an acceptable gap, not a real risk.

### How services communicate

| From | To | Type | Purpose |
|---|---|---|---|
| Gateway | Each of the 6 domain services | Synchronous HTTP (private service discovery) | Route every request to whichever service owns it |
| Gateway | auth-service | Synchronous | Token introspection on **every** protected request; the single most-called internal path in the system |
| transfers-service | wallet-ledger-service | Synchronous | Reserve / release / settle funds |
| transfers-service | operations-service | Synchronous | Write audit events |
| operations-service | transfers-service, notifications-service | **Pull-based polling** (async) | Reconciliation checks for stale state (matches current code; see Trade-offs) |
| transfers-service, notifications-service | Redis | Async (queue) | Background job processing (transfer due-jobs, notification dispatch) |
| customer-service, transfers-service | NAT Gateway → external providers | Async (outbound egress) | Optional KYC / FX rate / transfer processor integrations; provider webhook callbacks return via the same ALB/Internet Gateway path |

### Critical data path

Browser → ALB → gateway → auth-service (introspect) → target domain service → RDS. For transfers specifically: gateway → transfers-service → wallet-ledger-service (reserve) → RDS; transfer persisted → queued (Redis) → settle/release → RDS → operations-service (audit) → notifications-service (Redis/SQS).

### Source of truth for financial state

**wallet-ledger-service's tables in RDS** (`wallets`, `ledger_entries`) are the single source of truth for money state. Every other service's view of "money" is derived by calling it. Nothing else is allowed to hold an independent balance figure.

### What to scale first

wallet-ledger-service and transfers-service compute (via autoscaling target tracking): the back-of-envelope numbers show these absorb the payday-burst load hardest. Postgres is not the near-term bottleneck given ~3GB/year growth; if it ever becomes one, the first lever is a **read replica** for reporting/statement/reconciliation reads, before considering sharding.

## Assumptions and Trade-offs

**Sizing assumptions**
- 50,000 registered users / 8,000 DAU / 2x growth over 12 months, with no real production traffic data to validate against: a reasoned estimate for an early-stage, launched fintech product, not enterprise scale.
- Traffic isn't spread out evenly; it bunches up at busy times like paydays. That's why compute was sized for those busy peaks, not just the daily average.
- This is a design proposal only: no migration effort, cutover plan, or existing AWS environment is assumed.

**Compute: ECS Fargate over EKS**
- Trade-off accepted: less scheduling sophistication and less multi-cloud portability, in exchange for zero fixed control-plane cost and no new operational surface (cluster upgrades, RBAC, node patching) at a traffic level that doesn't need it. Revisit if the platform grows to dozens of services or multiple teams.

**Database: single RDS instance, schema-per-service**
- Trade-off accepted over the platform's current fully-shared-schema reality: better blast-radius isolation and enforced domain ownership at the data layer, for a small amount of setup complexity (per-service roles/grants, per-service secrets); not fully-split instances, which would add Multi-AZ costs and operational overhead unjustified by ~3GB/year of growth.
- Trade-off accepted over fully-split instances: much lower cost and operational overhead, at the cost of shared blast radius on the underlying instance itself (a failover or maintenance event affects all services at once, even though schemas are isolated logically).

**Redis: single shared cluster across three roles**
- Kept matching the platform's current behavior (one ElastiCache replication group for auth sessions, transfer queue, and notification queue) rather than three separate clusters. Trade-off: less workload isolation, but proportionate to current queue volumes (~5,000 notifications/day is trivial load). If transfer or notification queue volume grows much faster than auth traffic, splitting Redis by role is the natural next step.

**Reconciliation stays pull-based**
- operations-service polling transfers-service/notifications-service for stale-state checks matches the platform's actual code today (`STALE_TRANSFER_MINUTES`, `STALE_NOTIFICATION_MINUTES`). An event-driven design (EventBridge/SNS emitting state-change events, operations-service consuming them) would reduce staleness windows and cross-service polling load, but is a forward-looking improvement, not what exists; flagged here rather than silently designed around.

**Single NAT Gateway, not one per AZ**
- Accepted cost/complexity trade-off: a single NAT Gateway is a single point of egress failure for outbound calls to external providers (KYC, FX, transfer processor). A stricter HA design would place one NAT Gateway per AZ. Given egress is only used for optional third-party integrations (not the critical money-movement path, which is entirely internal), this is an acceptable trade-off at this stage but worth revisiting if provider integrations become business-critical.

**Single AWS region, no multi-region DR**
- Acceptable for an early-stage platform where cost discipline matters more than surviving a full regional outage. Flagged as a scaling concern for later, not solved here.
