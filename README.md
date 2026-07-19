# Aurion Checkout, front-end demo

The real front end of Checkout Aurion, my commercial multi-tenant checkout platform, running on local mock data. No backend, no network calls, no real payments.

**Try it live: https://aurion-checkout-demo.pages.dev**

Admin login: `demo@example.com` / `demo`. The card form accepts only the test number `4242 4242 4242 4242` and nothing is ever charged. Every record shown is a synthetic fixture.

## Customer checkout

| | |
| --- | --- |
| ![Checkout, identification step](docs/checkout.png) | ![Card payment with live card preview](docs/checkout-payment-card.png) |
| Identification step of the three-step checkout flow for the fictional Copperkettle Coffee Co. storefront | Card payment step: brand detection, live card preview, and the test-card-only gate |

![PIX waiting screen](docs/checkout-pix.png)

PIX payment path: countdown, copy-paste code, and a deliberately non-scannable demo QR. The order auto-confirms after 20 seconds so the full waiting-to-confirmed transition can be seen.

## Admin console

| | |
| --- | --- |
| ![Login](docs/login.png) | ![Dashboard](docs/admin-dashboard.png) |
| Admin login | Financial summary, hourly revenue view, and gateway fee breakdown |
| ![Orders](docs/admin-orders.png) | ![Products](docs/admin-products.png) |
| Orders with status filters across two fictional tenants | Product catalog management |
| ![Checkout settings](docs/admin-checkout.png) | ![Analytics](docs/admin-analytics.png) |
| Checkout configuration | Analytics |

## About this demo

This is the production front end of a real product with the backend deleted and every data call answered by an in-browser mock over committed synthetic fixtures. The production platform runs a multi-tenant backend that isolates each merchant's data, configuration and branding, routes payments across multiple gateways with per-tenant fallback, handles the full chargeback and refund lifecycle, and exposes an MCP server so AI agents can operate the admin programmatically.

The source of this demo and of the product is private. I am happy to walk through the architecture live.

## License

Screenshots and text in this repository are for portfolio review. All rights reserved.
