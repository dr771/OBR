# Web & Conversion (Original Brands)

Owner initiative, started 2026-12-05: Dimitri widens his role for Original Brands from building the theme to
**web & conversion lead**. That means measurement, consent, conversion work and setting the order of web work
from data. This file is the working context for that, readable from either machine. Prices and hours live only here,
not in the proposal doc (owner decision 2026-12-05: the doc for Carita shows scope, no prices or hours).

## Proposal to Carita

- **Doc:** [Original Brands – Web & Conversion: proposal](https://claude.ai/artifact/EwwuMqGAGeZjEH3DZ3FdwX)
  (Claude Doc, English, written for Carita; scope only, no prices or hours). Read it with the Claude Docs tools
  (`read` on project `70f2cd1a-04a0-4f86-90ce-ec634a085bba`), never by web fetch.
- **Status (2026-12-05):** drafted, not yet sent to Carita. Update this line when it is sent, agreed or changed.
- Origin: the owner compared OB's needs with a job ad for a "web lead" role: roadmap, customer journeys and conversion
  through data and A/B tests, technical SEO, performance, GA4/GTM tracking, consent. For OB nobody owns these yet.

## Pricing and effort (internal)

Rate: €60/h, as on the monthly Carita/R.A.S.E. invoices. Monthly conversion budget: 10 h = €600, separate from
regular build work and Asana requests, cancellable monthly, decided after phase 1.

| Phase 1 deliverable | Hours |
| --- | --- |
| Consent check (Consent Mode v2) | 2 |
| GA4 e-commerce tracking | 5 |
| Wishlist events into GA4 | 2 |
| Search Console + 404 watch | 3 |
| Dashboard | 3 |
| Core Web Vitals baseline | 1 |
| **Total, fixed price** | **16 h = €960** |

## Role split

| Area | Owner |
| --- | --- |
| Tracking, consent setup, dashboards, monthly report | Dimitri |
| Conversion fixes, tests, technical SEO, site speed | Dimitri |
| Web roadmap (order of work from data + Asana requests) | Dimitri, agreed with OB marketing |
| Campaigns, content, discounts, newsletter sends | OB marketing |
| Akeneo data, Google account + GA4 property, payments, legal entity | Nick |

## Phases

1. **Measurement package**, fixed scope. Starts when Nick has created the GA4 property.
   - Consent: connect Shopify's cookie banner (NL/BE, enabled on pre-live, see MIGRATION-PLAN.md) to Google
     Consent Mode v2.
   - GA4 e-commerce: view_item_list, select_item, view_item, add_to_cart, begin_checkout, purchase, plus search
     and filter use. Verify with test orders.
   - Wishlist events into GA4 (see below).
   - Search Console + 404 watch for old Drupal URLs (redirect state: SEO-REDIRECTS.md).
   - Dashboard: visits, conversion rate, revenue, funnel, mobile vs desktop, top brands.
   - Core Web Vitals baseline: home, collection, product page, mobile + desktop.
2. **Baseline and funnel** (weeks 3–8): 4–6 weeks of clean data, then name the three biggest drop-offs with
   numbers (sold-out sizes, filters with no results, searches that find nothing).
3. **Fixes and tests** (from month 3): fix the biggest leaks first. A/B test only where traffic gives an answer
   within weeks; otherwise compare before and after. Candidates are features that already exist, tuned with
   data: newsletter popup (app, teaser styled in `assets/ob-newsletter-popup.js`; idea: show the discount only
   after signup, raised by Melissa, see MIXED-SHOPS-PLAYBOOK.md), free-shipping threshold in the cart
   (DISCOUNTS.md), size guide on the PDP (`pdp-size-guide-trigger`).
4. **Retention**: abandoned-cart emails, wishlist emails (price drop, back in stock).
5. **Roadmap**: monthly prioritised list from data + Asana, agreed with OB marketing. Each month ends with a
   one-page report attached to the invoice. If it works for OB, use the same approach for Holster later.

## Technical starting points

- **Tracking route:** GA4 through a Shopify **custom pixel** (Settings → Customer events) or Google's own app,
  not GTM in `theme.liquid`: theme scripts do not run in Shopify checkout, so purchase events would be lost.
  The pixel must respect the Customer Privacy API consent state.
- **Wishlist events already published** by the theme (`obWishlistTrack` in `assets/ob-wishlist-store.js`):
  `add_to_wishlist`, `remove_from_wishlist`, `wishlist_variant_change`, `wishlist_add_to_cart`,
  `wishlist_view`; fields in the `wishlist-integration` spec. Nothing stores them yet. Team browsers opt out
  with `?ob_notrack=1`. Cart lines from the wishlist carry `properties[_wishlist]`, visible in orders without GA4.
- **Launch checklist items this covers:** MIGRATION-TO-LIVE.md "Store the wishlist analytics events" and
  "Analytics / consent banner / newsletter wired up".
- The event plan is a data contract that can break silently, so it gets an OpenSpec spec when phase 1 starts
  (altitude rule in CLAUDE.md). Dashboards and report layout are not specced.

## Open questions

- [ ] Any custom pixel on the live shop? The Google app is not installed (2026-12-05); check Settings →
      Customer events before building.
- [ ] Who at OB is the marketing contact for monthly priorities and the report?
- [ ] Search Console access for the live domain: already shared with Dimitri?
- [ ] Is traffic high enough for real A/B tests? Decide after the baseline phase.

## Live-shop facts (2026-12-05)

Live since 2026-11-24 on `www.originalbrands.nl`; 28 orders 2026-11-24 to 2026-12-05. Installed apps include
Flow, Forms, Search & Discovery, Messaging, Channable, Trusted Shops, Akeneo PIM App; **no Google & YouTube
app**, so GA4 is not connected through Google's app. Custom pixels (Settings → Customer events) not yet checked.
Repo docs were brought up to the launch state on 2026-12-05.
