# Amirhossein

**Independent Web & WordPress Engineer (TypeScript, React, PHP, WooCommerce)**

I work asynchronously with online stores, SaaS teams, and agencies on bug fixes, checkout flows, API integrations, and scoped feature work.

## What I work on

- **Frontend UI & forms** · TypeScript, React, responsive layout fixes (mobile viewports, drawers, z-index/modal issues), accessible form validation, and race-condition-safe async state.
- **Checkout, payments & webhooks** · Raw-body HMAC/Stripe signature verification, idempotent order fulfillment ledgers, WooCommerce Classic/Block Checkout (`Store API`), and HPOS order CRUD.
- **Core WordPress & REST APIs** · Custom Post Types, InnoDB tables and migrations, `@wordpress/scripts` React admin UIs, signed CRM sync webhooks, and outbound SSRF guards.
- **Elementor & Block Editor** · Custom Elementor widgets, Dynamic Tags, display rules, Block API v3, and Interactivity API modules backed by PHPUnit, Vitest, and Playwright checks.

## Selected projects

| Repository | Stack | Focus |
| --- | --- | --- |
| [`stripe-webhook-order-sync`](https://github.com/aa71200/stripe-webhook-order-sync) | TypeScript / Node.js | Raw-body Stripe webhook verification, replay protection, and idempotent order fulfillment ledger. |
| [`react-cart-form-kit`](https://github.com/aa71200/react-cart-form-kit) | TypeScript / React | Cart reducer with minor-unit coupon math, variant pricing, accessible drawer, and serialized form hook. |
| [`woo-blocks-hpos-checkout-bridge`](https://github.com/aa71200/woo-blocks-hpos-checkout-bridge) | PHP / WooCommerce | Shared checkout-field validation and HPOS order CRUD across Classic and Block Checkout. |
| [`wp-rest-crm-sync-bridge`](https://github.com/aa71200/wp-rest-crm-sync-bridge) | PHP / React | WordPress plugin with a React admin console, signed webhooks, event log, and outbound SSRF controls. |
| [`wp-case-library-elementor`](https://github.com/aa71200/wp-case-library-elementor) | PHP / Elementor | Structured case studies, filterable Elementor widget, Dynamic Tag, and display rules. |
| [`wp-interactive-faq-blocks`](https://github.com/aa71200/wp-interactive-faq-blocks) | PHP / JS | Native dynamic FAQ blocks using the Interactivity API, voting endpoints, and PHPUnit/E2E checks. |
| [`dastresi-ban-case-study`](https://github.com/aa71200/dastresi-ban-case-study) | PHP / WooCommerce | Commercial case study covering purchase-based access, Elementor adapters, and storage migrations. |

## Open-source patches

- [`woocommerce/woocommerce-gateway-stripe#6260`](https://github.com/woocommerce/woocommerce-gateway-stripe/pull/6260) (merged): skip empty-cart checkout session sync and guard classic JS resync.
- [`woocommerce/action-scheduler#1450`](https://github.com/woocommerce/action-scheduler/pull/1450) (open): respect retention for actions without a last attempt date.
- [`impress-org/givewp#8626`](https://github.com/impress-org/givewp/pull/8626) (open): return HTTP 503 when Stripe webhook event retrieval fails.
- [`woocommerce/woocommerce-gateway-payfast#566`](https://github.com/woocommerce/woocommerce-gateway-payfast/pull/566) (open): return HTTP 503 when Payfast ITN validation is unavailable.

Contact: [amirho3ein71200@gmail.com](mailto:amirho3ein71200@gmail.com) · [Telegram](https://t.me/xx71200)
