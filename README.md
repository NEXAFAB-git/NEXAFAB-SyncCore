# NEXAFAB SyncCore

**Enterprise integration middleware for SAP and multi-channel commerce.**

NEXAFAB SyncCore is designed to bring ERP operations and online storefronts into one integration layer. Its target architecture connects **SAP** with **Shopify, WooCommerce, and BigCommerce** through platform-specific connectors, normalized data models, controlled event processing, and auditable synchronization workflows.

## Multi-store integration architecture

The intended topology is one SAP ERP integration connected to multiple commerce channels:

```mermaid
flowchart LR
    SHOP[Shopify Store] <--> CORE[NEXAFAB SyncCore]
    WOO[WooCommerce Store] <--> CORE
    BIG[BigCommerce Store] <--> CORE
    CORE <--> SAP[SAP ERP]
```

This is the product architecture and integration direction—not a claim that all four live connectors are already production-enabled. Connector implementation status is shown below so the repository accurately reflects the current codebase.

## Connector status

| Platform | Current status | Verified scope |
|---|---|---|
| SAP S/4HANA Cloud | Implemented; sandbox read-only | SAP Business Accelerator Hub public sandbox; OData V2 reads for Business Partners, Products, and Sales Orders |
| Shopify | Implemented | Admin GraphQL API; product, order, and inventory reads; signed webhook event intake; product-to-SAP mapping preview |
| WooCommerce | Planned connector | Target commerce channel; connector and live API validation are not yet implemented |
| BigCommerce | Planned connector | Target commerce channel; connector and live API validation are not yet implemented |

The SAP sandbox contains shared sample data. It is not a private NEXAFAB tenant or a customer's production system. A connector is considered connected only after its actual authentication and read operations pass.

## Current Shopify ↔ SAP workflow

The current dashboard can read Shopify products and SAP product sample records, normalize Shopify product variants, compare exact identifiers, and save a persistent mapping-preview audit run.

Important identifier rule: SAP's `Product` field is SAP's product identifier. It is not automatically the same thing as a Shopify SKU. SyncCore only reports exact string matches as candidates; other records require an explicit mapping agreed with the SAP customer.

The shared SAP sandbox returns at most 50 product records per request. This is a sample-data comparison, not a full-catalogue duplicate check.

## Multi-channel workflow target

As WooCommerce and BigCommerce connectors are implemented, the same integration layer is intended to provide:

- Store-specific authentication and connection health.
- Product, variant, inventory, order, and fulfillment event ingestion where supported by each platform.
- A canonical product and order representation across storefronts.
- Explicit field and identifier mappings between each store and SAP.
- Idempotent event handling, retries, dead-letter visibility, and audit history.
- Per-tenant controls and permission-aware synchronization.

Platform capabilities and field mappings will be validated against each store's official API before enabling a production workflow.

## Write capability and safety

The current SAP sandbox connector is read-only. SyncCore does not create, update, or delete SAP records. The Shopify webhook worker validates and safely parks product events with the status `awaiting_sap_write_enablement`; it does not attempt business-record writes.

Both `SYNC_WRITE_ENABLED` and `SAP_WRITE_ENABLED` remain false. Do not enable writes against the shared sandbox. A production write workflow requires an authorized customer SAP tenant, approved API authentication and permissions, verified entity operations, SAP-specific field mapping, idempotency, retries, and audit controls.

## API endpoints

- `GET /health` — API health.
- `GET /api/v1/integrations` — integration configuration and connection status.
- `GET /api/v1/shopify/status` — Shopify authentication and granted scopes.
- `GET /api/v1/shopify/products` — Shopify products.
- `GET /api/v1/shopify/orders` — Shopify orders.
- `GET /api/v1/shopify/inventory` — Shopify inventory levels.
- `GET /api/v1/sap/status` — SAP sandbox connectivity.
- `GET /api/v1/sap/business-partners?top=10`
- `GET /api/v1/sap/products?top=10`
- `GET /api/v1/sap/sales-orders?top=10`
- `GET /api/v1/shopify/products/mapping-preview` — no-write mapping preview.
- `POST /api/v1/sync/previews/shopify-products-to-sap` — save a read-only mapping preview and audit events.
- `GET /api/v1/sync/runs` and `GET /api/v1/sync/runs/{run_id}/events` — persistent audit history.
- `POST /api/v1/webhooks/shopify/events` — verified Shopify webhook event receiver.
- `GET /api/v1/webhooks/shopify/status` — webhook queue and processing status.

Interactive API documentation: `http://127.0.0.1:8000/docs`

## Local configuration

Create the local secret directory and copy the example template:

```powershell
New-Item -ItemType Directory -Force "$env:USERPROFILE\.nexafab-synccore"
Copy-Item .env.example "$env:USERPROFILE\.nexafab-synccore\.env"
```

Configure Shopify and SAP credentials only in the local environment file. Never commit credentials or paste them into chat.

SAP configuration:

```dotenv
SAP_SANDBOX_BASE_URL=https://sandbox.api.sap.com/s4hanacloud
SAP_API_KEY=your-sap-api-key
SYNC_WRITE_ENABLED=false
SAP_WRITE_ENABLED=false
```

See [docs/SAP_SETUP.md](docs/SAP_SETUP.md) for SAP sandbox and customer-tenant requirements. See [docs/SHOPIFY_SETUP.md](docs/SHOPIFY_SETUP.md) for the Shopify development store. The migration checklist is in [docs/SAP_MIGRATION_PLAN.md](docs/SAP_MIGRATION_PLAN.md).

## Run the development stack

```powershell
powershell -ExecutionPolicy Bypass -File scripts\start-dev.ps1
```

- Dashboard: `http://127.0.0.1:5173`
- API: `http://127.0.0.1:8000`
- API docs: `http://127.0.0.1:8000/docs`

Stop Docker services with:

```powershell
powershell -ExecutionPolicy Bypass -File scripts\stop-dev.ps1
```

PostgreSQL, RabbitMQ, and Redis volumes are retained. The migration does not drop database tables or volumes.

## SAP Business One

SAP Business One is a separate product and API surface from SAP S/4HANA Cloud. SyncCore does not currently claim Business One compatibility. A dedicated Business One connector and authorized test environment must be implemented and validated separately.

## Development status

The current codebase has SAP S/4HANA sandbox and Shopify connectors. The SAP sandbox connector is read-only and has previously passed live reads for Business Partners, Products, and Sales Orders. WooCommerce and BigCommerce are part of the multi-store target architecture, but their connectors are not yet implemented. Backend tests and frontend production-build results should be rerun against the current checkout before relying on historical test counts.
