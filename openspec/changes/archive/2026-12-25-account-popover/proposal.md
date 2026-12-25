## Why

The header account icon is a plain link: one click takes the shopper to Shopify's account pages and out of the shop. Dawn 16 replaced it with Shopify's `<shopify-account>` component, a popover with sign-in, orders and profile, which the Theme Store has required since July 2026. This theme is based on Dawn 15.5.

## What Changes

- The inline header account icon opens Shopify's account popover on the current page.
- Its links come from the shop menu `customer-account-main-menu`, the same menu the account pages use.
- The header keeps the line icon when signed in and adds a small check mark. The avatar setting only affects the account link in the mobile menu.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

- `header-navigation`: what the inline account icon does when it is activated.

## Impact

- `sections/header.liquid`, `assets/base.css`
- Shop: menu `customer-account-main-menu` gets the extra link "Retourneren" (SHOP-SETUP.md).
