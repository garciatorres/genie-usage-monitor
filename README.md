# Genie & AI Usage Monitor

A Databricks AI/BI (Lakeview) dashboard for monitoring Genie and AI Gateway token consumption per user, tracking costs, and checking whether users stay within the free tier.

## Why This Dashboard?

Starting **July 6, 2026**, Genie products (Genie Spaces + Genie Code) move to **pay-as-you-go pricing**. Every user gets **150 free DBUs/month** (~80–100 Genie questions). Usage above the free tier is billed at the standard DBU rate.

This dashboard helps workspace admins:
- Track daily AI/Genie DBU consumption across the organization
- Identify top users and their monthly costs
- Monitor token-level usage by model (Claude, GPT, Llama, etc.)
- Audit Genie Spaces and Genie Code interactions
- Check which users exceed the 150 DBU free tier

## Dashboard Pages

### 1. AI Usage Overview
Daily DBU consumption trends, unique user count, and cost estimates over the last 90 days.

![AI Usage Overview](screenshots/01-overview.png)

### 2. Per-User Consumption
Top users ranked by DBU consumption with monthly cost breakdown at $0.07/DBU.

![Per-User Consumption](screenshots/02-per-user.png)

### 3. Token-Level Analytics
Per-request token data from `system.ai_gateway.usage` — broken down by model and user. Requires account admin access.

![Token-Level Analytics](screenshots/03-tokens.png)

### 4. Genie Activity
Genie Spaces and Chat interactions from audit logs — works immediately, even before July 6 billing starts.

![Genie Activity](screenshots/04-genie-activity.png)

### 5. Budget Tracking
Free tier (150 DBU) vs paid usage per user per month. Quickly see who's within the free tier and who exceeds it.

![Budget Tracking](screenshots/05-budget-tracking.png)

## Data Sources

| Page | System Table | Access Required |
|------|-------------|-----------------|
| AI Usage Overview | `system.billing.usage` | Billing admin or SELECT grant |
| Per-User Consumption | `system.billing.usage` | Billing admin or SELECT grant |
| Token-Level Analytics | `system.ai_gateway.usage` | **Account admin only** |
| Genie Activity | `system.access.audit` | Audit log access |
| Budget Tracking | `system.billing.usage` | Billing admin or SELECT grant |

## Deployment

### Option 1: Import via Databricks UI
1. Download `dashboard.json` from this repo
2. In your Databricks workspace, go to **Dashboards** → **Import from file**
3. Upload the JSON file
4. Assign a SQL warehouse and publish

### Option 2: Deploy via Databricks SDK
```python
from databricks.sdk import WorkspaceClient
from databricks.sdk.service.dashboards import Dashboard
import json

w = WorkspaceClient()

with open("dashboard.json") as f:
    dashboard_json = json.load(f)

result = w.lakeview.create(Dashboard(
    display_name="Genie & AI Usage Monitor",
    parent_path="/Workspace/Users/your.email@company.com",
    serialized_dashboard=json.dumps(dashboard_json),
    warehouse_id="<your-warehouse-id>"
))

w.lakeview.publish(result.dashboard_id, warehouse_id="<your-warehouse-id>")
print(f"Dashboard URL: {w.config.host}/dashboardsv3/{result.dashboard_id}")
```

### Option 3: Deploy via Databricks CLI
```bash
databricks lakeview create \
  --display-name "Genie & AI Usage Monitor" \
  --parent-path "/Workspace/Users/your.email@company.com" \
  --serialized-dashboard "$(cat dashboard.json)" \
  --warehouse-id "<your-warehouse-id>"
```

## Notes

- **Genie LLM billing** (`billing_origin_product = 'GENIE'`) will appear in `system.billing.usage` only after July 6, 2026. Before that, AI Gateway traffic shows as `MODEL_SERVING`.
- **Free tier usage** (first 150 DBUs/user/month) does NOT appear in billing system tables or cost dashboards. Use the audit log page (Page 4) to track interactions within the free tier.
- The **Token-Level Analytics** page requires account admin access to `system.ai_gateway.usage` (Beta). If you don't have access, this page will show errors — the other 4 pages will still work.
- Cost estimates use **$0.07/DBU** (US East pricing). Adjust for your region.

## Related Resources

- [Manage budgets and cost controls for Genie](https://learn.microsoft.com/en-us/azure/databricks/genie/budgets)
- [Monitor Unity AI Gateway usage](https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/usage-tracking-beta)
- [Monitor Unity AI Gateway cost](https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/cost-observability-beta)
- [Genie Code documentation](https://learn.microsoft.com/en-us/azure/databricks/genie-code/)

## License

MIT
