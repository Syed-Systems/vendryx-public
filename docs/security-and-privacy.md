# Vendryx Security & Privacy Posture

## Database-Level Tenant Isolation
- **PostgreSQL 16 `FORCE ROW LEVEL SECURITY`:** Every merchant-scoped table requires `tenant_id` and enforces isolation inside the database engine, preventing cross-merchant reads or writes even under concurrent multi-tenant load.
- **Rate Limiting & Ephemeral Caching:** Redis protects public storefront and checkout endpoints against abusive bursts.

## Financial & Operational Integrity
- **Exact Decimal Accounting:** All order totals, COD reconciliations, taxes, and discounts are computed with exact decimal types—never binary floating-point numbers.
- **Merchant Admin Truth Contract:** The merchant dashboard forbids mock storage or fabricated metrics; every displayed status binds to verified API responses.
- **Payment & Webhook Verification:** Payment provider callbacks (Stripe, bKash, Nagad, SSLCommerz) are verified server-side before transitioning order payment state.

## Data Ownership & Responsible Disclosure
- Merchants control their own catalog, customer, and order records; Syed Systems never sells or rents merchant data ([Privacy Policy](https://syedsystems.dev/privacy)).
- Report security vulnerabilities privately to **[info@syedsystems.dev](mailto:info@syedsystems.dev)** (48-business-hour acknowledgment SLA). See [`SECURITY.md`](../SECURITY.md).
