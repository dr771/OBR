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
- **Go-live report for Carita:** [Original Brands – Two weeks live](https://claude.ai/artifact/TTKugJ6HRRaJJtifRCjup8)
  (Claude Doc, English, 2026-12-06): results, work done, the two OB actions (iDEAL, abandoned-checkout email),
  next steps. Sent 2026-12-07 as a Google Docs export. The proposal itself waits (owner, 2026-12-06: much later, if
  at all).
- **Report for Carita:** [Original Brands – Report](https://claude.ai/artifact/YX7ZEYsGNrgsbSVoS3X4M2)
  (Claude Doc, English, figures to 2026-12-27): sales, the August Google drop, indexing, SEO and AI answers done
  in-house, plan to May, the monthly search and AI check announced as something we do from January, not as a proposal (owner, 2026-12-28). Call it "report", not "first
  report" (owner, 2026-12-28). Gmail draft "Original Brands: report" waits; the owner exports the doc to Google Docs,
  pastes the link and sends it.
- **"I" or "we" in reports and mails to Carita** (owner, 2026-12-28): "I" for what the owner does or plans, "we" only for
  the team or the business as a whole.
- **Message to Carita on SEO/GEO** (owner, 2026-12-28): we do this work ourselves, no outside agency needed. Access to
  GA4 and Merchant Center is mentioned as already requested from Nick, never as a complaint that it is missing.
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
   - Consent: connect Shopify's cookie banner (NL/BE, enabled on the live shop) to Google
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
- **Shop-side items this covers:** SHOP-SETUP.md "Open after launch" (GA4) and the wishlist events under
  "Apps and tracking".
- The event plan is a data contract that can break silently, so it gets an OpenSpec spec when phase 1 starts
  (altitude rule in CLAUDE.md). Dashboards and report layout are not specced.

## Shopify reporting vs GA4 (checked 2026-12-06)

Shopify's own reports (195 under Analytics → Reports, plus ShopifyQL, readable through the Admin API with
`shopifyqlQuery`) already cover most of phase 1: the session funnel (by device, landing page, referrer), search
(queries, no clicks, no results), Core Web Vitals from real visitors (LCP/INP/CLS by page type and URL),
UTM/channel attribution, and sales by product/variant/vendor, cohorts, returns. Orders and revenue are complete
there; no consent or ad-blocker loss. **GA4 only adds** behaviour inside pages (list → product click → PDP →
add to cart per product, filter use), our own events (wishlist, size guide, popup, sold-out sizes), path
analysis, and Google Ads conversions/audiences. So: Shopify is the source of truth and the base for the
dashboard and monthly report; GA4 scope narrows to per-product behaviour and custom events (plus Ads if OB runs
them). The "Core Web Vitals baseline" line in phase 1 is covered by Shopify's Performance reports.

Data traps found:
- **Session counts are inflated by bots.** 52,472 "human" sessions in 30 days (plus 747,536 flagged as bot),
  mostly direct visits landing on `/search` (29,796) and `/pages/merken` (13,331) with no orders. Cause: crawlers
  following old Drupal URLs: 354 redirects target `/pages/merken`, all `/briko*` URLs target `/search?q=briko`
  (6,608 "briko" searches, 0 clicks). Shopify's funnel conversion rate (0.04%) is meaningless until these are
  excluded; desktop is mostly bots too.
- **Only about half the orders appear in the session funnel:** 29 orders since 24.11, 14 sessions with a
  completed checkout. Cause unclear (cookie consent looked likely, but the GSC check below argues against it).
  Report orders, revenue and AOV, not session conversion.

## Next tasks (from Shopify data, 2026-12-06)

Numbers are since launch (24.11).

- [x] **Abandoned-checkout email: live since 2026-12-07.** Built 2026-12-06 (flow `84026655057`, "Afgebroken
      checkout herstellen", 10 h after the abandoned checkout); Cindy personalised subject and opening (first name,
      cart emoji) and switched on both the checkout and the cart automation on 2026-12-07 (Asana task
      `1221223690660949`). Both end in "Send marketing email", so they only reach shoppers who ticked marketing
      consent (Holster GOTCHAS.md, same setup): low "sent" counts are expected. Next: compare sent and recovered
      orders in the monthly report.
- [x] **Search synonyms: not needed (2026-12-06).** Search & Discovery has retired synonyms ("Shopify Search
      now matches common synonyms on its own"; only product boosts remain). Tested on the storefront: fiflop
      266, fitflops 283, fit flop 273, laarsjes 27, fitflop pantoffel 276 (slippers first), sloffen 38 results.
      Side find for Nick: a product titled "IQ-Comff Tassel Leather enkellaarzen – elegante leren
      enkellaarsjes met kwastdetail, …" (description text in the title field). Title comes from Akeneo, so a
      Shopify edit would be overwritten by the next sync; asked in the unsent Briko draft task for Nick.
- [ ] **Clean report view:** saved exploration excluding landing pages `/search` and `/pages/merken`. Real-ish
      mobile funnel: 1,141 sessions → 45 add to cart → 28 reached checkout → 8 paid.
- [ ] **Weekly KPI snapshot via ShopifyQL** (orders, revenue, AOV, by brand, Welcome27 share, abandoned
      checkouts, search terms): first draft of the monthly report, no GA4 needed.
- [x] **Search Console quick check (2026-12-06).** Access works (domain property `sc-domain:originalbrands.nl`).
      - Organic is **up**, not down: 24.11–05.12 had 241 clicks / 16.5k impressions / avg. position 13.8, vs
        154 / 13.5k / 15.8 in the 12 days before launch. GSC's 241 clicks match Shopify's 257 Google sessions,
        so Shopify does not seem to drop non-consenting visitors from sessions (weakens the consent theory for
        the missing orders, see Open questions).
      - Sitemap `https://www.originalbrands.nl/sitemap.xml` submitted 24.11, read 5.12, Success, 2,141 URLs. An
        old `http://originalbrands.nl/sitemap/sitemap.xml` (2015, "Couldn't fetch") was removed on 2026-12-06.
      - Indexing report (last update 30.11) still shows the old Drupal site: 135k indexed, 5.65M not indexed
        (4.6M "crawled, not indexed", 873k canonical alternates, 129k 404). The 5.94k "Server error (5xx)" are
        old Drupal facet URLs (`/nl/matt/...`, `/valentijn-2025-alle-merken/...`) last crawled 18–20.11, before
        launch: not a Shopify problem, no action. Will shrink as Google recrawls.
      - Old URLs still ranking redirect to the right places (`/nl/mechanix`, `/nl/sweaty-betty-all`,
        `/nl/merken/fitflop`, `/nl/klantenservice`, the hielspoor blog post); `/nl/cr7` (369 impressions) goes
        to `/pages/merken`. Google is swapping in the new URLs (`/collections/fitflop` +762% impressions).
      - Top queries: "original brands" (54 clicks), "original brands fitflop", "mechanix handschoenen"
        (347 impressions, 6 clicks: an opportunity for the Mechanix collection's title/description).
      - [x] **Mechanix SEO done (2026-12-06).** 28 days of mechanix pages: ~2k impressions, avg. position 7.1,
        CTR 1%. Collection SEO fields were empty (title "Mechanix – Original Brands"); set via API to
        title "Mechanix handschoenen | M-Pact & FastFit" and a description naming Original/M-Pact/FastFit/
        ColdWork; verified on the storefront. GSC URL inspection: `/collections/mechanix` was "unknown to
        Google" (listed in `sitemap_collections_1.xml`, just not crawled yet; the old `/nl/mechanix` still
        ranks). Indexing requested. Other new collections may be in the same state: check the main brand
        collections and request indexing (daily quota ~10).
      - [x] **Brand collections SEO done (2026-12-06).** All collections had empty SEO fields (titles were just
        "<Name> – Original Brands"). Brand demand in GSC, 28 days, old + new URLs: FitFlop 11.5k impressions,
        Juicy Couture 3.8k, Odlo 2.6k, Sweaty Betty 2.0k, Mechanix 2.0k, RH+ 626, Holster 492. Set SEO
        title + description (Dutch, built from the top queries) on 17 collections: fitflop, fitflop-slippers,
        -sandalen, -outlet, -pantoffels, -sneakers, -heren, -dames, -enkellaarzen, juicy-couture, odlo,
        sweaty-betty, rh, holster, loewenweiss, nike-swim, pas-de-monaco (+ mechanix earlier). Reindexing
        requested for the 9 with most impressions (fitflop, juicy-couture, fitflop-slippers, -sandalen,
        -outlet, odlo, sweaty-betty, fitflop-pantoffels, -sneakers); quota used for the day.
        Not sold (0 products) but searched: Hi-Tec 1.5k, Magnum 829, Sidi 711 impressions. The "Outdoor &
        Werk" collection named Hi-Tec and Magnum and linked `/collections/hi-tec`: rewritten 2026-12-06 for
        what it holds (58 Mechanix gloves), description + `bottom_description` + SEO. Briko: done, see below.
      - Check in ~2 weeks: CTR of the 18 collections in GSC. Done 2026-12-21, see the review below.
      - Follow-up: full GSC review once the indexing report reflects the new site. Done 2026-12-21, below.
- [x] **Search Console review (2026-12-21).** Data: performance 25.11–20.12, indexing report of 18.12, crawl
      stats of 19.12.
      - **The organic drop happened before the migration, most likely an algorithmic demotion.** Clicks per
        day: May–Jul 2026 125–145, Aug 78, Sep 21, Oct 17, Nov 16, Dec 14. On the old Drupal site the decline
        began on 17–18 Aug, and on **25 Aug** `/nl/fitflop-slippers` fell overnight from position ~6 to ~21
        (impressions 750 → 109 a day; Aug 1–17 vs Sep 1–17: 23.3k → 1.4k). `/nl/fitflop-dames` went 8.1k → 12,
        "fitflop slippers dames" 1,748 → 5. No other URL of ours took the queries over: the whole site moved
        down. Seasonality explains only part (2025: Aug 83 → Sep 62 clicks/day). The timing matches Google's
        **August 2026 spam update** (rolled out 18–21 Aug); Manual actions: none. The old site was built by
        another agency, so Nick cannot say what changed; the likely trigger is the old site itself (millions of
        thin facet URLs: 4.6M "crawled, not indexed"). Since launch the level is flat (415 clicks / 32.7k
        impressions in 26 days; same window 2025: 1,340 / 95.9k). The migration did not cause the loss, but a
        site-wide demotion can stay with the domain until Google re-evaluates it, which takes months.
      - **Most of the new site is not indexed yet.** Sitemap: 227 indexed, 1,912 "Discovered – currently not
        indexed" (in the 1,000-row export: 985 products, 12 collections), 3 crawled-not-indexed, 1 noindex
        (`/collections/frontpage`, now a redirect). The queue shrinks slowly (1,959 on 7.12 → 1,912 on 15.12).
        Crawl volume fell from 10–30k/day (old site) to ~1.1–2.5k/day after launch, and much of it goes to
        `?variant=`, `section_id` and old Drupal facet URLs that now land on Shopify with their query strings
        (`/collections/fitflop-dames?color%5B0%5D=goud&…`, 200 + canonical). Not indexed among collections:
        `slippers`, `dames`, `laarzen`, `ballerinas`, `comfort-footwear`, `truien`, `fashion-lifestyle`,
        `kerstcollectie`, the gift collections. `briko` is indexed. "Request indexing" for
        `/collections/slippers` was tried from the UI on 2026-12-21; the dialog closed without confirmation.
      - Collections since launch (clicks / impressions / CTR / position): fitflop 15 / 3,072 / 0.5% / 9.0,
        fitflop-slippers 4 / 3,180 / 0.13% / 10.2, juicy-couture 8 / 2,009 / 0.4% / 13.8, fitflop-pantoffels
        17 / 1,216 / 1.4% / 9.7, fitflop-outlet 10 / 1,029 / 1.0% / 9.9, mechanix 5 / 343 / 1.5% / 8.4 (query
        "mechanix handschoenen" now position 4.9, baseline 7.1). Positions ~9–14 explain the low CTR: page two
        of Google gets almost no clicks, titles are not the lever there.
      - Old URLs still collect impressions and redirect: `/nl/mechanix` 1,203, `/nl/sweaty-betty-all` 942,
        `/nl/sanita` 671, `/nl/cr7` 655. 404 recheck (470 old paths with impressions since launch): 327 answer
        301, 140 answer 404 with 2 clicks and 192 impressions in total, all multi-brand facets, retired brands
        and `/nl/article/<id>`. No new redirects needed.
- [x] **Load more is a crawlable link (2026-12-23).** The control was a `<button>`, so Google had no link path to
      collection pages 2 and up. Unfiltered collections now link `?page=N`; filtered and sorted ones keep the
      button so no facet URLs are offered (`plp-grid-config`). Effect to look for: fewer "Discovered – currently
      not indexed" products in the next review.
- [x] **The in-stock redirect does no harm (checked 2026-12-28).** `theme.liquid` sends every collection by JavaScript to
      `?filter.v.availability=1`, whose canonical is the plain URL. `/collections/fitflop` was crawled on 2026-12-27 and
      Google selected that plain URL as canonical. `/collections/slippers` was "Discovered", so never crawled: the
      redirect cannot be why it is missing. Its live test passed, with the plain canonical and the products rendered.
      Leave the redirect as it is.
- [x] **Search Console check (2026-12-28).** Indexing report of 25.12, performance 25.11–27.12.
      - Google's mail of 27.12 ("Indexed, though blocked by robots.txt") concerns two old URLs, `/nl/user/login` and
        `/nl/user/register`. They redirect to `/account/…`, which Shopify blocks for crawlers. Harmless, no action.
      - Sitemap: 274 indexed (227 on 18.12), 1,812 discovered but not indexed (1,912). Indexing requested and confirmed for
        `slippers`, `dames`, `laarzen`, `ballerinas`, `comfort-footwear`, `fashion-lifestyle`, `truien`. Still queued and
        left out as seasonal or minor: the gift collections, `kerstcollectie`, `irasuto-studios`, `merken`. Check
        mid-January.
      - Traffic: 504 clicks / 40.3k impressions. Clicks flat (77 in 14–20.12, 89 in 21–27.12), average position 14 in the
        first week → 10 in the last. 14–27.12: fitflop 7.4, fitflop-pantoffels 6.9, fitflop-dames 5.8, fitflop-slippers
        9.4 (2,463 impressions, 3 clicks), juicy-couture 13.8, fitflop-sandalen 20.3.
      - All known pages: indexed rose from about 90k at launch to 306k and has been flat since mid-December. The visible examples
        mix new product pages with old `/nl/artikel/…` URLs; cause not established. Look again in January.
- [x] **AI answers: first real figures (2026-12-28).** Search Console has a "Generative AI features" report (Performance →
      Open report; AI Overviews + AI Mode, part of the Web totals). 25.11–26.12: 89 clicks, 1.62k impressions, CTR 5.5%, i.e.
      18% of the 491 web clicks. About half the clicks go to two blog articles (`hielspoor`, `6-redenen`, old and new
      URLs together), so advice articles are the lever for AI answers. Three months: 226 clicks / 4.36k impressions.
      ChatGPT: 23 sessions 24.11–27.12. Read both monthly.
- [x] **Two FitFlop articles rewritten from search data (2026-12-28).** `hielspoor` and `6-redenen` (about half of the AI
      clicks). Handles unchanged; new title, text, summary, SEO title and description. Indexing requested and confirmed.
      - Why: the old texts promised next-working-day delivery (the shop says 1–4 working days) and claimed relief of heel, back and knee
        pain, faster recovery and slimmer legs. The Microwobbleboard infographic carried the same claims in the image,
        so it is out too. The quoted customer reviews are out for good: they
        come from the old site and nobody can name a source.
      - Rules for health topics: what the sole does, with "kan" and "volgens FitFlop"; no cure or pain-relief promise, also not as
        "voor veel mensen", which is a factual claim we cannot prove. Medical facts from Thuisarts.nl, with a link.
      - Topics come from Search Console queries. The heel-pain queries 14–27.12: "hielspoor slippers met goede steun dames"
        9.3, "pantoffels hielspoor dames" 6.2, "orthopedische slippers hielspoor" 9.5.
      - Way of working (owner, 2026-12-28): we choose the topic and write the draft, the OB team corrects facts and style.
      - Publish date set to 2026-12-28: Shopify's article JSON-LD outputs the publish date as `dateModified`, so Google
        read 2018 and 2020. After rewriting a post, set its publish date to the day of the rewrite.
      - OB team's review (Cindy, 2026-12-29): own text for "Thuis passen" in the heel-pain article, live. `6-redenen` unchanged.
      - Customer service gets almost no FitFlop questions, so topics for the next articles come from Search Console only.
        What customers do ask: when the parcel arrives, and returns. One likely cause is in SHOP-SETUP.md, "Open with Nick"
        (one shipping email per item).
      - Texts in `content/blog/`, old versions in `content/blog-archive/`.
- [x] **Briko collection (2026-12-06).** Smart collection `briko` (`701265248593`): vendor Briko + in stock,
      29 products, SEO title/description, `breadcrumb_rank` 40, tagline "Sportbrillen & helmen", published to
      the Online Store. The 26 `/briko*` redirects (`/briko`, `/briko-fietshelmen`, `/merken/briko`,
      `/over-briko`, … each also under `/nl/`) now go to `/collections/briko` instead of `/search?q=briko`.
      Also added everywhere the other brands are listed: main menu under Merken (before FitFlop), Merken page
      (chip + tile; tile photo = collection image, a Ventus helmet packshot, until OB sends a campaign photo),
      homepage marquee and "Uitgelichte merken" (12 cards, two full rows). Logo `assets/ob-logo-briko.png`
      from briko.com (source in the 2026-09-11 logo-sources.json), scale 0.76 by the snippet's formula. The
      live `index.json`/`page.merken.json` had team edits (Mechanix, RH+ blocks, order): taken over first.
      Open: request indexing in GSC (quota used today). Side find for Nick: "Odlo Stardust 2 Lenses" has
      vendor Briko. Side find: the FAQ (`veelgestelde-vragen`, Betalen) lists iDEAL, which checkout lacks.
- [ ] **Catch-all redirects:** review the 354 redirects to `/pages/merken` (likely soft 404s for Google). See
      SEO-REDIRECTS.md.
- [ ] **Search Console API for reporting.** Wanted now (owner, 2026-12-21): UI exports cost an agent many
      steps per report. Create a service account and have **Nick** add it as a user on the property
      `sc-domain:originalbrands.nl`: our account is not an owner and cannot add users. Read it with a small
      script in this repo rather than a community MCP server, so no third-party code holds the key. Then fetch performance data (pages,
      queries, position) via `searchanalytics.query`, and read Sitemaps and URL Inspection read-only. This
      becomes the GSC source for the dashboard and the monthly report, as ShopifyQL is for Shopify. "Request
      indexing" stays manual in the GSC UI (~10 a day): the Google Indexing API is only allowed for job
      postings and livestreams, not for collection pages.
- [x] **Mobile checkout test (2026-12-06).** Cart on mobile is fine (free-shipping progress "Nog €6,00",
      Shop Pay / PayPal / Google Pay express buttons). **iDEAL is missing:** checkout for Nederland offers
      only Creditcard and PayPal; Belgium shows Bancontact, Creditcard, PayPal. Shopify Payments has cards +
      Apple Pay, Bancontact, Google Pay, Maestro. Matches the data: NL 22 sessions reached checkout → 6 paid
      (27%), BE 16 → 7 (44%). iDEAL is Nick's (payments are his; SHOP-SETUP.md "Open with Nick" says Shopify Payments marks it "not eligible" for the Belgian account). Nick asked Cindy
      on 24.11 in the Asana GO LIVE task what's left for iDEAL, no reply; a data-based comment is drafted
      there (2026-12-06, not sent, the owner sends it). The "large empty
      block" on the mobile cart page was a false alarm: a full-page screenshot without scrolling leaves the
      footer's `scroll-trigger` content invisible (GOTCHAS.md, Browser). Rechecked scrolled: footer renders.
- [x] **FitFlop top PDP reviewed (2026-12-06).** `fitflop-platfforms-wedge-toe-post-sandals` works (opens on
      an in-stock variant, sold-out colours marked). Likely reasons for 0 orders: summer sandal in December;
      3 of 8 colours fully sold out; sale price €64 sits €6 under the €70 free-shipping line (+€5.95
      shipping); Welcome27 only applies to full-price items (`volle-prijs`). No theme fix needed.
- Leave the newsletter popup alone for now: Welcome27 is on 13 of 29 orders (45%). Change it only with a test.
- Core Web Vitals numbers: read the Performance reports in Admin; the `web_performance` ShopifyQL metric
  names were not found on two tries.

## Search & AI direction (2026-12-21)

Input: SEJ "20 SEO & AI Search Experts' Advice For 2027" (Shelley Walsh, Dec 2026), read against OB's own data.

- **AI referrals are small; baseline.** 24.11–21.12, Shopify sessions: `utm_source=chatgpt.com` 19, against
  Google 531 and Facebook 601 (`referrer_name`) and Shopify Email 1,272 (`utm_source`). No Perplexity, Gemini or
  Copilot rows. ChatGPT tags its links with `utm_source`, so it shows there, not under the referrer. Re-run monthly:
  `FROM sessions SHOW sessions GROUP BY utm_source SINCE … UNTIL today`.
- **Order of work stays foundations first:** indexing (1,912 product pages queued), the Channable → Merchant
  Center feed, the sold-out cleanup. AI answers follow Google's trust in a site, and the feed is where Google
  Shopping and its AI shopping answers read price and stock from.
- **Facts check once the feed is visible:** price, sale price, availability and GTIN must match on the PDP, in the
  `ob-product-structured-data` JSON-LD and in the feed. The 1,129 products sold out in every size are the likely
  mismatch.
- **Monthly AI check** (announced in the report, from January 2027): the same 5 buyer prompts in ChatGPT and Google's AI
  answers; record named yes/no, linked yes/no, facts right. Report it next to orders and Google clicks, never as a
  KPI of its own: being cited is not being recommended.
- **Not doing:** llms.txt, WebMCP or other agent endpoints, paid AI-visibility trackers. Measured in the article:
  agent files got under 1% of verified crawler requests, WebMCP 0 calls in ~3,500 page loads. If agentic checkout
  comes up, check first what Shopify offers at platform level before building anything.

## Open questions

- [ ] Any custom pixel on the live shop? The Google app is not installed (2026-12-05); check Settings →
      Customer events before building.
- [ ] Who at OB is the marketing contact for monthly priorities and the report?
- [ ] **Does Nick's Channable feed OB into Google Merchant Center, with the new URLs?** Channable is installed on
      the live shop and run by Nick (owner, 2026-12-21); it reads through the API, no sales channel, and Search
      Console has no associated services. So no Google & YouTube app in parallel (double feeds). Asked Nick
      whether it feeds Merchant Center, whether the links are the new Shopify URLs, which products are
      disapproved, and for read access (Asana task 1221726021162515, 2026-12-21). The feed is the
      strongest lever for the 1,912 product pages Google has found but not indexed. For Holster a third party
      runs Google; paid campaigns stay with whoever runs Ads.
- [x] Search Console access for the live domain: yes, domain property `sc-domain:originalbrands.nl` (2026-12-06).
- [ ] Is traffic high enough for real A/B tests? Decide after the baseline phase.
- [ ] Does Shopify Analytics drop sessions of visitors who decline the cookie banner? Half the orders are
      missing from the session funnel (see above). GSC clicks matching Shopify's Google sessions suggest no;
      then the gap has another cause (checkout sessions not linked to the storefront session?).

## Live-shop facts (2026-12-05)

Live since 2026-11-24 on `www.originalbrands.nl`; 28 orders 2026-11-24 to 2026-12-05. Installed apps include
Flow, Forms, Search & Discovery, Messaging, Channable, Trusted Shops, Akeneo PIM App; **no Google & YouTube
app**, so GA4 is not connected through Google's app. Custom pixels (Settings → Customer events) not yet checked.
Repo docs were brought up to the launch state on 2026-12-05.
