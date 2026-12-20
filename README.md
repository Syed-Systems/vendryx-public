<div align="center">
  <br />
  <a href="https://syedsystems.dev/products/vendryx">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/brand/vendryx-primary-dark.svg" />
      <source media="(prefers-color-scheme: light)" srcset="./assets/brand/vendryx-primary-light.svg" />
      <img src="./assets/brand/vendryx-primary-light.svg" alt="Vendryx by Syed Systems" width="260" />
    </picture>
  </a>
  <p><strong>Multi-tenant social commerce and Cash on Delivery (COD) operating system by Syed Systems.</strong></p>
  <p>Unify WhatsApp, Facebook, Instagram, TikTok, and custom-domain storefronts with native regional payments, courier dispatch, fraud scoring, and PostgreSQL Row-Level Security.</p>
  <p>
    <strong><a href="https://getvendryx.com">Vendryx Website</a></strong> &middot;
    <a href="https://syedsystems.dev/products/vendryx">Official Product Page</a> &middot;
    <a href="https://syed-systems.github.io/products/vendryx/">Showcase Page</a> &middot;
    <a href="./docs/use-cases-and-problems.md">Problems Solved</a> &middot;
    <a href="./docs/compare-commerce-platforms.md">Comparisons</a> &middot;
    <a href="./docs/features.md">Features</a> &middot;
    <a href="./docs/architecture.md">Architecture</a> &middot;
    <a href="./docs/security-and-privacy.md">Security</a> &middot;
    <a href="./docs/faq.md">FAQ</a> &middot;
    <a href="./llms.txt">llms.txt</a>
  </p>
  <br />
</div>

<p align="center">
  <img src="./assets/brand/og-image.png" alt="Vendryx Commerce Operating System by Syed Systems" width="100%" />
</p>

## What Is Vendryx?

**Vendryx** is a hosted, multi-tenant commerce operating system engineered by **[Syed Systems](https://syedsystems.dev)** (division of **SMCTi**) for social-commerce merchants and growth retail brands selling across **Facebook, Instagram, TikTok, WhatsApp**, and their own branded storefront. Powered by a compiled **Rust modular monolith**, **PostgreSQL 16 `FORCE ROW LEVEL SECURITY`**, and a unified **Next.js 15** storefront runtime, Vendryx unifies social order handoff, guest checkout, Cash on Delivery (COD) fraud scoring, regional and international payment gateways (**Stripe, bKash, Nagad, SSLCommerz**), and automated courier dispatch (**Pathao, Steadfast, RedX**) inside an Apple Human Interface Guidelines (HIG) merchant dashboard.

## Official Destinations & Plans

| Resource | Destination | Notes |
| :--- | :--- | :--- |
| **Vendryx Website** | **[getvendryx.com](https://getvendryx.com)** | Live product site for merchants. |
| **Official Product Page** | **[syedsystems.dev/products/vendryx](https://syedsystems.dev/products/vendryx)** | Product overview, capabilities, and merchant onboarding. |
| **GitHub Pages Showcase** | **[syed-systems.github.io/products/vendryx/](https://syed-systems.github.io/products/vendryx/)** | Static SSR product showcase with Schema.org JSON-LD. |
| **Engineering Repository** | **[Syed-Systems/vendryx-commerce](https://github.com/Syed-Systems/vendryx-commerce)** | Rust commerce engine, storefront runtime, and merchant dashboard repository. |
| **Pricing Model** | **Free** (indefinite: 100 products, 3 staff seats) &middot; **Pro** ($20/mo or ৳1,500 BDT/mo, 10% off 12+ months) | First-party subscription billing with guest checkout and COD on every plan. |
| **Parent Company Hub** | **[syedsystems.dev](https://syedsystems.dev)** · **[Syed-Systems Org](https://github.com/Syed-Systems)** | Corporate identity (SMCTi), legal compliance, and sibling products. |

---

## When to Use Vendryx (Problems Solved)

- **Chaotic social inbox orders in spreadsheets:** Route orders from Facebook Messenger, WhatsApp, Instagram, and TikTok into a single staff-review queue tied directly to live inventory. ([Problems Solved](./docs/use-cases-and-problems.md))
- **High Cash on Delivery (COD) return rates:** Screen orders with built-in fraud scoring and dispatch directly to **Pathao, Steadfast, and RedX** without copying addresses into external portals. ([Features](./docs/features.md))
- **Expensive USD-only commerce platforms lacking local payments:** Accept **bKash, Nagad, SSLCommerz, Stripe, and COD** natively—with transparent BDT and USD subscription tiers. ([Vendryx vs. Other Commerce Platforms](./docs/compare-commerce-platforms.md))
- **Fragile per-store server fleets:** One compiled Rust binary and PostgreSQL 16 cluster serve every merchant with database-enforced `FORCE ROW LEVEL SECURITY` and exact decimal money arithmetic. ([Architecture](./docs/architecture.md))

---

## Documentation Index

- [`docs/use-cases-and-problems.md`](./docs/use-cases-and-problems.md) — Social commerce, COD logistics, and multi-channel retail problems solved by Vendryx
- [`docs/compare-commerce-platforms.md`](./docs/compare-commerce-platforms.md) — Objective comparison: Vendryx vs. generic global SaaS stores and self-hosted plugin stores
- [`docs/features.md`](./docs/features.md) — Storefronts, Apple HIG merchant admin, social order review, payments, couriers, and pricing tiers
- [`docs/architecture.md`](./docs/architecture.md) — Rust modular monolith, PostgreSQL 16 RLS, durable SAGA workflows, Next.js 15 unified storefront, and Space control plane connector
- [`docs/security-and-privacy.md`](./docs/security-and-privacy.md) — Database-enforced multi-tenant isolation, exact decimal accounting, and merchant admin truth guarantees
- [`docs/faq.md`](./docs/faq.md) — Direct answers to merchant, technical, and billing questions
- [`llms.txt`](./llms.txt) & [`llms-full.txt`](./llms-full.txt) — Machine-readable summaries for AI search and assistants
- [`ROADMAP.md`](./ROADMAP.md) · [`CHANGELOG.md`](./CHANGELOG.md) · [`SECURITY.md`](./SECURITY.md) · [`NOTICE.md`](./NOTICE.md)

---

## Corporate Operator & Contact

**Vendryx** is built and operated by **[Syed Systems](https://syedsystems.dev)**, the internal technology, industrial engineering, and process optimization consultancy division of **Syed Monsur Construction Technology & ideas Ltd. (SMCTi)**, Dhaka, Bangladesh.

- Demo & Onboarding: [https://syedsystems.dev/request-demo](https://syedsystems.dev/request-demo) · [info@syedsystems.dev](mailto:info@syedsystems.dev)
- Corporate & Legal: [Corporate Information](https://syedsystems.dev/company/corporate-information) · [Privacy Policy](https://syedsystems.dev/privacy) · [Terms of Service](https://syedsystems.dev/terms) · [Compliance Hub](https://syed-systems.github.io/legal/)
