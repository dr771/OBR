## Context

`?page=N` already renders a full page with a self-referencing canonical, and robots.txt allows it. Only the link is missing.

## Goals / Non-Goals

**Goals:** a crawlable path through every plain collection, with the shopper's load-more behavior unchanged.

**Non-Goals:** numbered pagination; crawlable facet pages; search results, which use Dawn's pagination.

## Decisions

- **The control itself is the link**, not an extra hidden one: one control, no hidden links, and it works without JavaScript.
- **Button for filtered, sorted and tag states.** robots.txt blocks `sort_by` and two or more filters, but not a single filter plus `page`. The old site had millions of thin facet URLs.
- **The forced in-stock filter does not count as a filter.** On live, `theme.liquid` redirects every collection to `?filter.v.availability=1` (`plp-hide-sold-out`), so treating it as a facet would remove the link for every shopper and for Google's rendered page. DEV has no Availability filter and does not show this.
- **`href` is built from `collection.url` and the page number**, so it never carries that forced filter. `data-ob-next-url` keeps `paginate.next.url`, so appended pages stay in stock only; a next page opened in a new tab gets the filter from the same redirect.
- **`aria-busy` guards repeat clicks** on both element types.

## Risks / Trade-offs

- A visitor can land on `?page=2` from Google and see only that page's products. That was already possible.
- Indexing is Google's decision: the link adds a path, not a guarantee.
