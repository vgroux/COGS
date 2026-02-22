# COGS Methodology for Azure-Hosted SaaS

## 1. What is COGS?

**Cost of Goods Sold (COGS)** represents the direct costs required to deliver our SaaS product to customers. For a cloud-hosted SaaS, this primarily means the Azure infrastructure costs that directly support the production environment.

COGS excludes:
- Research & development (R&D)
- Sales & marketing
- General & administrative (G&A)
- Development and testing environments

## 2. Why COGS Matters

| Metric | Formula | What It Tells You |
|---|---|---|
| **Gross Margin** | (Revenue − COGS) / Revenue | How efficiently we deliver the product |
| **COGS per User** | COGS / Daily Active Users | Unit economics — cost to serve one user |
| **COGS % of Revenue** | COGS / Revenue × 100 | Benchmark against SaaS industry (typically 15–30%) |

Healthy SaaS companies target **70–85% gross margins**. Tracking COGS per user over time shows whether the business achieves economies of scale.

## 3. Cost Classification Rules

Every Azure billing line item is classified into one of three categories:

### 3.1 Fixed Costs
Costs that remain constant regardless of user count within a given infrastructure tier.

**Examples:**
- AKS cluster management fee
- Key Vault operations
- Base monitoring infrastructure

**Scaling behavior:** Flat until a major architectural change.

### 3.2 Variable Costs
Costs that scale linearly (or near-linearly) with user count and activity.

**Examples:**
- Blob storage (grows with user data)
- Network egress / bandwidth (grows with API traffic)
- Storage operations (read/write counts)

**Scaling behavior:** If users double, these costs roughly double.

### 3.3 Step-Function Costs
Costs that remain flat within a capacity tier, then jump when a threshold is crossed (e.g., adding AKS nodes, upgrading a database tier).

**Examples:**
- AKS node pool compute (add nodes at capacity limits)
- Managed PostgreSQL (tier upgrades for more vCores/storage)

**Scaling behavior:** Flat → jump → flat → jump. The most important category for capacity planning.

## 4. Allocation Methodology

### 4.1 From Azure Billing to COGS

```
Azure Billing CSV
    │
    ├── Filter: production resource groups only
    │
    ├── Map: MeterCategory → Service (via cogs_config.yaml)
    │
    ├── Classify: fixed / variable / step
    │
    ├── Aggregate: monthly total per service
    │
    └── Output: COGS breakdown
```

### 4.2 Per-User COGS

```
COGS per User = Total Monthly COGS / (Average DAU × 30)
```

This gives the cost to serve one user for one month. As the platform scales:
- **Fixed costs** are spread across more users → COGS/user decreases
- **Variable costs** stay proportional → no change per user
- **Step costs** decrease per user within a tier, then jump

The net effect is that **COGS per user decreases as you scale** — this is the economies-of-scale story.

## 5. Projection Model

The notebook supports two projection modes that work together:

### 5.1 Theoretical Model (always available)

1. **Read baseline costs** from the Azure billing CSV
2. **Read service definitions** from `config/cogs_config.yaml`
3. **For each growth multiplier** (e.g., 2x, 5x, 10x users):
   - **Fixed costs**: unchanged
   - **Variable costs**: multiply by the growth factor
   - **Step costs**: look up the cost multiplier from the step threshold table
4. **Output**: projected total COGS, COGS per user, and breakdown by service

#### Step Threshold Example

For AKS compute with a baseline cost of €2,400/month at 400 DAU:

| DAU Range | Cost Multiplier | Projected Monthly Cost | Rationale |
|---|---|---|---|
| 0 – 500 | 1.0× | €2,400 | Current 3-node cluster |
| 501 – 1,500 | 1.5× | €3,600 | Add 1–2 nodes |
| 1,501 – 5,000 | 3.0× | €7,200 | Double the cluster |
| 5,001 – 15,000 | 6.0× | €14,400 | Full scale-out |

These thresholds are configurable in `cogs_config.yaml`.

### 5.2 Empirical Model (when daily DAU data is available)

When a daily DAU CSV is provided (exported from ELK), the notebook adds an empirical layer:

1. **Join daily costs with daily DAU** on the date column
2. **Run linear regression per service**: `daily_cost = slope × DAU + intercept`
3. **Measure R²** (coefficient of determination) to quantify how much of the cost variation is explained by DAU
4. **Classify observed behavior**:
   - R² < 0.15 → **fixed** (cost does not respond to DAU changes)
   - R² ≥ 0.5 → **variable** (cost clearly tracks DAU)
   - 0.15 ≤ R² < 0.5 → **weak-variable** (some sensitivity)
5. **Compare observed vs. configured** behavior to flag mismatches
6. **Project using empirical coefficients**, respecting the structural model:
   - **Fixed services**: stay fixed regardless of regression results
   - **Variable services**: use the empirical slope instead of assuming 1:1 scaling
   - **Step services**: use theoretical step thresholds for tier jumps, blend with empirical slope for within-tier sensitivity

#### Why both models?

| Aspect | Theoretical | Empirical |
|---|---|---|
| **Data needed** | Billing CSV only | Billing CSV + daily DAU from ELK |
| **Strength** | Works immediately, handles future scale points | Grounded in real observed data |
| **Weakness** | Assumes scaling shapes, guesses coefficients | Limited to observed DAU range |
| **Best for** | Long-range projections beyond current scale | Near-term accuracy and validation |

The empirical model is most valuable for:
- Confirming that services you marked as "fixed" are truly fixed
- Discovering the actual cost-per-DAU slope for variable services (e.g., storage may grow at 0.8x DAU, not 1x)
- Providing management with data-backed projections ("based on 30 days of data, R²=0.87")

### 5.3 Weekday/Weekend Analysis

When DAU data is available, the notebook also analyzes weekday vs. weekend patterns:
- DAU typically drops on weekends
- Variable costs should drop proportionally
- Fixed costs should remain unchanged
- This provides a natural experiment to validate cost classifications

## 6. Key Assumptions

1. **Linear variable scaling** — the theoretical model assumes variable costs scale proportionally with DAU. The empirical model measures the actual slope, which may be sub-linear (caching, CDN) or super-linear (complex queries at scale).
2. **Step thresholds are estimates** — actual capacity limits depend on workload characteristics, not just user count. The empirical model can help validate these.
3. **No reserved instance pricing** — projections use pay-as-you-go rates. Reserved instances or savings plans would reduce costs by 30–60%.
4. **Single region** — costs assume West Europe deployment. Multi-region would add replication costs.
5. **Billing period consistency** — the model assumes the billing CSV covers a representative month.
6. **DAU as primary driver** — the empirical model uses DAU as the sole independent variable. In practice, costs may also depend on data volume, API call patterns, or feature usage.

## 7. Updating the Model

| What Changed | What to Update |
|---|---|
| New Azure service added | Add entry in `config/cogs_config.yaml` |
| User count changed | Update `baseline_dau` in config |
| Pricing changed | Re-export Azure billing CSV |
| Architecture changed | Update step thresholds in config |
| New projection scenarios needed | Update `growth_multipliers` in config |
| New month of data available | Re-export billing CSV + DAU CSV from ELK |
| Empirical model shows mismatch | Review and adjust `cost_behavior` in config |

## 8. Glossary

| Term | Definition |
|---|---|
| **COGS** | Cost of Goods Sold — direct costs to deliver the service |
| **DAU** | Daily Active Users — unique users per day |
| **Gross Margin** | Revenue minus COGS, as a percentage of revenue |
| **MeterCategory** | Azure billing classification for a type of service |
| **Step-function cost** | A cost that stays flat then jumps at capacity thresholds |
| **Variable cost** | A cost that scales proportionally with usage |
| **Fixed cost** | A cost that doesn't change with user count |
| **R² (R-squared)** | Coefficient of determination — how much of the cost variation is explained by DAU (0 = none, 1 = perfect) |
| **Slope** | In the empirical model, the EUR increase in daily cost per additional DAU |
| **Theoretical model** | Projection based on configured cost behaviors and step thresholds |
| **Empirical model** | Projection based on observed DAU-cost correlation from real data |
