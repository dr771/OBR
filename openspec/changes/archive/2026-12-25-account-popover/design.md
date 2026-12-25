## Context

`<shopify-account>` is rendered, scripted and updated by Shopify. The shop uses new customer accounts, which the popover needs.

## Goals / Non-Goals

**Goals:** account access without leaving the page, using the official component.

**Non-Goals:** a popover of our own with order data; a full upgrade to Dawn 16; changing the mobile menu's account link.

## Decisions

- **Port only Dawn 16's account part.** The header is heavily customized, so taking over the whole section would cost more than it brings.
- **Fixed menu handle, no theme setting.** The team edits the menu in the Admin; a second place to choose a menu adds nothing.
- **`show_account_icon` stays** and keeps gating the icon.
- **Signed in, the theme's own icon covers the component's avatar.** The filled circle and its Shop ring clash with the line icons, and the ring can't be restyled. The component stays the click target. A small check badge in the cart badge's style shows the signed-in state; an initial would read like another counter, and color alone like an active page.
- **The popover is anchored to the button** when it opens, because the announcement bar and the sticky header change the button's position.

## Risks / Trade-offs

- Shopify can change the component without notice, and only colors, fonts and radii can be styled.
- Without the component's script the icon does nothing. The mobile menu and the footer link "Mijn account" still reach the account.
- Sign in with Shop loads an iframe that can keep Chrome from restoring a page instantly on Back. Checked on DEV before going live.
