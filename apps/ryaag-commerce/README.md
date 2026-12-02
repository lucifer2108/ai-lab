# RYAAG Commerce

RYAAG's commerce workspace contains the storefront and the Medusa v2 backend used to power catalog, cart, checkout, customer, and order flows. RYAAG-owned names and customer-facing copy are branded separately; Medusa package names, API identifiers, and required upstream license attribution remain unchanged.

## Workspace

- `apps/backend` — commerce API, admin dashboard, and backend configuration
- `apps/storefront` — Next.js storefront

## Local setup

Use the repository-root [setup guide](../../README.md#ryaag-commerce) for the local database, environment templates, and development commands. Keep `.env` and `.env.local` files private and never commit real credentials.

The backend and storefront use the Medusa framework packages and environment variable names for compatibility. Configure the backend URL and publishable API key using the supplied templates before starting the apps.

## Attribution

This project is adapted from the Medusa open-source commerce starter. See [LICENSE](./LICENSE) for the applicable license and attribution.
