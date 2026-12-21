## MODIFIED Requirements

### Requirement: Every product card carries its brand as a styling hook
Each rendered product card SHALL expose its brand in the markup twice: as a class `ob-brand--<vendor handleized>` on the card wrapper, and as `data-brand="<vendor>"` on the card's custom element for scripting and debugging. The hook SHALL be emitted by the shared card snippet so every card surface — collection grid, search, related products, featured collection, collage, complementary products — carries it identically.

#### Scenario: Product has a vendor
- **WHEN** a product whose `vendor` is "Holster" renders on any card surface
- **THEN** its card wrapper carries `ob-brand ob-brand--holster` and its card element carries `data-brand="Holster"`

#### Scenario: Product has no vendor
- **WHEN** a product with an empty `vendor` renders
- **THEN** neither the class nor the data attribute is emitted, and the card keeps stock rendering

#### Scenario: A new brand's first product syncs
- **WHEN** a product for a brand never seen before syncs with `vendor` set
- **THEN** its cards carry that brand's hook automatically, with no theme-side mapping to update

### Requirement: Brand photo corrections apply to every surface rendering the product card

A brand's photo-correction custom-property overrides (padding, `object-fit`, tile background, blend mode) SHALL apply identically wherever that brand's product card renders — the collection grid, homepage featured collections, related products, and collage blocks alike — since the correction is declared on the brand class (`.ob-brand--<vendor handle>`), not on a grid-container-scoped selector.

#### Scenario: A corrected brand's card renders on the homepage
- **WHEN** a Holster product card renders inside a homepage featured collection or collage block
- **THEN** its photo shows the same brand-specific padding and treatment as the identical card in the collection grid

#### Scenario: A corrected brand's card renders in related products
- **WHEN** a Holster product card renders inside the PDP's related-products section
- **THEN** its photo shows the same brand-specific correction as the collection grid
