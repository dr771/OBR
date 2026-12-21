## RENAMED Requirements

- FROM: `### Requirement: Featured-brands grid shows the real 11-brand roster, not bolt's demo set`
- TO: `### Requirement: Featured-brands grid follows the configured roster`

## MODIFIED Requirements

### Requirement: Brand marquee scrolls continuously and shows each brand's real logo
The homepage SHALL render exactly one continuously auto-scrolling row of brand marks on a tinted band, owned by its own section `ob-home-brand-marquee` (its brands are that section's blocks) so every hero shares one brand list and no hero carries marquee code, each linking to its collection, reusing `snippets/ob-brand-logotype.liquid` (shared with the Merken hero chips) so both surfaces stay in sync.

#### Scenario: Position below 750px
- **WHEN** the homepage is displayed below 750px wide with the default hero `ob-home-hero` shown
- **THEN** the band SHALL render at full viewport width between the hero copy (after the trust/rating block) and the hero image.

#### Scenario: Position under any other hero
- **WHEN** any other hero is shown, at any width
- **THEN** the band SHALL render at full viewport width directly under that hero.

#### Scenario: Position from 750px up
- **WHEN** the homepage is displayed at 750px wide or more
- **THEN** the band SHALL render at full viewport width directly under the shown hero.

#### Scenario: Seamless loop
- **WHEN** the marquee is displayed
- **THEN** its block list SHALL render twice back-to-back and its track SHALL be translated continuously toward -100% of one rendered set's width, wrapping back to 0 at that point so the loop has no visible seam; the scroll speed SHALL ease toward a slower (not stopped) speed on hover/focus and ease back on leave, and motion SHALL be replaced by a static wrapped row under `prefers-reduced-motion: reduce`.

#### Scenario: Tinted band
- **WHEN** the marquee is displayed
- **THEN** its strip SHALL render on the theme's single light surface tint, the same value used by the featured-brands band, the footer, and the PLP/PDP product-photo surface, not a transparent/white background and not a second, near-identical tint. The hero's floating-card icon tile SHALL use that same value, so no two light surfaces on the page sit one step apart.

#### Scenario: Real logo for a sourced brand
- **WHEN** a marquee item is rendered for a brand with a sourced logo file (FitFlop, Holster, Irasuto Studios, Juicy Couture, Löwenweiss, Nike Swim, Odlo, Pas de Monaco, RH+, Sweaty Betty)
- **THEN** it SHALL render that brand's real logo image (`assets/ob-logo-<handle>.*`) at a uniform grayscale, contrast-boosted, 90%-opacity weight - dark enough that lighter source files (e.g. Holster's cool gray, Pas de Monaco's olive) read at roughly the same weight as the near-black ones, not their own original lightness - and SHALL reveal full color and 100% opacity on hover/focus of the marquee item.

#### Scenario: Inverted logo for a brand with no dark-on-light source file
- **WHEN** a marquee item is rendered for a brand whose only sourced logo file is light-on-transparent, built for a dark surface (RH+)
- **THEN** it SHALL render that logo permanently inverted (dark on this row's light tint) at rest and on hover/focus alike, since the source file has no legible color state to reveal.

#### Scenario: Brand with no synced collection yet
- **WHEN** a marquee block has no `collection` selected but a `brand_handle` setting is set (e.g. `rh-plus`, for a brand not yet synced from Akeneo)
- **THEN** the item SHALL still render, using `brand_handle` to pick the logo and linking to `/collections/<brand_handle>` even though that collection does not exist yet.

#### Scenario: Text fallback for an unsourced brand
- **WHEN** a marquee item is rendered for a collection with no defined logo
- **THEN** it SHALL render the plain collection title without the logo grayscale treatment.

### Requirement: Featured-brands grid follows the configured roster
The "Uitgelichte merken" grid SHALL be its own section
(`sections/ob-home-brand-logos.liquid`) listing the brands configured by the merchant. Each card SHALL show the brand mark from
`snippets/ob-brand-logotype.liquid`, with the collection title as the fallback,
and a short one-line
tagline resolved from the brand collection's `custom.brand_tagline` metafield
(the card's own block setting only as a fallback), laid out in flexible rows. This SHALL be
the only brand-grid section in the theme.

#### Scenario: Copy matches the Merken page
- **WHEN** a shopper reads a brand's one-line tagline on the homepage
- **THEN** it SHALL read identically to that brand's eyebrow on
  `/pages/merken`, because both render the same `custom.brand_tagline` value
  rather than two independently maintained copies.

#### Scenario: Uneven last row stretches to fill
- **WHEN** 11 brand blocks are configured
- **THEN** the grid SHALL render 6 cards in the first row and 5 in the
  second at desktop widths, with the second row's cards stretched to fill
  the full row width — the same technique as `merken-brands-directory`'s
  chip grid.

#### Scenario: Logo at rest and on hover
- **WHEN** a card for a brand with a sourced logo is rendered
- **THEN** its logo SHALL render grayscale, contrast-boosted, at 90% opacity
  at rest — the same weight as the brand marquee — and SHALL reveal full
  color at 100% opacity on hover/focus of the card.

#### Scenario: Descriptions align across a row
- **WHEN** cards in the same row carry logos of different optical heights
- **THEN** each logo SHALL sit centered in a fixed-height mark slot, so
  every card's description starts at the same vertical position.

#### Scenario: The superseded text grid is gone, not hidden
- **WHEN** a merchant opens the homepage in the theme editor
- **THEN** no disabled "OB Uitgelichte merken" text-wordmark section SHALL be
  present. Its section file and stylesheet are removed from the theme; the
  wordmark treatment itself survives in `snippets/ob-brand-logotype.liquid`
  (`style: 'text'`, and automatically for any brand with no sourced logo) with
  its `.ob-logotype` / `.ob-lt-*` rules in `assets/component-ob-merken.css`, and
  the removed section is recoverable from git history at commit `788772c`.
