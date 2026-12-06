# Vendryx System Architecture

**Vendryx** is engineered as a hosted, multi-tenant commerce platform combining a compiled **Rust modular monolith**, **PostgreSQL 16 Row-Level Security**, **Redis**, and a **unified Next.js 15 storefront runtime**.

```mermaid
flowchart TD
    SF["Unified Storefront\n(Next.js 15 / React 19 SSR)"] --> Ingress["Host Header Resolver & Ingress"]
    ADM["Merchant Admin Dashboard\n(Apple HIG / React)"] --> Ingress
    Ingress --> Engine["Vendryx Rust Commerce Engine\n(Axum + 34 Domain Modules + Postgres SAGA)"]
    Engine --> PG[("PostgreSQL 16\nFORCE ROW LEVEL SECURITY")]
    Engine --> Redis[("Redis\nCache & Rate Limiting")]
    Engine --> Payments["Payments: Stripe, bKash, Nagad, SSLCommerz, COD"]
    Engine --> Couriers["Couriers: Pathao, Steadfast, RedX"]
    Engine -.->|"Versioned Connector API"| Space["Space Control Plane\n(Syed Systems B2B Ops)"]
```

## Key Architectural Decisions
- **Compile-Time Modular Monolith:** 34 leaf domain modules and 25 provider integrations compile into a single Rust binary—eliminating microservice network latency while keeping strict module isolation.
- **Database-Enforced Multi-Tenancy:** Every tenant row carries `tenant_id` enforced directly by PostgreSQL 16 `FORCE ROW LEVEL SECURITY` rather than relying solely on application-layer filters.
- **Durable Postgres SAGA & Transactional Outbox:** Multi-step checkout, payment capture, inventory reservation, and courier dispatch run as durable workflows with explicit compensation stacks and retry guarantees.
- **Exact Decimal Money:** Every price, discount, tax, and payout uses exact decimal arithmetic to eliminate floating-point rounding discrepancies.
- **Unified Multi-Tenant Storefront:** A single Next.js 15 App Router runtime serves all custom domains and subdomains via dynamic SSR design tokens.
- **Space Control Plane Separation:** Cross-product enterprise organization, entitlement, and billing operations integrate cleanly with **Space** via versioned connector contracts.
