# COGS Cost Variables Inventory

This document catalogues every known variable that impacts the precision of our COGS projection model. It is intended as a living reference for engineering and finance to understand what drives costs, what we model today, and where the blind spots are.

---

## 1. Growth Drivers

The choice of growth metric fundamentally shapes every projection. No single metric captures the full picture.

| Variable | Description | Currently Modeled? | Data Source | Impact |
|---|---|---|---|---|
| **Daily Active Users (DAU)** | Unique users who log in per day. Our current primary driver. | **Yes** — baseline + growth multipliers | ELK (`mdc.NAIS_SUBJECT_ID`) | High |
| **Paying Customers (Tenants)** | Number of organisations with an active subscription. One customer can have 1–N users. | **No** | CRM / billing system | High |
| **Users per Customer** | Average (and distribution) of users per tenant. Our ELK data shows ~1.11 DAU per active clinic — currently close to 1:1. This ratio will change as clinics onboard more practitioners. | **Partially** — derived from ELK (DAU ÷ ActiveTenants) | ELK / CRM / IAM | Medium |
| **Concurrent Sessions** | Peak simultaneous active sessions. More directly correlated with compute/memory pressure than DAU. | **No** | ELK / APM | High |
| **Monthly Active Users (MAU)** | Broader than DAU; relevant for storage and data accumulation. | **No** | ELK | Medium |
| **API Calls / Requests per Day** | Total HTTP requests. A power user making 500 API calls costs more than a casual user making 20. | **No** | ELK / NGINX logs | High |
| **Feature Usage Mix** | Which features are used (e.g., document generation, clinical records, invoicing). Different features hit different services. | **No** | ELK / application telemetry | Medium |

### Why DAU alone is insufficient

- **Tenant isolation overhead**: Each new customer may require dedicated resources (connection pools, storage partitions, background jobs) regardless of how many users they have.
- **Data accumulation**: Customer data is stored in two places — **DB** (consultations, appointments, admin records) and **blob storage** (attachments, images, PDFs). Both grow with tenant count × data per tenant × time, not with daily logins.
- **Connection pooling**: DB connections scale with pod count, which scales with total load. Currently with ~1 user per clinic, each tenant generates similar load. As clinics grow to multiple practitioners, larger clinics will generate disproportionate connection and query pressure.
- **Weekend effect**: Our data shows a 63% DAU drop on weekends but only a 9% cost drop — proving that most costs are not DAU-sensitive at the daily level. This is expected at our early stage: the infrastructure floor (20-node cluster, E32s database, firewall, bastion, VPN) must exist regardless of whether 80 or 400 users are active on a given day. The fixed cost floor dominates, and variable costs are a small fraction of the total. As the platform scales and variable/step costs grow relative to the floor, DAU sensitivity will increase.

---

## 2. Compute Variables (AKS / Virtual Machines)

| Variable | Description | Currently Modeled? | Data Source | Impact |
|---|---|---|---|---|
| **Node count** | Number of AKS worker nodes. | **Yes** — `infrastructure_profile.node_count` | `kubectl get nodes` | High |
| **Node SKU** | VM size (CPU, RAM). Currently Standard_E4as_v5. | **Yes** — `infrastructure_profile.node_sku` | Azure Portal | High |
| **Pod memory requests** | Memory reserved per pod per microservice. | **Yes** — per-microservice in config | `kubectl get pods` | High |
| **HPA min/max replicas** | Horizontal Pod Autoscaler bounds. | **Yes** — per-microservice in config | `kubectl get hpa` | Medium |
| **Actual pod count** | Current running replicas (may differ from HPA target). | **Partially** — we use `replicas` from config, not live count | `kubectl get pods` | Medium |
| **CPU utilisation** | Current average CPU %. Currently 6% — not the bottleneck. | **Partially** — noted but not used in projection | `kubectl top nodes` | Low (today) |
| **Memory utilisation** | Current average memory %. Currently 50%. | **Yes** — drives scaling trigger | `kubectl top nodes` | High |
| **JVM heap sizing** | Quarkus/JVM memory behaviour. Heap may not release memory even when idle. | **No** — we assume memory scales linearly with DAU | JVM metrics / Prometheus | Medium |
| **Data tier memory** | MongoDB, Elasticsearch, Redis, RabbitMQ — always-on, not HPA-scaled. | **Yes** — `data_tier_reserved_mi` | `kubectl top pods` | Medium |
| **System overhead** | kube-system, monitoring, ingress controllers. | **Yes** — `system_reserved_mi` | `kubectl top pods` | Low |
| **Node scale trigger** | Memory % threshold that triggers adding nodes. | **Yes** — `node_scale_trigger_memory_pct` (75%) | Cluster autoscaler config | High |
| **Node step size** | Nodes added per scaling event. | **Yes** — `node_step_size` (2) | Cluster autoscaler config | Medium |
| **Spot / low-priority nodes** | Could reduce compute cost by 60–80% for fault-tolerant workloads. | **No** | Azure pricing | High (potential) |
| **Reserved Instances** | 1-year or 3-year commitments reduce VM cost by 30–60%. | **No** | Azure EA / reservations | High (potential) |

### Precision limiters — Compute

- JVM memory is not elastic: a pod at 10 DAU may use nearly as much memory as at 100 DAU due to heap pre-allocation.
- The cluster autoscaler has hysteresis (scale-down delay), so costs don't drop immediately when load decreases.
- We model memory as the sole bottleneck, but CPU or network could become the constraint at higher scale.

---

## 3. Database Variables (PostgreSQL Flexible Server)

| Variable | Description | Currently Modeled? | Data Source | Impact |
|---|---|---|---|---|
| **SKU tier** | Current: Standard_E32s_v3 (32 vCores, 256 GiB). | **Yes** — `database_profile.sku` | Azure Portal | High |
| **Zone-redundant HA** | Primary + standby in different zones. Doubles compute cost. | **Yes** — `database_profile.ha_mode` | Azure Portal | High |
| **Available upgrade tiers** | E32s → E48s → E64s with real pricing. | **Yes** — `database_profile.available_tiers` | Azure pricing calculator | High |
| **Connection count** | Current: ~630 (43 pods × 15 conn/pod). Max: 5000. | **Yes** — drives tier upgrade logic | `pg_stat_activity` / config | High |
| **Connection headroom %** | Upgrade trigger at 70% of max connections. | **Yes** — `connection_headroom_pct` | Config (estimate) | Medium |
| **Provisioned storage** | Currently 2 TiB. Billed per GiB/month. | **Yes** — as a separate service | Azure Portal | Medium |
| **IOPS** | Max 32,000 on current tier. Could become bottleneck before connections do. | **Partially** — noted but not used as trigger | Azure Portal / metrics | Medium |
| **Query complexity** | Complex joins, full-text search, reporting queries consume disproportionate resources. | **No** | `pg_stat_statements` | High |
| **Data volume growth rate** | How fast the database grows per tenant per month. | **No** | DB size over time | Medium |
| **Index bloat** | Over time, indexes grow and degrade performance, requiring more compute. | **No** | `pg_stat_user_indexes` | Low |
| **Read replicas** | Currently small burstable instances (B1MS, B2S). Could offload read traffic. | **Partially** — tracked as fixed cost | Azure Portal | Medium |
| **Backup retention** | 7 days, LRS. Longer retention or GRS would increase cost. | **Yes** — as a separate service | Azure Portal | Low |
| **Connection pooling (PgBouncer)** | Could dramatically reduce connection count, delaying tier upgrades. | **No** — not currently deployed | Architecture decision | High (potential) |

### Precision limiters — Database

- Connection count is a proxy for load, but a single complex query can saturate a tier while using only one connection.
- HA doubles compute cost but is non-negotiable for production — it's a binary cost, not a scaling variable.
- Storage cost grows with data age (historical records), not just with active users.
- The jump from E32s to E48s (+50% cost) is a large discrete step; there's no way to scale by 10%.

---

## 4. Storage & Data Variables

| Variable | Description | Currently Modeled? | Data Source | Impact |
|---|---|---|---|---|
| **Blob storage volume** | Customer attachments, images, and PDFs uploaded through the application. Grows with tenant count and usage patterns (country-dependent). | **Yes** — as "Disk & Blob Storage" (variable) | Azure billing | Medium |
| **Managed disk count** | Persistent volumes for AKS nodes and stateful workloads. | **Yes** — included in Storage meter | Azure billing | Low |
| **Storage tier** | Hot vs. Cool vs. Archive. Currently all Hot. | **No** — tiering could reduce cost | Azure Portal | Medium (potential) |
| **Data per tenant** | Average GiB stored per paying customer, split across DB (consultations, appointments, admin) and blob (attachments, images, PDFs). Drives both DB storage and blob storage growth. | **No** | Application metrics / DB size queries | High |
| **Retention policy** | How long data is kept. Regulatory requirements may force long retention. | **No** | Business rules | Medium |
| **Redundancy level** | LRS vs. ZRS vs. GRS. Higher redundancy = higher cost. | **No** — assumed LRS | Azure Portal | Low |
| **Storage transactions** | Read/write/list operations. Can be significant at high throughput. | **No** — bundled into Storage meter | Azure billing (detailed) | Low |

### Precision limiters — Storage

- Storage is a "ratchet" — it only goes up. Even if users leave, their data may need to be retained.
- Customer data lives in two cost buckets: **DB storage** (consultations, appointments, admin records in PostgreSQL) and **blob storage** (attachments, images, PDFs). Both grow with tenant count and time, not with DAU.
- Blob usage varies significantly by country workflow — document-heavy countries generate far more blob data per user.
- The billing CSV aggregates all storage meters; splitting managed disks from blob requires MeterSubCategory filtering.

---

## 5. Network Variables

| Variable | Description | Currently Modeled? | Data Source | Impact |
|---|---|---|---|---|
| **Bandwidth (egress)** | Data leaving Azure to users' browsers/apps. | **Yes** — "Bandwidth & Data Transfer" (variable) | Azure billing | Medium |
| **Firewall data processing** | GB processed through Azure Firewall. | **Yes** — "Azure Firewall" (step) | Azure billing | Medium |
| **Inter-zone traffic** | Traffic between availability zones (e.g., app ↔ DB in different zones). | **No** — bundled in Virtual Network | Azure billing | Low |
| **Private endpoint traffic** | Traffic through private endpoints to PaaS services. | **No** — bundled | Azure billing | Low |
| **CDN offload** | Not currently used. Could reduce egress costs for static assets. | **No** | Architecture decision | Medium (potential) |
| **Egress pricing tiers** | Azure charges different rates per TB bracket (first 5 TB free, then tiered). | **No** — modeled as linear | Azure pricing | Low (at current scale) |
| **API payload size** | Average response size per API call. Larger payloads = more bandwidth. | **No** | APM / NGINX logs | Low |

### Precision limiters — Network

- Firewall has a fixed deployment cost (~€800/mo) plus variable data processing — our model treats it as step, but the variable component is small at current scale.
- Egress pricing is tiered, not linear, but this only matters at >5 TB/month.

---

## 6. Operational / Observability Variables

| Variable | Description | Currently Modeled? | Data Source | Impact |
|---|---|---|---|---|
| **Log volume** | GB ingested into Log Analytics per day. | **Yes** — "Log Analytics" (variable) | Azure billing | Low |
| **Log verbosity** | Debug vs. Info vs. Warn. A config change can 10× log volume overnight. | **No** | Application config | Medium |
| **Monitoring granularity** | Metric collection frequency (1min vs. 5min). | **No** | Azure Monitor config | Low |
| **Alert rules** | Number of metric alert rules. | **Yes** — "Azure Monitor" (fixed) | Azure billing | Low |
| **Defender for Cloud** | Per-node security scanning. | **Yes** — (step, not COGS) | Azure billing | Low |
| **Diagnostic settings** | Which resources export logs/metrics. More resources = more ingestion. | **No** | Azure Portal | Low |

### Precision limiters — Observability

- Log Analytics cost can spike unpredictably if a service starts logging errors in a loop.
- Our empirical model shows Log Analytics as "fixed" (R²=0.025), meaning it doesn't track DAU — it tracks code behaviour.

---

## 7. Business Model Variables

These are the hardest to model because they depend on commercial decisions, not infrastructure.

| Variable | Description | Currently Modeled? | Data Source | Impact |
|---|---|---|---|---|
| **Tenant count** | Number of paying customers. Each tenant has overhead regardless of user count. | **No** | CRM / billing system | High |
| **Tenant size distribution** | Mix of small (5 users) vs. large (200+ users) tenants. | **No** | CRM | High |
| **Data isolation model** | Shared DB vs. schema-per-tenant vs. DB-per-tenant. Affects DB cost scaling. | **No** — assumed shared DB | Architecture | High |
| **SLA tier** | Different SLA levels may require different infrastructure (e.g., dedicated nodes). | **No** | Commercial agreements | Medium |
| **Feature gating** | Some features (e.g., document generation, reporting) may be add-ons with different cost profiles. | **No** | Product config | Medium |
| **Onboarding data migration** | New large tenants may require bulk data import, spiking storage and compute temporarily. | **No** | Project management | Low |
| **Churn** | Lost customers don't immediately reduce costs (data retention, reserved capacity). | **No** | CRM | Medium |
| **Geographic distribution** | Users in different regions may require multi-region deployment. | **No** | User analytics | High (future) |
| **Country-specific workflows** | Different countries have different clinical/business workflows, causing varying resource consumption per user. A user in country A may use fewer Azure resources but delegate part of the workflow to a paid 3rd-party service. A user in country B may use blob storage extensively for document-heavy workflows. | **No** | Product analytics / ELK | High |
| **3rd-party service costs** | In some countries, parts of the workflow are outsourced to external providers (e.g., lab processing, e-prescriptions, document routing). These are real COGS but don't appear in Azure billing. | **No** | Vendor invoices / finance | High |
| **Per-country user cost profile** | Average cost-to-serve varies by country due to workflow differences, regulatory requirements, and 3rd-party dependencies. A "DAU" in country A ≠ a "DAU" in country B in terms of infrastructure cost. | **No** | Composite (ELK + billing + vendor costs) | High |

### 7.1 Multi-Country Workflow Impact

> **Current architecture**: All countries share a single infrastructure — same AKS cluster, same PostgreSQL database (multi-tenant), same blob storage accounts. Country-specific logic is handled at runtime (application layer). There is no per-country resource isolation.

> **Why this is the right model at this stage**: The shared infrastructure is a deliberate strategy. At early-stage scale (~300 DAU, ~15 tenants), the base infrastructure cost to run the platform is largely fixed regardless of how many countries or tenants are served. By pooling all countries onto a single cluster and database, we **amortise the fixed cost floor across all customers** — each new country or tenant added to the shared infrastructure increases revenue without proportionally increasing COGS. This is a key economies-of-scale lever: the same 20-node cluster and E32s PostgreSQL instance that costs ~€11k/month can serve 1 country or 5 countries with minimal marginal cost. Splitting into per-country infrastructure at this stage would multiply the fixed cost floor (separate DB instances, separate clusters) without any scaling benefit.
>
> The trade-off is reduced cost visibility per country and noisy-neighbor risk. This trade-off becomes worth revisiting when: (a) a single country's load approaches infrastructure capacity limits, (b) regulatory requirements mandate data residency isolation, or (c) per-country cost attribution becomes critical for pricing decisions.

This means **all country workloads are blended into a single Azure bill**, making per-country cost attribution impossible from billing data alone. The platform serves multiple countries, each with distinct workflows that create **different cost profiles per user**:

| Country Pattern | Azure Impact | 3rd-Party Impact | Net Effect |
|---|---|---|---|
| **Document-heavy workflow** (e.g., country B) | High blob storage, high bandwidth, more document-generation pods | Low | Higher Azure COGS per user |
| **3rd-party delegation** (e.g., country A) | Lower Azure compute/storage (part of workflow offloaded) | External service fees (not in Azure billing) | Lower Azure COGS but higher total COGS when vendor costs are included |
| **Regulation-heavy workflow** | More audit logging, longer data retention, stricter backup requirements | Compliance service fees | Higher storage + operational costs |

This means:
- **COGS per user is not uniform** — it depends on which country the user operates in.
- **Scaling projections should ideally be weighted** by the expected country mix at each growth scenario.
- **3rd-party costs are invisible** in Azure billing but are real COGS that must be added manually.
- A growth scenario of "10× DAU" has very different cost implications if the new users are mostly in country B (storage-heavy) vs. country A (3rd-party-heavy).

Because the infrastructure is shared and country logic is runtime-only:
- **Azure billing cannot distinguish** cost generated by country A users vs. country B users.
- **Per-country cost attribution requires application-level instrumentation**: tagging ELK logs, blob storage paths, and DB queries with a country identifier, then correlating with billing data.
- **DB connection pooling is shared** — a surge in one country's users competes for the same connection pool as all other countries.
- **As clinics grow beyond 1 user**, a single large clinic in one country could disproportionately impact shared resources (DB CPU, storage I/O) for all countries. Currently this is not an issue (~1.11 users per clinic).

### Precision limiters — Business model

- The biggest gap: **we project costs based on DAU, but price based on customers**. Currently DAU ≈ ActiveTenants (~1.11:1 ratio), so the two metrics are nearly interchangeable. But as clinics onboard more practitioners (e.g., 3–5 users per clinic), a clinic paying €500/month with 5 active users will have a very different cost profile than 5 single-practitioner clinics paying €100/month each.
- **Multi-country workflow variance**: a DAU in country A costs differently than a DAU in country B. Without per-country tagging in ELK/billing, we cannot disaggregate this.
- **3rd-party costs are off-book**: vendor fees for delegated workflow steps (lab integrations, e-prescriptions, document routing) are real COGS but don't appear in Azure billing. These must be tracked separately and added to the model.
- Tenant-level cost attribution requires application-level instrumentation (tagging requests/storage by tenant ID and country), which we don't have today.
- The relationship between "paying customers" and "infrastructure load" is non-linear and depends heavily on the tenant size distribution and country mix.

---

## 8. Pricing & Contractual Variables

| Variable | Description | Currently Modeled? | Data Source | Impact |
|---|---|---|---|---|
| **Pay-as-you-go pricing** | Current model. No commitments. | **Yes** — billing CSV reflects actual rates | Azure billing | Baseline |
| **Reserved Instances (1yr/3yr)** | 30–60% discount on VMs and DB compute. | **No** | Azure reservations | High |
| **Savings Plans** | Flexible commitment across VM families. | **No** | Azure cost management | High |
| **Enterprise Agreement (EA)** | Negotiated rates, may differ from public pricing. | **No** — billing CSV reflects actual EA rates if applicable | Azure EA portal | Medium |
| **Currency fluctuations** | Billing in EUR, but Azure base prices are in USD. | **No** | FX rates | Low–Medium |
| **Azure Hybrid Benefit** | Reuse on-prem Windows/SQL licenses. Not applicable (Linux + PostgreSQL). | N/A | — | None |
| **Dev/Test pricing** | Lower rates for non-production. Already excluded via RG filter. | **Yes** — excluded | Azure billing | Low |

### Precision limiters — Pricing

- Reserved Instances could reduce our largest cost items (VMs + DB compute) by 30–60%, but require commitment and accurate capacity forecasting.
- Currency risk: a 5% EUR/USD swing changes our costs by ~€500/month at current scale.

---

## 9. Temporal Variables

| Variable | Description | Currently Modeled? | Data Source | Impact |
|---|---|---|---|---|
| **Weekday/weekend pattern** | DAU drops 63% on weekends, costs drop only 9%. | **Yes** — weekday/weekend analysis in notebook | ELK + billing | Medium |
| **Seasonality** | Monthly/quarterly patterns (e.g., end-of-month invoicing spikes). | **No** — only 1 month of data | Multi-month billing | Medium |
| **Holiday periods** | Vacation periods may reduce DAU significantly. | **No** | Calendar + ELK | Low |
| **Billing period representativeness** | Is January typical? Or is it a low month? | **Unknown** — need more months | Multi-month billing | High |
| **Growth ramp-up lag** | Infrastructure scales up faster than it scales down. Costs lead growth on the way up and lag on the way down. | **No** | Cluster autoscaler behaviour | Medium |
| **Time-of-day patterns** | Peak hours vs. off-hours. Relevant for burst scaling. | **No** | ELK / APM | Low |

### Precision limiters — Temporal

- We have exactly **1 month** of billing data. Any projection is extrapolating from a single sample.
- January may not be representative (New Year, potential low activity period).
- Seasonality in healthcare SaaS (e.g., flu season, end-of-year billing) could cause 20–50% swings.

---

## 10. Summary: What Makes COGS Hard to Predict

| Challenge | Why It's Hard | Mitigation |
|---|---|---|
| **DAU ≠ cost driver** | Most costs are fixed or step-function; only ~15% of cost variance is explained by DAU (R²=0.195) | Add tenant count and concurrent sessions as drivers |
| **Step functions dominate** | DB compute (47% of COGS) and VM compute (22%) are step functions with large discrete jumps | Model real SKU tiers and connection limits (done) |
| **Single month of data** | Cannot detect seasonality or validate long-term trends | Accumulate 6–12 months of billing + DAU data |
| **Tenant vs. user confusion** | We project by DAU but price by customer. Currently ~1:1 (1.11 users/clinic), but this ratio will diverge as clinics grow | Monitor DAU-to-tenant ratio over time; add `baseline_customers` metric |
| **JVM memory inelasticity** | Quarkus pods reserve memory upfront; scaling is not proportional to load | Profile actual memory usage at different load levels |
| **No query-level attribution** | DB compute cost is driven by query complexity, not just connection count | Instrument `pg_stat_statements` for top-N query cost |
| **Reserved pricing not modeled** | Projections use PAYG rates; actual future costs depend on commitment decisions | Add RI/savings plan scenarios to projection |
| **Data accumulation** | Storage grows monotonically with tenant age, not with DAU | Model storage as `f(tenants × months)` instead of `f(DAU)` |
| **Weekend cost floor** | 63% DAU drop → 9% cost drop proves a large fixed cost floor | Already visible in analysis; helps set expectations |
| **Multi-country workflow variance** | A DAU in country A ≠ a DAU in country B. Document-heavy countries consume more storage/bandwidth; delegation-heavy countries shift cost to 3rd parties. | Tag users by country in ELK; build per-country cost profiles |
| **3rd-party costs invisible** | Vendor fees for delegated workflows (labs, e-prescriptions, document routing) are real COGS but absent from Azure billing | Track vendor invoices separately; add as a manual COGS line item |
| **Country mix shifts projections** | "10× DAU" means very different costs depending on whether growth comes from storage-heavy or delegation-heavy countries | Weight growth scenarios by expected country mix |

---

## Next Steps

1. **Add `baseline_customers`** to config alongside `baseline_dau`, with `avg_users_per_customer` ratio
2. **Allow per-service `cost_driver`** (`dau`, `customers`, or `both`) in service definitions
3. **Collect multi-month data** to detect seasonality and improve empirical model confidence
4. **Instrument tenant-level metrics** to enable per-tenant cost attribution
5. **Model reserved instance scenarios** as an alternative projection layer
6. **Profile JVM memory** at different load levels to improve compute scaling accuracy
7. **Tag ELK data by country** to enable per-country DAU and per-country cost-to-serve analysis
8. **Track 3rd-party vendor costs** (lab integrations, e-prescriptions, document routing) as a separate COGS input alongside Azure billing
9. **Build per-country cost profiles** to weight growth scenarios by expected country mix
