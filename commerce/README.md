# LaDidiér Commerce

Independent multi-brand commerce platform. Development is isolated from production.

## Architecture
- Unified catalog with brand-specific storefronts, product variants and integer minor-unit prices.
- PostgreSQL for products, inventory, customers, carts, orders and fulfillment.
- Server-authoritative pricing and stock validation; transactional inventory reservations.
- Stripe hosted Checkout, verified and idempotent webhook processing; no card data stored.
- Role-based administration, audit logging, customer authentication and least-privilege access.
- Shipping and tax calculation before purchase; refunds and reconciliation.

## Migration
1. Audit existing storefronts, export products and variants without customer secrets.
2. Build storefront and catalog in preview.
3. Implement cart, database and test-mode payments.
4. Verify shipping, tax, refunds, accessibility and mobile behavior.
5. Migrate one brand at a time after approval. Keep existing Shopify stores active until verified.

No production credentials or customer data belong in this public repository. No live payments or migration until explicitly configured and tested.
