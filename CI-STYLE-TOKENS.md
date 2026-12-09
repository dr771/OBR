# CI Style Tokens — reference

Reusable reference for the design conventions already shipped across PDP,
footer, PLP swatches, announcement bar, and (as of 2026-09-01) the cart
drawer. Compiled while matching the empty cart-drawer to house style so the
next component doesn't need a fresh multi-agent audit to re-derive the same
values. Not a spec (no SHALL/MUST requirements) — a lookup table. If a value
here and the live theme disagree, the theme wins; re-verify via
`getComputedStyle` before trusting an old entry (see CLAUDE.md's memory
provenance rule — same caveat applies to this file).

## Font stack

- Body: **Inter**. Headings: **Fraunces** (serif) — **authoritative rule is
  MIXED-SHOPS-PLAYBOOK.md:300-302, read that first**: "Dense commerce
  UI... uses the Inter/body variable... Fraunces reserved for true
  headings." In practice this cashes out by *surface*, not by tag or size,
  and the real mechanism is Dawn's own default: the theme's heading-font
  setting is Fraunces, so **every untouched `<h1>`-`<h6>` (and `.h0`-`.h5`
  utility class) is Fraunces sitewide unless a surface explicitly forces it
  back to Inter**. PLP, PDP, and (2026-09-03) the homepage never got that
  override, so they stay on the default; cart (drawer and full page),
  footer, announcement bar, predictive search, wishlist, and account/utility
  pages all carry an explicit Inter force, regardless of whether the element
  is a big `<h1>` or a small label. (An earlier version of this doc guessed
  "genuine display heading vs. dense UI" as the dividing line and wrongly
  kept the `/cart` page's h1s in Fraunces because they looked
  page-level-prominent — corrected 2026-09-01 per the owner: the surface is
  what matters, not how big the text renders.) Explicit forces already in
  place: `component-ob-footer.css:109`, `component-ob-announcement-bar.css:21`,
  `component-ob-swatches.css:450/524/532/554/569`, `component-ob-pdp.css:640`
  (dense elements *within* the PDP surface, e.g. its accordion labels — the
  PDP product `<h1>` itself stays Fraunces since PDP never overrides it),
  `component-ob-cart-page.css` (`/cart` page h1s + login h2). The homepage's
  seven sections (`homepage-sections` spec) deliberately add no such
  override either, matching bolt's own homepage typography 1:1.
- **The entire cart drawer is force-Inter site-wide**:
  `.cart-drawer, .cart-drawer * { font-family: var(--font-body-family) !important; }`
  (`component-cart-drawer.css:527-530`). If a drawer heading looks wrong,
  it's never font-family — check weight/tracking/size.
- Dawn ships Inter 400/700 only. `theme.liquid` loads 500/600 explicitly
  (`layout/theme.liquid:82-100`) — a declared 500/600 with no loaded face
  silently remaps to 400/700, invisible to `getComputedStyle` diffing.
- `--font-heading-scale` / `--font-body-scale` are theme-setting driven (both
  `1.0` on live as of 2026-09-01) — `calc(var(--font-heading-scale) * Xrem)`
  patterns scale with the merchant's own type-scale setting, so prefer them
  over a bare `Xrem` when matching an existing heading.

## Color tokens

- `--ob-accent: #38b6ff` (`base.css:7`) — the one global CTA/brand-blue
  token. **Too light for AA text contrast** (~2.3:1 on white) — never use as
  link/label text color directly.
- `--ob-pdp-accent-ink: #0d80c4` (`component-ob-pdp.css:36`) — the readable,
  AA-safe darker sibling, used wherever accent color must sit on top of body
  text (hover ink, PDP accent copy). **Reuse this literal hex (`#0d80c4`)
  outside PDP scope** — component-scoped tokens (`--ob-pdp-*`) are not meant
  to be referenced cross-component in this codebase; duplicate the value, not
  the variable name. Shipped example: `component-cart-drawer.css` login link.
- `--ob-pdp-accent-icon: #1e9fe6` — accent for icons/hover-*background*
  (not text). Same value as `--ob-button-background-hover`.
- Ink scale (PDP-scoped, `component-ob-pdp.css:15-41`): `--ob-pdp-ink:
  #0f172a` (near-black, also `--ob-button-background`), `--ob-pdp-ink-light:
  #334155`, `--ob-pdp-ink-muted: #64748b`, `--ob-pdp-line: #e2e8f0`.
- Surface tint (reused across PDP/PLP/swatches): `#f1f5f9`
  (`--ob-pdp-photo-surface`, `--ob-product-photo-surface`) — a light tint
  used as the photo backdrop that images `mix-blend-mode: multiply` onto.
- Global page foreground: `rgb(18, 18, 18)` (`--color-foreground`, measured
  live) — near-black, not pure black.

**Christmas collection hero (2026-12-08).** The `kerstcollectie` hero uses the homepage gift photo as a decorative background layer faded into the standard `#f1f5f9` tint. At 990px and above it fills the right side. At narrower widths it fades into the top-right corner and keeps the filters close to the description.

**Cadeaus onder €50 (2026-12-09).** A still from Cindy’s mailing GIF uses the same tint and fade, with a tighter crop on desktop and a smaller corner accent on mobile. The shorter hero brings the product filters closer to the heading.

## Buttons

`assets/component-ob-buttons.css` — two layers, apply both together:

1. **`.button`** (base, applies everywhere via `:not(.button--tertiary,
   .button-close, .slider-button, .share-button__button, .button-show-more,
   .button-show-less)`): pill shape (`border-radius: 999.9rem`), dark-ink
   fill (`#0f172a`), white text, hover fills `#1e9fe6`. This alone still
   carries **Dawn's raw label typography** (400 weight; its ~1px
   letter-spacing was removed theme-wide 2026-09-11) — color/shape only.
2. **`.ob-button--cta`** — the actual default CTA-label refinement on top of
   `.button`: `min-width: 20.5rem; min-height: 4.4rem; padding: 1.2rem
   2.8rem; font-size: 1.4rem; font-weight: 600; letter-spacing: normal;
   text-transform: none;`. Originally scoped to `.collection__view-all
   .ob-button--cta` (PLP/homepage "Alles bekijken" only) — **unscoped to a
   bare class 2026-09-01** so it's reusable. **Always pair `class="button
   ob-button--cta"` for any new primary CTA** rather than hand-tuning
   `.button` label typography per-component.
   - Reference/live examples: `sections/featured-collection.liquid:228`
     ("Alles bekijken"), `snippets/cart-drawer.liquid` empty-state "Continue
     shopping", `sections/main-cart-items.liquid` `/cart` empty-state
     "Continue shopping", `sections/main-cart-footer.liquid` `/cart` checkout
     button (`.cart__ctas button { width: 100% }` already makes it
     full-width — `.ob-button--cta`'s `min-width` doesn't fight that, only
     the label typography and `min-height` apply).
   - PLP load more uses the shared filled pill treatment through
     `.ob-load-more__button` in `component-ob-plp.css`.

3. **`.ob-button--outline`** — paired secondary action: same pill radius,
   `1px` border `#d9dee5`, background-colour fill, near-black text, and a
   subtle `#f8fafc` hover surface with near-black border. Use together with
   `class="button ob-button--outline"`; the shared discount-code Apply button
   uses this treatment on both cart surfaces.
4. **Checkout labels** — `.cart__checkout-button` is uppercase on cart and
   drawer checkout CTAs; the subtotal dot and amount retain their normal case.

## Links (inline text, not buttons)

PDP back-link spacing (`component-ob-pdp.css`, 2026-10-05): the breadcrumb owns
2.1rem top / 1.9rem bottom below 750px (1px optical shift down, following Android
review) and equal 2.4rem gaps from 750px. The product
section's top padding is suppressed and the nav uses flex, preventing Dawn's
section gap and inline baseline spacing from unbalancing the two sides.

Consistent pattern across the codebase: muted/ink at rest → accent or full
ink on hover, mostly no default browser underline unless the link is a
"trigger" affordance inside running text.

- Breadcrumbs (`component-ob-pdp.css:126-135`): `color:
  var(--ob-pdp-ink-muted); text-decoration: none;` → hover
  `var(--ob-pdp-ink)`.
- Size-guide trigger (`component-ob-pdp.css:522-543`): muted ink,
  `text-decoration: underline; text-underline-offset: 0.4rem;` → hover full
  ink. This is the closest analog for an inline sentence link.
- Footer link list (`component-ob-footer.css:133-145`): `rgb(100,116,139)`
  (≈ `--ob-pdp-ink-muted`) → hover `rgb(30,159,230)` (`#1e9fe6`).
- Cart-drawer login link (`component-cart-drawer.css`, 2026-09-01): accent
  ink `#0d80c4` at rest (not muted — it's the section's one CTA),
  `text-decoration: underline; text-underline-offset: 0.2rem;` → hover full
  ink `#0f172a`.

## Headings — the real rule

Not "dense UI vs. display heading" (an early miscall in this doc's first
draft) — the actual signal is **CI-matched vs. still-raw-Dawn**. Every
heading this project has touched, whether serif display copy (PDP `<h1>`
product title) or a compact Inter UI label (`.drawer__heading`), ends up at
the same two values. Untouched Dawn headings are the odd ones out.
- `font-weight: 600` (not the raw `--font-heading-weight` setting, which is
  `400` live — Dawn's h1-h5 default weight is regular, not bold).
- `letter-spacing: normal`/slightly negative (`-0.01em`-ish) — never
  positive. **No positive tracking anywhere in the theme** (owner decision
  2026-09-11, `storefront-letter-spacing` spec): Dawn's inherited body
  `0.06rem`, its heading/button/badge/label/caption tracking, and every
  brand label, badge, card/tile label, and brand text wordmark are all
  `normal`. **One deliberate exception: section eyebrows**, the small
  uppercase kicker line above a section heading, keep wide tracking. On the
  homepage (e.g. "Uitgelichte merken") that is 12px/600 at `0.336rem`; on
  `/cart` it is `0.24rem`. Labels on a card, tile, or floating card are not
  section eyebrows and stay `normal`. The only other positive value is the
  star-rating glyph row in `component-rating.css`, which is width geometry,
  not text.
- Font-family is a **separate decision from weight/tracking, but not an
  independent judgment call** — see "Font stack" above: Fraunces only on
  PLP/PDP, Inter everywhere else, by surface. Don't reason it out per
  element (a mistake this doc made once already, on `/cart`'s h1s).
- `component-ob-typography.css` already applies weight 600 / `-0.01em`
  globally to **bare, unclassed `h2`/`h3`** tags site-wide (its `:not(.h0,
  .h1, .h2, .h3, .h4, .h5, ...)` exclusion list only skips elements carrying
  those utility classes) — but it does **not** touch font-family, so a
  non-PLP/PDP surface's bare h2/h3 gets the weight/tracking fix for free
  and still needs its own font-family override (this is exactly what bit
  `/cart`'s `.cart__login-title` h2). **There is no equivalent sitewide
  `h1` rule at all** — every plain `<h1>` site-wide (customer
  account/login/addresses, 404, blog title, collection banner, `/cart`'s
  two h1s) was still on raw Dawn weight/tracking as of 2026-09-01 unless a
  surface added its own override (PDP via `.ob-pdp h1`; `/cart` now does
  too). Don't add a blanket global `h1:not(...)` rule without deciding to
  touch all of those pages at once — fix per-surface instead, scoped like
  the examples below.
- Match size to the *nearest sibling in the same block*, not just to a
  component elsewhere — a label at 14px next to a sentence still at 16px
  reads as inverted hierarchy even if each is individually "correct" against
  some other reference. (Caught by eye on the cart-drawer login block; a
  computed-style diff per-element alone didn't flag it.)
- Reference implementations, all Inter/600/tight: `.drawer__heading`,
  `.cart-item__name`, `.footer-block__heading`, PDP eyebrow label,
  `/cart`'s `.cart__empty-text`/`.title--primary`/`.cart__login-title`
  (`component-ob-cart-page.css`). Fraunces/600/tight: PDP `<h1>` only.

## A querySelector gotcha when verifying cart surfaces live

The cart **drawer** (header, sitewide) and the full **`/cart` page** render
overlapping class names (`cart__empty-text`, `cart__login-title`,
`cart__login-paragraph`) for their own, separately-styled empty states — and
the drawer's markup is present in the DOM on *every* page, including `/cart`
itself, rendered before `<main>`. A bare `document.querySelector('.cart__empty-text')`
on the `/cart` page silently returns the **drawer's** (hidden) element, not
the page's own — its computed style will look "already fixed" even when the
page's own heading isn't touched yet. Always scope the query: `main
.cart__empty-text` for the page, `.cart-drawer .cart__empty-text` for the
drawer's own CSS scoping mirrors this: `.cart-drawer .foo` for the drawer,
`cart-items .foo` for the page (its own wrapper custom element, distinct
from `<cart-drawer>`) — see `component-ob-cart-page.css`.

## Content pages — `ob-content` (2026-09-30)

Text/content pages (FAQ, verzending-en-retour, …) are plain HTML page bodies
styled by the theme: `assets/component-ob-content-page.css` (loaded by
`sections/main-page.liquid`) + `assets/ob-content-nav.js` (scroll-spy). The
file header of the CSS holds the **markup contract** — copy the structure from
the FAQ page (`/pages/veelgestelde-vragen`), don't reinvent it. Values:

- **Opt-in, not for every page:** only a body wrapped in `.ob-content` (i.e.
  one with enough content to earn it) switches `main-page` to the PLP's tinted
  hero (`ob-collection-hero`: breadcrumb, serif title, subheading). The body's
  opening `<p class="ob-content__lead">` is lifted into the hero as the
  subheading. The switch is the exact wrapper class (`class="ob-content"` or
  `class="ob-content …"`) — `ob-content__contact` alone must not trigger it.
- **Short pages (`.ob-page`, everything else incl. contact):** no tint, Dawn's
  narrow `72.6rem` column, but the same breadcrumb and H1 as PLP/FAQ (serif
  600, `3.6rem/3.78rem`, `6rem/6.3rem` ≥990px) and the reading typography
  (body `1.6rem/1.65` `#334155`, serif `2.6rem` h2, Inter 600 h3, accent-ink
  links). The contact card works here too (Klantenservice page).
- **Layout under the hero:** left edge = hero/header edge (`.page-width`).
  `.ob-content` is `96rem` max; `--aside` is a `24rem` sidebar + `88rem`
  column. Answer text is capped at `72ch` either way. Smooth anchor scrolling
  is on under `prefers-reduced-motion: no-preference`.
- **Sidebar nav (`--aside`, ≥990px):** `24rem` column, `6rem` gap, sticky at
  `top: 10rem`, a hairline rail with muted links; the current section
  (`aria-current`, set by the scroll-spy) gets ink text, 600 weight and a
  `#1e9fe6` rail segment. Below 990px, or without `--aside`, the same nav is
  a pill row (`999.9rem`, `rgba(15,23,42,.15)` border, accent hover).
- **Section heading with icon chip:** serif (`--font-heading-family`) 600,
  `2.6rem/1.2`, `-0.01em`, after a `4.4rem` round `#f1f5f9` chip with a 22px
  stroke icon in `#1e9fe6` (paths from `snippets/ob-icon.liquid`; page bodies
  can't `render` snippets, so the SVG is inlined). Sections are `8rem` apart;
  the targeted section's chip pops once (`:target`).
- **Accordion:** native `<details>`, no JS. Summary Inter 600 `1.6rem`, hairline
  `#e2e8f0` rows, border-drawn chevron; body `1.5rem/1.65` `#334155`, links
  accent-ink underlined.
- **Contact card (closing CTA) — owner likes it, reuse it.** `.ob-content__contact`:
  `#f1f5f9` panel, `1.6rem` radius, `3.2rem` padding (`4rem` ≥750px), two
  columns ≥750px (serif question heading + muted sentence | label/value
  `ul.ob-content__contact-list` > `li` > `span.ob-content__contact-label` +
  plain `tel:`/`mailto:` link), then a full-width row with
  `class="button ob-button--cta"` → `/pages/contact`. Markup contract in the
  CSS file header; as a body's first child it drops its top margin.
- **Editing rule:** the CSS/JS are theme files (no `<style>` in bodies), but
  the body is still structured HTML (`<details>`, `<nav>`, ids, inline SVG).
  A real WYSIWYG save (tested 2026-09-30) keeps `details/summary`, `nav`,
  `section`, `aside`, `ul/li/span`, classes, ids and inline SVG; it drops
  `aria-*`. Typing inside the text is fine; restructuring blocks is safer in
  "Show HTML". **The real trap is a stale editor:** after a body is written
  via Admin API, the Admin editor can still show the *old* body from its
  IndexedDB `apollo-caches` (even after a hard reload), and Save then writes
  that old body back. The agent that writes the body clears that cache and
  verifies the editor — see CLAUDE.md, "Page-body writes via API". The hero lifts the body's opening
  `<p class="ob-content__lead">` — if that wrapper is lost the paragraph just
  stays in the body (soft failure), it doesn't break the page.
- **Shop-side:** the page bodies live in the shop, not in git — see
  MIGRATION-TO-LIVE.md (content pages).

## Blog (2026-10-05)

Descriptive, in `assets/component-ob-blog.css`; the file header holds the article body markup contract.

- **Overview:** the PLP's tinted hero with the blog tags as its pill row; cards in 1/2/3 columns
  (750px, 990px), image `16 / 10` cover on `#f1f5f9` with `1.2rem` radius, tag line `1.3rem` muted,
  title Inter 600 `1.8rem`, excerpt `1.5rem` `#334155`. The whole card is the title link.
- **Article:** `.ob-page` breadcrumb and reading typography, one centred `96rem` column for everything (header, hero image,
  running text, splits, footer), text left-aligned, so no stepped edges; title serif 600 `3.2rem` (`4.4rem` from 990px), smaller than a page H1 because post
  titles run long. Image/text splits are two columns from 750px. No date, no author.

## Product-card sale cues (2026-10-01)

Descriptive, in `assets/component-ob-swatches.css`:

- **Reduced colour chip (2026-10-05):** `[data-ob-sale-label]` retains `color-mix(in srgb, var(--ob-accent) 60%, transparent)` as its 0.1rem border. Default uses `--ob-product-photo-surface` (`#f1f5f9`); hover, active and keyboard focus use white. Active adds a 0.1rem inner pseudo-element edge over the photo for an apparent 2px border without changing chip/image geometry. Fine-pointer hover hides that inner edge, keeping the hovered chip's border thin. Existing persistent hover/focus/click selection and all full-price chip styles remain unchanged across shared cards.
- **Ranged badge prefix** (`.ob-sale-badge__prefix`, the translated "tot"): `0.9rem`, `text-transform: none`, against the badge value's `1.1rem` uppercase.
- A sale badge hidden by chip selection needs `.badge--sale[hidden] { display: none }`: Dawn's `.badge` display overrides the `hidden` attribute.

## Cart drawer sale cues (2026-10-25)

Descriptive, in `assets/component-cart-drawer.css` (cart lines and the wishlist cross-sell rows alike):

- **Prices:** current amount `var(--ob-accent)` weight 600; struck-through old amount `rgba(var(--color-foreground), 0.55)` weight 400. The cross-sell's 80%-opacity price row goes to full opacity when it holds a sale, so the accent is not washed out.
- **Photo badge:** the PLP's blue pill scaled down for small packshots: `0.6rem` from top/left, `0.2rem 0.6rem` padding, `1rem` Inter 500, white on `--ob-accent`.
- **Discount code chip** (line-level and cart-level `.discounts__discount`): `#0d80c4` text and tag icon on `color-mix(in srgb, var(--ob-accent) 12%, transparent)`, pill radius, `0.2rem 0.8rem` padding, `1.2rem` 500.

## Where this doesn't apply

- The full `/cart` page's own line-item table/layout (product rows, quantity
  controls, totals block) has **not** been matched to CI beyond the heading/
  button/login fixes above (2026-09-01) — TODO.md's "messy layout, take from
  Holster" item is a separate, larger task, not done by this pass.
- Bolt-reference-matched surfaces (PDP, PLP, footer, announcement bar) have
  their own component CSS files (`component-ob-pdp.css` etc.) with
  measured-to-the-pixel values from the approved Bolt prototype — those
  files are the source of truth for their surfaces; this doc only extracts
  the *reusable cross-component conventions*, not every measured value.

## Collection bottom descriptions (2026-10-25)

The load-more area has no top divider or padding: its count starts 48px below the grid. When bottom copy is present, the load-more wrapper adds 36px of bottom padding (24px below 750px), giving the button more space before the description band. The band has matching `#e2e8f0` hairlines at its top and bottom so it also separates from the footer.

`assets/component-ob-collection-bottom-description.css` keeps editorial copy readable below the grid: a near-white #f8fafc surface, distinct from the white grid and #f1f5f9 footer, with a `#e2e8f0` top hairline and an `88rem` reading width. From 990px, when a vertical filter column exists, the text starts at the product grid's edge with a `27.8rem` inset (23rem sidebar + 4.8rem gutter), matching `component-facets.css`. Below 990px, where the current grid becomes two products per row, the text uses the full page content width even when tablet filters remain visible. Without a sidebar it also uses the normal `.page-width` edge. Body Inter `1.5rem/1.8` in `#334155`; H2 Fraunces 600, `2.4rem/1.3` (`2.2rem` below 750px); inline links underlined `#0d80c4`, ink on hover, visible keyboard outline. Section padding defaults to 48px/64px, scaled to 75% on mobile. This preserves desktop alignment while avoiding a narrow reading column beside the two-card layout.

## Newsletter popup teaser

- The Shopify Forms small teaser uses uppercase Inter/body typography at calc(var(--heading-font-size) * 0.55), weight 600, 1px letter spacing and #0d80c4 text, 5px 14px padding, a 1px solid #38b6ff47 border, and a 70px right inset to clear the compact Trusted Shops badge. Its vertical centre follows --ob-scroll-top-bottom plus half the 44px back-to-top button height. The shadow host sits at z-index 8 so the cart drawer covers the app's otherwise maximum-z-index content (assets/ob-newsletter-popup.js).

## Campaign badges and free-shipping progress (2026-10-25)

- **Campaign red** `--ob-campaign: #d6260c` (base.css): the brand red `#f7391e` darkened until white badge text passes AA (white on `#f7391e` is ~4.0:1). Red keeps its playbook role as the promo accent; blue stays sale, black stays bestseller.
- **Card campaign pill:** the bestseller pill's geometry (`0.5rem 1.3rem 0.6rem`, `1rem`/700 uppercase, 4rem radius) on `--ob-campaign`. Card badge column: Dawn's top-left `.card__badge` as a flex column with `0.6rem` gap, order bestseller → campaign (red) → sale/sold-out (blue); the PDP gallery stack uses the same order.
- **PDP gallery campaign pill:** the `.ob-badge--gallery` treatment on `--ob-campaign`, last in the gallery stack.
- **Free-shipping progress:** truck icon in `--ob-accent`, `1.3rem/1.8rem` body text with the amount at 600; `0.4rem` pill track at 15% accent, accent fill with a 0.3s width transition; reached state in `#0d80c4` at 500.
- **PDP campaign note** (`.ob-campaign-note`): `1.3rem/1.8rem` body font, 500, brand-blue ink `#0d80c4` (red read as an error), `0.8rem` below the price row. The badge itself stays campaign red.
