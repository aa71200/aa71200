# Amirhossein

Full-stack web engineer working across **TypeScript, React, Node.js, PHP, Payment & Webhook APIs, and WordPress/WooCommerce**.

I build reliable web interfaces, idempotent payment and webhook backends, third-party API integrations, and custom WordPress/WooCommerce systems — and I step into existing codebases to track down hard-to-reproduce bugs.

## Featured Work

### Web Apps, Frontend & Payments (TypeScript / React / Node.js)

- **[react-cart-form-kit](https://github.com/aa71200/react-cart-form-kit)** — Accessible React + TypeScript cart drawer, variant pricing, integer-cent coupon math, and `AbortController`-backed async form hooks. → **[Live Demo](https://aa71200.github.io/react-cart-form-kit/)**
- **[stripe-webhook-order-sync](https://github.com/aa71200/stripe-webhook-order-sync)** — Node.js/TypeScript webhook fulfillment service with raw-body HMAC signature verification, replay checks, and a monotonic order state machine.

### Integrations, Commerce & CMS (PHP / REST / WordPress)

- **[wp-rest-crm-sync-bridge](https://github.com/aa71200/wp-rest-crm-sync-bridge)** — Bidirectional CRM sync with HMAC-signed webhooks, SSRF-hardened outbound HTTP client, idempotency keys, and a React admin delivery log.
- **[woo-blocks-hpos-checkout-bridge](https://github.com/aa71200/woo-blocks-hpos-checkout-bridge)** — Unified custom checkout fields across Classic Checkout and Block Checkout (Store API) backed by HPOS `WC_Order` CRUD.
- **[dastresi-ban-case-study](https://github.com/aa71200/dastresi-ban-case-study)** — Commercial case study covering purchase-gated access control, responsive Elementor controls, and safe storage migration (includes screenshots & verification tests).
- **[wp-interactive-faq-blocks](https://github.com/aa71200/wp-interactive-faq-blocks)** — Native Gutenberg FAQ blocks built on the WordPress Interactivity API with instant search, schema output, and rate-limited voting.
- **[wp-case-library-elementor](https://github.com/aa71200/wp-case-library-elementor)** — Structured Case Studies CPT with a REST directory endpoint, Elementor filterable grid, dynamic tags, and display rules.

## Open-Source Contributions

- [woocommerce/woocommerce-gateway-stripe#6260](https://github.com/woocommerce/woocommerce-gateway-stripe/pull/6260) *(merged)* — Avoid syncing empty-cart checkout sessions and guard the classic JS resync path.
- [woocommerce/action-scheduler#1450](https://github.com/woocommerce/action-scheduler/pull/1450) *(open)* — Keep retention cleanup working for actions without a last-attempt date.
- [impress-org/givewp#8626](https://github.com/impress-org/givewp/pull/8626) *(merged)* — Return HTTP `503` when Stripe webhook event retrieval fails so Stripe retries.
- [woocommerce/woocommerce-gateway-payfast#566](https://github.com/woocommerce/woocommerce-gateway-payfast/pull/566) *(merged)* — Return HTTP `503` when Payfast ITN validation cannot reach the server.

## How I Can Help

- **Frontend & UI:** React/TypeScript components, accessible drawers/forms, state & race-condition fixes, responsive layout debugging.
- **Backend & Integrations:** Payment/Stripe webhook verification, idempotent order/event processing, REST APIs, and third-party CRM or shipping syncs.
- **WordPress & WooCommerce:** Custom plugins, Gutenberg blocks, Elementor widgets, and HPOS / Checkout Block compatibility.

## Contact

Have a bug to fix or a scoped feature to ship? Reach out with a short summary:
- **Email:** [amirho3ein71200@gmail.com](mailto:amirho3ein71200@gmail.com)
- **Telegram:** [@xx71200](https://t.me/xx71200)
