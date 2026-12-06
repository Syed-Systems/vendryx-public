# Vendryx Frequently Asked Questions

### Do merchants have to host or manage servers to use Vendryx?
No. Vendryx is a hosted multi-tenant commerce operating system operated by Syed Systems. Merchants manage products, orders, custom domains, payments, and couriers directly from the dashboard.

### Which payment methods and couriers are supported?
Vendryx supports **Stripe, bKash, Nagad, SSLCommerz, and Cash on Delivery (COD)** for payments, and integrates directly with **Pathao, Steadfast, and RedX** for automated parcel dispatch.

### How much does Vendryx cost?
Vendryx includes an **indefinite Free tier** (up to 100 products and 3 staff seats, with guest checkout and COD included) and a **Pro tier** at **$20/month** or **৳1,500 BDT/month** (with a 10% flat discount on 12+ month commitments).

### Can I connect my own domain name?
Yes. Vendryx's unified Next.js 15 storefront runtime serves merchants on their custom domain or a managed subdomain with SSR rendering.

### How does Vendryx protect merchant data on shared infrastructure?
Vendryx enforces `tenant_id` isolation inside PostgreSQL 16 using `FORCE ROW LEVEL SECURITY` on every merchant table, backed by exact decimal money handling and durable Postgres SAGA workflows.

### How can I request a demo or merchant onboarding?
Visit **[syedsystems.dev/products/vendryx](https://syedsystems.dev/products/vendryx)**, submit a request at **[syedsystems.dev/request-demo](https://syedsystems.dev/request-demo)**, or email **[info@syedsystems.dev](mailto:info@syedsystems.dev)**.
