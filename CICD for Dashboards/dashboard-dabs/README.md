# Dashboard Asset Bundle

This bundle manages two Databricks AI/BI Dashboards across three environments (dev, qa, prod).

## Dashboards

**Sales & Operations Performance** — Uses `dataset_catalog` to set the catalog context per environment. All dataset queries use unqualified table names.

**Executive Cross-Catalog Dashboard** — Uses `IDENTIFIER()` with dashboard parameters to reference tables across multiple catalogs. Catalog names are swapped by the CI/CD pipeline at deploy time.

## Local Development

```bash
# Authenticate to Dev workspace
databricks auth login --host https://<your-dev-workspace>.cloud.databricks.com

# Validate the bundle
databricks bundle validate -t dev

# Deploy to Dev
databricks bundle deploy -t dev --force

# Pull dashboard changes from the UI
databricks bundle generate dashboard --resource <dashboard_name> --force --watch
```
