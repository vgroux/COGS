# SaaS COGS Projection Model

A configuration-driven tool that reads your Azure billing CSV export and projects how infrastructure costs (COGS) evolve as your user base grows. Optionally correlates daily costs with daily active users (DAU) from ELK to empirically validate cost behaviors and improve projections. Designed to produce management-ready outputs.

## Quick Start

```bash
# 1. Install dependencies
pip install -r requirements.txt

# 2. Edit the configuration (services, DAU, growth scenarios)
#    Open config/cogs_config.yaml in any text editor

# 3. Run the notebook
cd notebook
jupyter notebook cogs_projection.ipynb
```

## Project Structure

```
├── README.md                  ← You are here
├── requirements.txt           ← Python dependencies
├── config/
│   └── cogs_config.yaml       ← ⭐ EDIT THIS — services, DAU, growth scenarios
├── data/
│   ├── sample_azure_billing.csv  ← Sample billing data (swap with your real export)
│   └── daily_dau.csv             ← Sample DAU data (swap with your ELK export)
├── docs/
│   └── COGS_Methodology.md   ← Methodology documentation
├── notebook/
│   └── cogs_projection.ipynb  ← Main notebook — run this
└── output/                    ← Generated charts and Excel exports
```

## How to Customize

### Change the list of Azure services

Edit `config/cogs_config.yaml`. Each service has:

```yaml
- name: "Friendly Display Name"
  description: >
    Plain-language explanation of what this service does,
    written for non-technical stakeholders.
  meter_category: "Must match MeterCategory in Azure CSV"
  cost_behavior: step    # fixed | variable | step
  is_cogs: true          # false to exclude from COGS
  step_thresholds:       # only for "step" behavior
    - { max_dau: 500,  cost_multiplier: 1.0 }
    - { max_dau: 1500, cost_multiplier: 1.5 }
```

To add a service: copy an existing block and adjust the fields.
To remove a service: delete or comment out the block.

### Change the baseline DAU

```yaml
baseline_dau: 400    # ← change this number
```

### Change growth scenarios

```yaml
growth_multipliers: [1, 2, 5, 10, 25]    # ← adjust as needed
```

### Use your real Azure billing data

1. Export from Azure Portal → Cost Management → Cost analysis → Download → **Usage details (actual)** → CSV
2. Place the CSV in the `data/` folder
3. Update the path in `config/cogs_config.yaml`:

```yaml
billing_csv: "data/your_real_export.csv"
```

### Add daily DAU data from ELK (optional but recommended)

Exporting daily DAU from your ELK stack enables the empirical correlation analysis, which validates your configured cost behaviors and improves projection accuracy.

1. Run the Elasticsearch query below (or use Kibana) to get daily unique users
2. Export to a CSV with columns `Date,DAU`
3. Place it in `data/` and update the config:

```yaml
dau_csv: "data/daily_dau.csv"
```

**Elasticsearch query — average DAU over last 30 days:**

```json
GET /your-access-log-index-*/_search
{
  "size": 0,
  "query": {
    "range": {
      "@timestamp": { "gte": "now-30d/d", "lt": "now/d" }
    }
  },
  "aggs": {
    "daily": {
      "date_histogram": {
        "field": "@timestamp",
        "calendar_interval": "day"
      },
      "aggs": {
        "unique_users": {
          "cardinality": {
            "field": "user_id.keyword",
            "precision_threshold": 10000
          }
        }
      }
    }
  }
}
```

Replace `user_id.keyword` with your actual user identifier field. Set `precision_threshold` to at least 2x your expected DAU.

To skip the empirical analysis, set `dau_csv: ""` or remove the line from the config.

### Filter by resource group

If prod and dev share a subscription, list production resource groups:

```yaml
resource_group_filter:
  - "rg-prod"
  - "rg-platform"
```

Leave empty `[]` to include everything.

## Outputs

The notebook produces:

| Output | Description |
|---|---|
| **Management Summary Table** | Service names, descriptions, costs at each growth scenario |
| **COGS Distribution Chart** | Pie + bar chart of current cost breakdown |
| **Total COGS vs DAU Chart** | Shows how total cost grows with users (theoretical + empirical) |
| **COGS/User vs DAU Chart** | Shows economies of scale |
| **Stacked Breakdown Chart** | Cost by service at each scale point |
| **DAU-Cost Correlation** | Scatter plots per service with R² (when DAU data available) |
| **Weekday/Weekend Analysis** | DAU and cost patterns by day of week (when DAU data available) |
| **Theoretical vs Empirical** | Side-by-side comparison of both projection models |
| **Excel Export** | `output/cogs_projection.xlsx` with up to 6 sheets |
| **Key Takeaways** | Auto-generated insights on scaling efficiency |

### Projection Modes

| Mode | When used | How it works |
|---|---|---|
| **Theoretical** | Always (fallback) | Uses configured `cost_behavior` and `step_thresholds` |
| **Empirical** | When `dau_csv` is provided | Correlates actual daily costs with actual DAU via linear regression, respecting the configured `cost_behavior` as the structural model |

## Azure Export Guide

Use **"Cost and usage details (actual)"** in CSV format:

1. Azure Portal → **Cost Management + Billing** → **Cost analysis**
2. Set scope to your **production subscription**
3. Set date range to **last full month**
4. Click **Download** → **Usage details (actual)** → CSV

See `docs/COGS_Methodology.md` for full methodology documentation.

## Cost Behavior Types

| Type | Description | Example |
|---|---|---|
| **fixed** | Doesn't change with user count | AKS management fee, Key Vault |
| **variable** | Scales linearly with users | Blob storage, network egress |
| **step** | Flat then jumps at capacity thresholds | AKS nodes, database tier upgrades |
