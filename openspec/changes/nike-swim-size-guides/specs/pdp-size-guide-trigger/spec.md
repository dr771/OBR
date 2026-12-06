## ADDED Requirements

### Requirement: Nike Swim clothing receives model-specific measurements

The Maatadvies dialog SHALL show Nike Swim body measurements and fit advice only for supported Nike Swim clothing models with matching storefront sizes. It SHALL use centimetres and storefront size labels. Chart selection SHALL use the model code and expected size option.

#### Scenario: An approved Nike Swim clothing model opens Maatadvies

- **WHEN** a shopper opens Maatadvies on a supported Nike Swim clothing model
- **THEN** the dialog shows only that model's chart, with rows for sizes present in both the storefront option and the source chart

#### Scenario: Nike identifies the Racerback as girls' swimwear

- **WHEN** a shopper opens Maatadvies for Nike Swim model NESSB711
- **THEN** the dialog uses the girls' chart regardless of the shop's gender classification

#### Scenario: No chart matches the product and size option

- **WHEN** a shopper opens Maatadvies for an accessory, an unsupported model, or a size option without matching measurements
- **THEN** the dialog shows the existing unavailable-guide message
