# InFlow → WebDAV Inventory Sync

This job builds `filteredResponse.json` from inFlow inventory and BigCommerce data, then uploads the same file to the testing and production WebDAV destinations.

## What the export contains

1. Fetches active inFlow products and their inventory summaries for the configured location.
2. Totals BigCommerce order quantities by SKU for status `7` (Awaiting Verification) and status `9` (AggieBuy Approval). These totals are stored separately from inFlow's available quantity.
3. Matches inFlow SKUs to BigCommerce product and variant SKUs to add `BigCommerceCategoryIds`. An individual unmatched SKU gets an empty array. If no SKUs match, the job stops before uploading.
4. Writes the JSON file in the working directory and uploads it to testing and production using HTTP Digest authentication.

| JSON fields | Contents |
| --- | --- |
| `productId`, `sku`, `name`, `Category` | Product identity and inFlow category |
| `BigCommerceCategoryIds` | BigCommerce category IDs for the matching product or variant SKU |
| `Qty`, `quantityOnPurchaseOrder` | Available and on-order inventory at the configured inFlow location |
| `bc_status7`, `bc_status9` | BigCommerce order quantities by status |
| `NormalPrice`, `ABPrice`, `RetailPrice`, `PriceBySchemeId`, `PriceRows` | Mapped prices and underlying inFlow pricing data |
| `Closeout`, `ProductLink`, `Architecture`, `GPUType`, `OverallScore`, `CPUScore`, `GPUScore`, `MemoryScore`, `StorageScore` | inFlow product custom fields |

## Automated and manual runs

The [InFlow → WebDAV Inventory Sync workflow](.github/workflows/inflow_to_webdav.yml) listens for `workflow_dispatch` and runs `inFlowToWebdav.py` once on a GitHub-hosted runner. The job has a 10-minute timeout and uses a concurrency group that lets an active run finish.

The scheduled runs appear to come from the `github-inventory-cron-dispatcher` Cloudflare Worker. The saved Worker code checks for a queued or active run before calling GitHub's workflow dispatch API. Its target is set through `GH_OWNER`, `GH_REPO`, `GH_WORKFLOW_FILE`, and `GH_REF`, with `GH_TOKEN` for authentication.

The GitHub run history sampled on December 1, 2026 showed dispatches every three minutes starting at 6:00 a.m. Central and every 30 minutes in the overnight window checked. The saved Worker source describes a 10-minute off-hours rule. Check the deployed Worker's code and Cron Triggers for the effective schedule.

To run it manually, open the repository's [Actions workflow](https://github.com/ehansontamu/inflow-to-webdav-inventory/actions/workflows/inflow_to_webdav.yml), select **Run workflow**, and choose the branch. A manual run publishes to both WebDAV destinations.

## Configuration

GitHub Actions reads the required values below from repository secrets. For local runs, set the same names as environment variables in your shell.

| Required variables | Purpose |
| --- | --- |
| `INFLOW_API_KEY`, `INFLOW_COMPANY_ID`, `INFLOW_LOCATION_ID` | inFlow API access, company, and inventory location |
| `BC_STORE_ID`, `BC_AUTH_TOKEN` | BigCommerce store and API access for reading orders and catalog products |
| `WEBDAV_URL_TESTING`, `WEBDAV_USER_TESTING`, `WEBDAV_PASS_TESTING` | Testing WebDAV directory URL and Digest credentials |
| `WEBDAV_URL_PROD`, `WEBDAV_USER_PROD`, `WEBDAV_PASS_PROD` | Production WebDAV directory URL and Digest credentials |

Use the directory URL for each WebDAV destination. The script appends `/filteredResponse.json`. Both destinations are required. For a local run that should avoid production, point both sets of WebDAV variables at test destinations.

The optional API base URLs default to `https://cloudapi.inflowinventory.com` for `INFLOW_BASE_URL` and `https://api.bigcommerce.com/stores` for `BC_BASE_URL`. The workflow supplies those same values explicitly. The pricing-scheme map and custom-field mappings are specific to the current inFlow setup and live in [inFlowToWebdav.py](inFlowToWebdav.py).

## Run locally

From the repository root, with the environment variables configured and Python 3.10 available, run

```sh
python -m pip install -r requirements.txt
python inFlowToWebdav.py
```

## Troubleshooting

- Check the **Run inventory sync (single execution)** step in GitHub Actions. Look for an upload success message for each destination. The script logs some request and upload failures without failing the job.
- For a local run, check `logs/inflow_to_webdav.log` for request and upload errors. The script also creates `logs/hang_dump.log` for Python stack dumps.
- If the workflow stops at the BigCommerce SKU check, verify that `BC_STORE_ID` and `INFLOW_COMPANY_ID` point to the intended store and company and that the two catalogs share SKUs.
