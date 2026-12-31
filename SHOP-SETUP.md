# Shop setup the theme depends on

What lives in the live shop (`original-brands-live.myshopify.com`, ID `109574717777`, www.originalbrands.nl) rather than in this repo, and breaks the theme **silently** when it is missing or changed. Nothing travels with a theme push except theme code. When a feature you build depends on something set in the Admin, add a line here when you set it.

DEV (`original-brands-dev.myshopify.com`) has its own, older copy of most of this and is not kept in sync. **DEV holds ~8.9k real, subscribed customer addresses from the Drupal import: never send a campaign or switch on a marketing automation there.**

## Metafield and metaobject definitions

**Akeneo connector's schema** (Nick's; don't create, rename or delete these yourself):

| Definition | Notes |
|---|---|
| Variant `custom.filtercolors`, `custom.colorid`, `custom.sizeid` | storefront `PUBLIC_READ`; colour filter, swatches, media matching |
| Product `custom.itemid`, `custom.genderid`, `custom.activities` (`list.metaobject_reference`), `custom.bestseller`, `custom.materials_maintenance` | `genderid` and `activities` need *Use as a condition in collections* |
| Product `akeneo.shopify_originalbrands_cate__1` | the category (Dutch labels). *Use as a condition in collections* and storefront `PUBLIC_READ` were switched on by us (Nick's OK, 2026-11-06). Recheck both after a connector schema change |
| Product `akeneo.available_erp_sizes` | Maat filter. Storefront `NONE` is fine: Search & Discovery doesn't read through Liquid |
| Metaobjects `filtercolors`, `activities` | `PUBLIC_READ`, display name `label_nl`, `publishable` capability **off** (POST-SYNC-CHECK.md §2, §3) |

**Ours** (Collection definitions the theme reads; all fail open, so a missing one looks fine and is wrong):

| Definition | Read by |
|---|---|
| `custom.breadcrumb_rank` (integer, `PUBLIC_READ`) | PDP breadcrumb fallback and related products; bands in COLLECTIONS.md |
| `custom.brand_tagline` (single line) | homepage featured brands and Merken tiles. Storefront `NONE` is deliberate: Liquid reads any defined metafield |
| `custom.bottom_description` (rich text "Collectie ondertekst", `PUBLIC_READ`) | `ob-collection-bottom-description` below the grid. Source copy in `content/collections/` |
| `custom.campaign_badge`, `campaign_starts_at`, `campaign_ends_at`, `campaign_priority` | campaign badges and the promo bar schedule (DISCOUNTS.md) |

## Search & Discovery

- **Filters, in this order:** Gender (`custom.genderid`, manual value list), Maat (`akeneo.available_erp_sizes`, OR, manual order: numeric incl. ranges, W-sizes, letters, OneSize, kids 104–164), Kleur (`filtercolors`, OR, label `label_nl`, swatch from `image_asset`), Activities (OR, label `label_nl`, *Include visual* off), Merk (vendor), Category (`cate__1`), Producttype, Beschikbaarheid (Availability, last).
- **The Availability filter must exist.** Collection pages force `filter.v.availability=1` only while it does, and the theme hides it from the panel (`plp-hide-sold-out`). Without it, sold-out products come back with no error. Theme setting *Hide sold-out products* is the off switch.
- Settings: filter values with no results **hidden** (otherwise size grid and colour chips render a different, denser list); out-of-stock products in search **Not at all**; search also covers pages and blog posts.
- Multiple colours in Kleur needs two settings: theme setting *Color filter selection* = `Multiple colors`, and Kleur logic = OR in the app.

## Theme settings and templates

Changed in the theme editor only; `config/settings_data.json` is protected (CLAUDE.md, Hard Rules).

- Typography: headings Fraunces, body Inter.
- Cart → *Free-shipping progress*: `70`, countries `BE,NL,LU`. Must match the shipping rate; the theme can't read rates.
- *Hide sold-out products* on; *Color filter selection* `Multiple colors`; *PLP color control style* as approved; footer `brand_image` = the logo.
- Merchant-editable templates: *Show vendor* on in every product grid (`collection`, `search`, `index`, `product` JSON), otherwise cards have no brand line. `show_secondary_image` is set per grid template. PDP USP blocks: never "30 dagen gratis retour" (returns cost €5.95).
- Header: desktop menu type *Dropdown*. Promo bar `announcement_bar_WRGrTQ` is hidden and still holds the three expired demo messages; replace them before showing it (PROMOBAR.md).
- Christmas gifting (DEV): the homepage uses the *OB Hero: kerstgifting* preset of the full-width spotlight section, with the other heroes hidden and the shared brand marquee directly below it. The CTA falls back to Fashion & Lifestyle. The prototype's 22 December order cutoff is draft copy and needs fulfillment confirmation before the campaign goes live.
- Christmas gifting (live, since 2026-12-08): the *OB Hero: kerstgifting* preset sits above the other homepage heroes, *OB Hero: algemeen* is hidden, and the CTA goes to `kerstcollectie`. Its three gift buttons need `cadeaus-onder-50`, `cadeaus-van-50-tot-100` and `cadeaus-van-100-tot-150` (Exclusieve Cadeaus) published to the Online Store. The gift photo ships with the theme as `assets/ob-christmas-gifts.webp`.
- Winter sale (live, scheduled): *OB Hero: seizoenssale* (`sections/ob-sale-hero.liquid`) sits on top of the homepage and starts by itself at its *Start* setting, 2 January 2027 00:00 (the first day Belgium allows solden). Until then the Christmas hero below it shows; a visible sale hero hides every other hero. DEV has no start date, so it shows right away. The photo ships with the theme as `assets/ob-winter-sale.webp`. The discount badge is typed in by hand: check it against the highest discount in `solden` (50% on 2026-12-31, Briko only; the OB team's draft says 70%). There is no end date: after 31 January hide this hero and the Christmas one, and show another.
- **Gift card** `/products/cadeaubon` ("E-Cadeaubon", created by the OB team 2026-12-28): uses the product template `cadeaubon` (`templates/product.cadeaubon.json`), a copy of the default one with "code by email, nothing by post" in place of the delivery promises and the "Bezorging & retour" tab. A layout change to `product.json` has to be repeated there. The code goes out by Shopify's *New gift card* email, to the recipient if the buyer fills in "Ik wil dit als cadeau sturen". Keep expiry off (Settings → Payments): NL requires at least 2 years, Belgium has voted the same.

## Navigation, pages, redirects

- `main-menu` must keep its handle and nesting: it is breadcrumb data and drives the collection hero pills. Each parent's first child is its "Alle …" self-link. Structure in COLLECTIONS.md.
- Footer menus `footer-klantenservice`, `footer-over-ons`, `footer-handige-links` are wired by handle in `sections/footer-group.json`. "E-cadeaubon" in Handige links points at the product, not at a URL.
- Pages `merken` (template `page.merken`) and `favorieten` (template `page.favorieten`); redirect `/apps/wishlist` → `/pages/favorieten`. Content pages use the `ob-content` classes (CI-STYLE-TOKENS.md).
- Blog `inspiratie` and legacy redirects: SEO-REDIRECTS.md.
- The OB team discontinued Sneaker Lab, Hi-Tec and Magnum (2026-12-08). The live catalog had zero products from those vendors at the audit. Leave any remaining products available to sell through. Their legacy brand URLs go to Merken. The Sneaker Lab article was deleted on 2026-12-14 (copy in `content/blog-archive/`) and its URLs go to the blog index.
- Briko has its own published collection at `/collections/briko` and appears on the homepage, in the Merken directory and in the main menu.

## Shipping, checkout, accounts

- Market **België & Nederland** (BE, NL, LU): *Standard* €5.95 below €70, free from €70, 1–4 business days, set in Markets → Shipping. It overrides the general delivery profile, and `deliveryProfiles` doesn't show it (GOTCHAS.md). A market country with no rate makes every product read as sold out.
- The PDP JSON-LD (`ob-product-structured-data`) repeats the Standard rate (€5.95), the return window (30 days) and the return fee (€5.95) as fixed values for Google; threshold and countries come from the free-shipping theme settings. Change the snippet when the rate or the refund policy changes.
- The PDP/cart tax caption shows only for country DE (PAngV). Check it once when a DE market goes live.
- Checkout editor: accent `#0D80C4`, order summary `#F1F5F9` (the API needs Plus).
- New customer accounts: imported Drupal customers sign in with an emailed code.
- **Account menu** `customer-account-main-menu`: Bestellingen, Profiel, Retourneren (→ page `verzending-en-retour`). It feeds the header account popover and the account pages; keep the handle, the theme refers to it.
- Domain at Combell: apex `A 23.227.38.65`, `www CNAME shops.myshopify.com`, **www is primary**. Mail stays Microsoft 365 (MX, SPF, DMARC `p=quarantine`); Shopify's DKIM CNAMEs are in place. Registration expires 06/01/2027.
- **Withdrawal button** (NL law since June 2026): footer menu `footer-klantenservice` has "Koop ongedaan maken" → `/account/orders`; Return and Cancel are on in Customer accounts. The returns page (`verzending-en-retour`, Herroepingsrecht) and the refund policy describe it, with the period ("tot 30 dagen na de levering"): keep both in step with the return rules. Removing the link restarts the legal exposure (withdrawal period grows by 12 months).
- **Return rules** (Settings → Policies → Default rules): 30 days from delivery of the last item, flat return shipping €5.95, weekends extension on, restocking 0%. Cancellation: until the item is fulfilled. No final-sale items. Apply to orders placed after 2026-12-23. Keep in step with the returns page.
- **Refund payout: within 14 days of the withdrawal** (the shop may wait for the items or proof of sending). Stated in four places, keep them in step: page `verzending-en-retour`, page `veelgestelde-vragen`, the refund policy, and article 7 of the terms of service. It is the legal maximum (EU, since June 2014), so don't restore the earlier "within 30 days, aim 14". The 30-day return period is separate and stays. Client informed by email on 2026-12-24 (Carita, Cindy).
- **EU legal guarantee notice** (required from 2026-09-27): page `wettelijke-garantie` (official Commission image, Files `ob-eu-wettelijke-garantie-nl.png`, never crop or recolour), linked from the "Bezorging & retour" tab in `templates/product.json`, and from one line in the Order confirmation email. Link only, no poster in the email (owner decision 2026-12-23: the full image was too much).
- **Customer emails:** logo `Logo_Original_Brands_-_mailings_1.jpg` (width 180) and accent `#0D80C4` (Settings → Notifications → Customize email templates). Four templates carry our code, so keep it when reverting or updating them: *New gift card* and *Gift card receipt* (own Dutch design, copies in `content/emails/`), *Order confirmation* (guarantee line with link above the footer contact line) and *Request received* (`Ontvangen op {{ "now" | date: "%d-%m-%Y om %H:%M" }}.`: the law wants date and time of the withdrawal in the confirmation).

## Apps and tracking

- Shopify Forms newsletter popup (WELCOME27) with its theme app embed on; styled by `assets/ob-newsletter-popup.js`.
- Messaging: abandoned cart and welcome-new-subscribers active. Check it before any customer import.
- The theme publishes wishlist events on the customer-events bus (`wishlist-integration`), but nothing stores them until a GA4 custom pixel forwards them. Team browsers opt out with `?ob_notrack=1`.
- The Trusted Shops badge is still the theme snippet `ob-trustbadge` (display only: no review invites).

## Open after launch

- [ ] **Trusted Shops app:** install, connect the existing account (TSID `XEF6A9A6375D0B95B950D0A48C758ABA3`), set its shop URL to `www.originalbrands.nl`, then remove `{% render 'ob-trustbadge' %}` from `layout/theme.liquid`. Keep the placement `floating-trust-and-scroll-top` specifies.
- [ ] **Search Console 404 report** (`sc-domain:originalbrands.nl`): checked 2026-12-14 (28 redirects) and 2026-12-21 (nothing left with traffic), see SEO-REDIRECTS.md. Next look in late January 2027.
- [ ] **Remove connector apps** no longer needed (Shopify CLI Connector App, ChatGPT MCP App); keep the Claude connector while agents work on the shop.
- [ ] **GA4:** asked Nick on 2026-12-14 who owns the property and for Editor access (Asana task "Google Analytics: who owns the GA4 property"). After that: connect it through the Google & YouTube app with consent, plus a custom pixel for the wishlist events.
- [ ] **Only on request:** the relaunch greeting mail to customers tagged `drupal-import` (neutral salutation, expect bounces).
- [ ] **Technical SEO, audit 2026-12-14** (browser crawl of the sitemap: all collections, pages and articles, plus 46 products). Products are fine: one H1, canonical without the collection path, ProductGroup + BreadcrumbList JSON-LD with brand and GTIN. Filter, sort and search URLs canonicalise correctly. Still open:
  - Done 2026-12-14: SEO titles for 49 collections, the missing meta descriptions and the blog's title/description, listed in `content/collections/seo.md`. Also done: PDP photos get the alt "{title} – {colour}" from the theme (`snippets/ob-media-alt.liquid`), since Akeneo media come without alt; an alt Akeneo or the Admin sets takes precedence. Not written to the media, so a sync can't drop it. Homepage title set in Admin → Online Store → Preferences: "Original Brands – comfortschoenen & sportkleding van topmerken" (before: "Original Brands"; the theme adds no " – Original Brands" suffix because the title already contains the shop name). The homepage has one H1 (the hero heading): Dawn's empty logo H1 is a div since 2026-12-14. `kerstcollectie` has its own SEO description, and the pasted `<meta>`/`<style>` (link colour, table borders) was removed from its collection text, keeping the sentence. `/pages/favorieten` and the empty blog `/blogs/news` carry `seo.hidden` = 1 (noindex, out of the sitemap); a new page that should stay out of Google needs the same metafield. Article `fitflops-6-redenen-…` has 5 reasons: its SEO title now says 5 like the H1, and it got a real meta description instead of a cut-off excerpt; the handle keeps the 6 because changing it would need a redirect.
  - 1,129 of 2,054 active products are fully sold out (Odlo 747) but stay indexable. Which ones are discontinued is Nick's call ("Disable old items"); discontinued ones get archived plus a redirect to their brand or category page.
  - Crawl the storefront from Chrome, not curl: curl gets 429 on collections after a couple of requests.

## Open with Nick

Shop-owner and Akeneo items, state 2026-11-24.

- [ ] **Payments test mode off.** Every order up to #1024 was a test transaction; only Nick's account sees the switch. iDEAL is "not eligible" for the Belgian account, so NL shoppers have cards, Bancontact and wallets.
- [ ] **Location address** is "Maasstraat" without a house number.
- [ ] **Gender in Dutch:** live still has `Women` and `Mannen`. After his re-sync to `Dames`/`Heren`: drop `Women`/`Men`/`Mannen` from `dames`, `heren`, `fitflop-dames`, `fitflop-heren`, update the S&D Gender value list and the mapping in `snippets/ob-facet-value-label.liquid`.
- [ ] **Category typo `Handsschoenen`**: `handschoenen`, `accessoires` and `kleding` match both spellings until it's fixed.
- [ ] **Five Odlo socks typed `Shoe`**: `schoenen` keeps them out with *title does not contain Socks*.
- [x] **Connector sets `inventoryItem.tracked: true` at variant creation:** Nick implemented it 2026-11-13; 0 untracked variants on active products on 2026-11-24. Keep the POST-SYNC-CHECK.md §5 count anyway.
- [x] **Connector `productUpdate` after metafield writes:** Nick said on 2026-10-26 the connector has no option for it and suggested Shopify Flow. Not to be asked again; ours to solve (Flow or the re-save in POST-SYNC-CHECK.md §1).
- [ ] **Photos whose colour code differs from the SKU's** (the PDP falls back to Dawn's gallery): `holster-solace` (NATM, SAM), `holster-coastal` (SI), `lowenweiss-trama-bicolor-slipper` (552-41, 903-988, 955-903), `sweaty-betty-power-6-inch-biker-shorts` (1001).
- [ ] Activity `work` has `label_nl` = `work` (should be `Werk`).
- [ ] **One shipping email per item:** the connector (`OB_AX-SFY_PROD`) creates a separate fulfillment for each order line and notifies the customer each time. Order #1047 (2026-11-29): 6 shipping emails within 5 seconds, all with the same DHL tracking number. 8 of the last 40 shipped orders have more than one fulfillment (2026-12-29). Ask: one fulfillment per parcel with all its lines, so one email. Asked 2026-12-29 (Asana 1221896882446296).
- [ ] **Gift cards and the ERP:** the connector (`OB_AX-SFY_PROD`) also handles gift card orders. Test order #1070 (2026-12-29, since deleted) caused problems in the ERP according to the OB team, and an hour after it the connector corrected the stock of the two amounts bought, €10 and €25, to 0; stock tracking went on at the same moment, so they show as sold out (inventory history in Admin). €50 and €100 were closed the same way by us on 2026-12-31 (tracking on, stock 0), so no gift card can be bought until this is fixed. Needed from Nick: skip only the gift card line (the rest of a mixed order still goes to the ERP), leave gift card stock alone, and test orders paid with a gift card. Afterwards: switch "Track quantity" off again for all four amounts. Until then the team can issue cards by hand (Products → Gift cards), which creates no order. Asked 2026-12-31 (Asana 1221938697136924; OB team's thread: 1221895229846108).
- [ ] **No delivery status from DHL:** 39 of the last 40 shipped orders have no delivery date in Shopify (2026-12-29), though the tracking links are set. The 40th (#1056) was marked delivered by hand, so no status arrives automatically. Not asked yet. The customer's order page therefore never shows "delivered", and the 30-day return window counts from the shipping date plus Shopify's transit buffer.
