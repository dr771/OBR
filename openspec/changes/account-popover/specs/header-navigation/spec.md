## MODIFIED Requirements

### Requirement: Customer account icon is independently configurable
The header SHALL provide a merchant setting that controls whether its inline customer-account icon is rendered, defaulting to hidden. This setting SHALL not change customer-account availability. The inline icon SHALL open Shopify's account popover on the current page instead of navigating away, and the popover's links SHALL come from the shop menu `customer-account-main-menu`. When the inline icon is hidden and the header drawer is active, the drawer SHALL expose the Login/account link.

#### Scenario: Default account-icon state
- **WHEN** a header uses no stored value for the new setting
- **THEN** the inline customer-account icon is absent and the wishlist heart remains visible immediately before the cart icon

#### Scenario: Merchant enables account icon
- **WHEN** the merchant enables the customer-account icon setting and customer accounts are available
- **THEN** the inline account icon renders before the wishlist heart

#### Scenario: Signed-out shopper activates the account icon
- **WHEN** a signed-out shopper activates the inline account icon
- **THEN** a popover with sign-in and the account menu's links opens and the shopper stays on the current page

#### Scenario: Signed-in customer activates the account icon
- **WHEN** a signed-in customer activates the inline account icon
- **THEN** the popover shows the account menu's links without sign-in options, and the icon itself is the same as for a signed-out shopper

#### Scenario: Drawer preserves account access
- **WHEN** the customer-account icon setting is disabled at a viewport narrower than 990px
- **THEN** the header drawer includes the Login/account link
