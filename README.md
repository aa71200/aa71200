# Amirhossein (CodexaWP)

Web and WordPress engineer working with TypeScript, React, PHP, WooCommerce, Stripe, and REST webhooks.
I focus on fixing checkout and payment bugs, webhook verification, WooCommerce HPOS compatibility, and React or WordPress UI and form issues.

## Open-source patches

- [woocommerce/woocommerce-gateway-stripe#6260](https://github.com/woocommerce/woocommerce-gateway-stripe/pull/6260) (merged): avoid syncing empty-cart checkout sessions and guard the classic JS resync path.
- [woocommerce/action-scheduler#1450](https://github.com/woocommerce/action-scheduler/pull/1450) (open): keep retention rules working for actions that have no last attempt date.
- [impress-org/givewp#8626](https://github.com/impress-org/givewp/pull/8626) (open): return HTTP 503 when Stripe webhook event retrieval fails so Stripe retries.
- [woocommerce/woocommerce-gateway-payfast#566](https://github.com/woocommerce/woocommerce-gateway-payfast/pull/566) (open): return HTTP 503 when Payfast ITN validation cannot reach the server.

## Payments, Checkout & Webhooks

- [stripe-webhook-order-sync](https://github.com/aa71200/stripe-webhook-order-sync): Verifies raw-body Stripe signatures in TypeScript and keeps order state monotonic across retries.
- [woo-blocks-hpos-checkout-bridge](https://github.com/aa71200/woo-blocks-hpos-checkout-bridge): Saves custom checkout fields with `WC_Order` CRUD across both Classic and Block Checkout.
- [wp-rest-crm-sync-bridge](https://github.com/aa71200/wp-rest-crm-sync-bridge): Handles signed CRM webhooks, outbound user sync with SSRF checks, and a React log under Tools.
- [dastresi-ban-case-study](https://github.com/aa71200/dastresi-ban-case-study): Excerpts and verification tests from a commercial WooCommerce purchase-access plugin.

## Frontend UI, Blocks & Elementor

- [react-cart-form-kit](https://github.com/aa71200/react-cart-form-kit): Accessible React cart drawer, variant selector, cent-based coupon math, and abort-safe async form hooks.
- [wp-interactive-faq-blocks](https://github.com/aa71200/wp-interactive-faq-blocks): WordPress FAQ blocks using the Interactivity API for live filtering, accordion state, and voting.
- [wp-case-library-elementor](https://github.com/aa71200/wp-case-library-elementor): Case study CPT with a filterable Elementor grid widget, dynamic tags, and display rules.

## Contact

For a bug fix or scoped project, send a short description of the issue to [amirho3ein71200@gmail.com](mailto:amirho3ein71200@gmail.com) or on [Telegram](https://t.me/xx71200).
You can also review my code and open-source work here on [GitHub](https://github.com/aa71200).
