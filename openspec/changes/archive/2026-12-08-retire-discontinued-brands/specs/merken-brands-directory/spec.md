## MODIFIED Requirements

### Requirement: Hero includes a brand-mark chip grid
Below the title/subheading, the hero SHALL render one chip per brand block, each containing a per-brand brand mark (not the plain collection title), laid out with a flex-wrap technique so a short last row's chips stretch to fill the row instead of leaving a dead gap.

#### Scenario: Short last row fills the width
- **WHEN** the brand count does not divide evenly into the desktop row length
- **THEN** the last row's chips SHALL stretch to fill the full row width rather than leaving empty space.

#### Scenario: Real logo for a sourced brand
- **WHEN** a chip is rendered for a brand with a sourced logo file (FitFlop, Holster, Irasuto Studios, Juicy Couture, Löwenweiss, Mechanix, Nike Swim, Odlo, Pas de Monaco, RH+, Sweaty Betty)
- **THEN** it SHALL render that brand's real logo image (`assets/ob-logo-<handle>.*`, sourced from `snippets/ob-brand-logotype.liquid`) at a uniform grayscale, contrast-boosted, reduced-opacity weight - dark enough that lighter source files don't read pale next to the near-black ones - and SHALL reveal full color and opacity on hover/focus of the chip.

#### Scenario: Text fallback for a brand with no sourced logo
- **WHEN** a chip is rendered for a configured brand with no sourced logo
- **THEN** it SHALL render the collection title without the logo grayscale treatment.

#### Scenario: Unknown brand falls back to plain text
- **WHEN** a chip is rendered for a collection handle with no defined brand mark
- **THEN** it SHALL render the plain collection title rather than erroring or rendering empty.

### Requirement: Tile photography prefers a curated image, falling back to the collection's own featured image
Each tile SHALL render a full-bleed (`object-fit: cover`, no surface-tint multiply blend) photo. For brands with a curated lifestyle/campaign image in `assets/ob-brand-<handle>.jpg` (as resolved by `snippets/ob-brand-hero-image.liquid`), that image SHALL be used; all other brands SHALL fall back to the collection's own `featured_image`.

#### Scenario: Curated brands use their theme asset
- **WHEN** the tile is for a brand with a curated asset (fitflop, holster, irasuto-studios, juicy-couture, loewenweiss, nike-swim, odlo, pas-de-monaco, sweaty-betty)
- **THEN** the tile image SHALL be `assets/ob-brand-<handle>.jpg`, not the collection's featured image, even if the collection's featured image later changes.

#### Scenario: Uncurated brands fall back to Shopify data
- **WHEN** the tile is for a brand with no curated asset (for example, Briko)
- **THEN** the tile image SHALL be the collection's own `featured_image`, so a newly synced collection with no curated shot still renders something instead of a broken image.

#### Scenario: No multiply blend on tile photography
- **WHEN** any tile photo is rendered
- **THEN** it SHALL NOT have `mix-blend-mode: multiply` applied — these are campaign/lifestyle frames on their own backdrop, not cut-out packshots on the shared surface tint (contrast with `plp-card-swatches`, where multiply is correct).
