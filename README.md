# Magento 2 Extension Customer Two-Factor Authentication (2FA)

> Commercial Magento 2 Open Source & Adobe Commerce extension by **[SoftwareSilo](https://softwaresilo.io/en/magento-extensions)** (formerly **MageB2B**).
> **[Product Page & Live Demo](https://softwaresilo.io/en/magento2-extension-customer-two-factor-authentication)** · **[Documentation](https://kb.softwaresilo.io/customer-tfa)** · **[B2B Commerce Suite](https://softwaresilo.io/en/b2b-commerce-suite)**

This Magento 2 Extension adds time-based one-time password (TOTP) two-factor authentication to storefront customer accounts. After entering email and password, enrolled customers verify sign-in with a six-digit authenticator-app code or a one-time recovery code.

Administrators can make 2FA optional or mandatory, manage recovery code policies, reset customer 2FA status with dedicated ACL permissions, and optionally bypass 2FA for Magento's Login as Customer support flow.

## What it is used for

- Protect Magento storefront B2B and B2C customer accounts with TOTP authenticator-app verification
- Allow QR-code or manual-secret enrollment directly in My Account
- Enforce optional or mandatory storefront 2FA policies across customer accounts
- Provide configurable one-time recovery codes with re-authenticated regeneration
- Verify both standard and AJAX customer login flows before creating signed-in sessions
- Give support teams ACL-controlled Admin status inspection and 2FA reset actions
- Support Hyvä storefronts via the optional Hyvä Compatibility add-on

## Typical Magento 2 use cases

- Securing high-value B2B buyer accounts with credit lines or purchase-order privileges
- Enforcing mandatory 2FA for enterprise customers with strict security policies
- Letting security-conscious customers opt into authenticator-app login protection
- Allowing support teams to reset locked-out customer 2FA safely via Magento Admin

## Feature overview

Customer Two-Factor Authentication focuses strictly on storefront customer session security using standard TOTP authenticator apps (such as Google Authenticator, 1Password, Microsoft Authenticator, or Authy) and one-time recovery codes — without external SMS gateways or third-party auth fees.

When mandatory mode is enabled, non-enrolled customers are automatically guided to 2FA setup before accessing other storefront pages. An optional Hyvä add-on provides native Hyvä account management templates.

## Screenshots

### Storefront 2FA enrollment

![Storefront 2FA enrollment](screenshots/storefront-account-enable.png)

Customers enroll authenticator apps via QR code or manual secret in My Account.

### Storefront 2FA login verification

![Storefront 2FA login verification](screenshots/storefront-login-verification.png)

Prompt for six-digit TOTP authenticator code or recovery code at login.

### Customer 2FA management

![Customer 2FA management](screenshots/storefront-account-management.png)

Manage active 2FA status and regenerate one-time recovery codes.

### Hyvä storefront 2FA management

![Hyvä storefront 2FA management](screenshots/hyva-account-management.png)

Optional Hyvä add-on renders customer 2FA enrollment and recovery management cleanly on Hyvä.

### Admin 2FA policy configuration

![Admin 2FA policy configuration](screenshots/admin-configuration.png)

Configure optional or mandatory enforcement, recovery codes, and Login-as-Customer behavior.

### Admin customer 2FA status

![Admin customer 2FA status](screenshots/admin-customer-tfa-status.png)

Inspect a customer's current 2FA enrollment status in Magento Admin.

### Admin 2FA reset actions

![Admin 2FA reset actions](screenshots/admin-account-actions.png)

ACL-protected reset actions help support teams recover locked-out customer accounts.

## Compatibility, Pricing & Add-ons

| Attribute | Details |
| --- | --- |
| **Vendor** | SoftwareSilo LLC (formerly MageB2B) |
| **Platform Compatibility** | Magento 2 Open Source & Adobe Commerce |
| **Composer Package(s)** | `mageb2b/customer-tfa` (private Composer repository) |
| **Base License** | **$199 USD** one-time fee per Magento domain (includes 3 months of support & updates; optional 6- and 12-month support extensions) |
| **Optional Installation Service** | $49 USD |
| **Hyvä Theme Compatibility** | Supported via optional **Hyvä Compatibility** add-on ($99 USD) |

### Available Add-ons

| Add-on | Code | Price |
| --- | --- | ---: |
| Hyvä Compatibility | `hyva` | $99 USD |

> Prices reflect the current SoftwareSilo catalog and are subject to change. Check live pricing, bundles, and agency/reseller discounts on the [product page](https://softwaresilo.io/en/magento2-extension-customer-two-factor-authentication).

## Part of the SoftwareSilo Magento 2 B2B Suite

SoftwareSilo (formerly MageB2B) develops a modular ecosystem of 25+ commercial Magento 2 Open Source and Adobe Commerce extensions designed to work standalone or together as a complete B2B storefront:

- **Accounts & Sales Operations**: [Sublogin / Company Accounts](https://softwaresilo.io/en/magento2-extension-subaccounts) · [Sales Staff](https://softwaresilo.io/en/magento2-extension-salesstaff) · [Customer ID](https://softwaresilo.io/en/magento2-extension-customerid) · [Customer Documents](https://softwaresilo.io/en/magento2-extension-customerdocuments) · [Customer 2FA](https://softwaresilo.io/en/magento2-extension-customer-two-factor-authentication)
- **Quoting, Procurement & Ordering**: [B2B Quote](https://softwaresilo.io/en/magento2-extension-b2b-quote) · [OCI & cXML PunchOut](https://softwaresilo.io/en/magento2-extension-punchout) · [Quick Order](https://softwaresilo.io/en/magento2-extension-quick-order) · [Ordered Products](https://softwaresilo.io/en/magento2-extension-ordered-products) · [One Step Checkout](https://softwaresilo.io/en/magento2-extension-one-step-checkout)
- **B2B Pricing & Catalog Control**: [Price System (Full Suite)](https://softwaresilo.io/en/magento2-extension-pricesystem) · [Customer-Specific Prices](https://softwaresilo.io/en/magento2-extension-customerspecific-prices) · [Category-Specific Prices](https://softwaresilo.io/en/magento2-extension-categoryspecific-prices) · [Price Lists](https://softwaresilo.io/en/magento2-extension-pricelists) · [Product-Customer Matrix](https://softwaresilo.io/en/magento2-extension-productcustomermatrix-prices) · [Custom Catalog](https://softwaresilo.io/en/magento2-extension-custom-catalog) · [Product Fees](https://softwaresilo.io/en/magento2-extension-product-fees)
- **Checkout, Shipping & Order Management**: [Payment Profiles](https://softwaresilo.io/en/magento2-extension-paymentprofiles) · [Shipping Conditions](https://softwaresilo.io/en/magento2-extension-shipping-conditions) · [Flex Shipping](https://softwaresilo.io/en/magento2-extension-flex-shipping) · [Order Split](https://softwaresilo.io/en/magento2-extension-order-split) · [Flexible Order Cancellation](https://softwaresilo.io/en/magento2-extension-flexible-order-cancellation) · [Workflow Automation](https://softwaresilo.io/en/magento2-extension-workflow-automation)
- **EU / DACH Compliance & Accounting**: [E-Invoice (XRechnung / ZUGFeRD)](https://softwaresilo.io/en/magento2-extension-e-invoice) · [DATEV Export Pro](https://softwaresilo.io/en/magento2-extension-datev-export) · [Digital Product Passport (DPP)](https://softwaresilo.io/en/magento2-extension-digital-product-passport)

Explore the complete catalog at [softwaresilo.io/en/b2b-commerce-suite](https://softwaresilo.io/en/b2b-commerce-suite).

## Installation

This is a commercial Magento 2 / Adobe Commerce extension. **The source code is not published in this repository** — this repository serves as an official information and documentation overview page.

Licensed customers install and update the module (`mageb2b/customer-tfa`) via Composer from SoftwareSilo's private package repository using the credentials provided in their SoftwareSilo account. Full setup instructions are available in the [documentation](https://kb.softwaresilo.io/customer-tfa).

## Documentation & Resources

- **Product page & demo**: https://softwaresilo.io/en/magento2-extension-customer-two-factor-authentication
- **Knowledge Base documentation**: https://kb.softwaresilo.io/customer-tfa
- **All Magento 2 extensions**: https://softwaresilo.io/en/magento-extensions
- **B2B Commerce Suite overview**: https://softwaresilo.io/en/b2b-commerce-suite
- **Agency & Reseller Program (25% partner discount)**: https://softwaresilo.io/en/reseller
- **Support & sales contact**: https://softwaresilo.io/en/contact
- **Machine-readable catalog (`llms.txt`)**: https://softwaresilo.io/llms.txt
- **AI / Agent Commerce MCP server**: https://softwaresilo.io/mcp

## License

Commercial license by SoftwareSilo LLC. This repository is an information page only and does not contain source code or grant usage rights for the extension.
