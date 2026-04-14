# Databricks Dashboard CI/CD with DABs and GitHub Actions

Automated cross-environment dashboard promotion using Databricks Asset Bundles, GitHub Actions, and Unity Catalog.

## What This Repo Demonstrates

Two patterns for promoting Databricks AI/BI Dashboards from Dev → QA → Prod without manual catalog editing:

| Dashboard | Pattern | How Catalogs Are Handled |
|-----------|---------|--------------------------|
| Sales & Operations Performance | `dataset_catalog` | DABs sets the catalog context per environment at deploy time |
| Executive Cross-Catalog Dashboard | `IDENTIFIER()` + pipeline transform | GitHub Actions `sed` swaps catalog names in the `.lvdash.json` before deploy |

## Architecture

```
Push to dev ──► GitHub Actions ──► Dev workspace  (sales_dev_catalog)
PR dev→qa   ──► GitHub Actions ──► QA workspace   (sales_qa_catalog)
PR qa→main  ──► GitHub Actions ──► Prod workspace (sales_pd_catalog)
```

## Repository Structure

```
dashboard-dabs/
├── databricks.yml                                        # Bundle config with 3 targets
├── resources/
│   ├── sales_operations_performance.dashboard.yml        # Pattern 1: dataset_catalog
│   └── executive_cross_catalog_dashboard.dashboard.yml   # Pattern 2: IDENTIFIER()
└── src/
    ├── sales_operations_performance.lvdash.json          # Dashboard 1 definition
    └── executive_cross_catalog_dashboard.lvdash.json     # Dashboard 2 definition

.github/workflows/
├── deploy-dashboard.yml    # Deploys on push to dev/qa/main
└── validate-pr.yml         # Validates bundle on pull requests
```

## Prerequisites

- Databricks CLI >= v0.281.0 (for `dataset_catalog` / `dataset_schema` support)
- Three Databricks workspaces (dev, qa, prod) on AWS with Unity Catalog enabled
- A Service Principal per workspace with workspace access and SQL warehouse permissions
- GitHub repo with three branches: `dev`, `qa`, `main`

## Setup

### 1. Configure GitHub Environments

Create three GitHub Environments (`dev`, `qa`, `prod`) with:

**Variables:**
| Variable | Description |
|----------|-------------|
| `DATABRICKS_HOST` | Workspace URL (e.g., `https://dbc-xxxxx.cloud.databricks.com`) |
| `SALES_CATALOG` | Target sales catalog name (QA and Prod only) |
| `OPS_CATALOG` | Target ops catalog name (QA and Prod only) |

**Secrets:**
| Secret | Description |
|--------|-------------|
| `DATABRICKS_CLIENT_ID` | Service Principal OAuth client ID |
| `DATABRICKS_CLIENT_SECRET` | Service Principal OAuth secret |

### 2. Update databricks.yml

Replace all `<your-...>` placeholders with your actual workspace URLs, warehouse IDs, and Service Principal application IDs.

### 3. Deploy

```bash
# Push to dev branch → auto-deploys to Dev workspace
git push origin dev

# Promote to QA → open PR from dev to qa, merge
# Promote to Prod → open PR from qa to main, merge
```

## Related Article

[Beyond dataset_catalog: Automating Cross-Catalog Dashboard Promotion in Databricks](https://medium.com/p/0d397fd8ea81?postPublishedType=initial)

## Key References

- [Databricks Declarative Automation Bundles — Dashboard Resource](https://docs.databricks.com/aws/en/dev-tools/bundles/resources)
- [Databricks CLI — Bundle Commands](https://docs.databricks.com/aws/en/dev-tools/cli/bundle-commands)
- [GitHub Actions for Databricks](https://docs.databricks.com/aws/en/dev-tools/ci-cd/github)
- [GitHub Issue #1915 — Dashboard Variable Substitution](https://github.com/databricks/cli/issues/1915)
