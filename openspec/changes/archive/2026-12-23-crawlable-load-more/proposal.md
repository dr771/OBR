## Why

The load-more control on collection grids is a `<button>`. Google crawls URLs in `<a href>`, does not click buttons and no longer uses `<link rel="next">`, so no page links to the second and later result pages. Products there get no internal link from their collections.

## What Changes

- On an unfiltered, unsorted collection the load-more control is a link to the collection's next page. A normal click still appends the products in place; opening it in a new tab, or without JavaScript, shows the real next page.
- Filtered, sorted and tag-filtered listings keep a button, so crawlers are not offered facet URLs.
- The busy state no longer relies on `disabled`, which links do not support.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

- `plp-grid-config`: load more also exposes the next page as a crawlable link.

## Impact

- `sections/main-collection-product-grid.liquid`, `assets/ob-plp.js`
- No shop-side configuration.
