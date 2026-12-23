=== IMPORTANT (SEO): check how Google handles the in-stock redirect on collections
Every collection redirects by JavaScript to ?filter.v.availability=1 (hides sold-out products), but that page's canonical
points back to the plain URL: conflicting signals for Google, possibly one reason collections are not indexed. Not proven.
Next step: in Search Console, inspect /collections/fitflop (indexed) and /collections/slippers (not indexed on 2026-12-21):
Google-selected canonical + live test. Change nothing before that. Details: WEB-CONVERSION.md, "Check how Google handles
the in-stock redirect".
============

=== 2027-01-04: send Carita the first-month report (calendar reminder set)
Gmail draft "OB first month live report": refresh the December sales in the Claude Doc, export it to Google Docs,
paste the link, send. Details: WEB-CONVERSION.md, "First-month report for Carita".
============

seems to work: click on search if scrolled! - saw in bravo tough



BUG - warum https://original-brands-dev.myshopify.com/products/fitflop-lulu-leather-toepost?variant=45841872846957 is NOT under blue in filter??
-- es ist, aber zeigt another blue...

===
FEAT - redirects URL's from ob.nl 
- wait for full catalog
============

=== POPUP!
Schrijf je nu in op onze nieuwsbrief en ontvang 10% korting op jouw eerste bestelling.

============
Crawl: stopped for good. Only FitFlop product URLs map to products (532 of 587 match exactly); other brands' product URLs go to the brand collection, and the old SEO titles are not captured.
=============
 
Redesign-/UX-Audit-Anleitung - used by codex

===
Ein offener Punkt für dich (20 Sekunden): sections/ob-home-brands.liquid und assets/component-ob-home-brands.css liegen noch auf dem Live-Theme. Der Shopify-Connector verweigert themeFilesDelete auf einem Live-Theme, und theme push --only löscht grundsätzlich keine Remote-Dateien. Ein voller theme push würde sie löschen — aber auch jedes templates/*.json aus einer womöglich veralteten lokalen Kopie überschreiben, also genau der cdc6c7c-Unfall. Lösch sie unter Admin → Themes → Edit code. Bis dahin sind sie wirkungslos: nichts rendert oder verlinkt sie.
