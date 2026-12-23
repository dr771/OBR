## Context

`?page=N` already renders a full page with a self-referencing canonical, and robots.txt allows it. Only the link is missing.

## Goals / Non-Goals

**Goals:** a crawlable path through every plain collection, with the shopper's load-more behavior unchanged.

**Non-Goals:** numbered pagination; crawlable facet pages; search results, which use Dawn's pagination.

## Decisions

- **The control itself is the link**, not an extra hidden one: one control, no hidden links, and it works without JavaScript.
- **Button for filtered, sorted and tag states.** robots.txt blocks `sort_by` and two or more filters, but not a single filter plus `page`. The old site had millions of thin facet URLs.
- **`href` is `paginate.next.url`.** Checked on DEV: it carries filter and sort parameters but drops others (`utm_source`, old Drupal facets, `section_id`), so on a plain listing it is the collection URL plus `page`.
- **`aria-busy` guards repeat clicks** on both element types.

## Risks / Trade-offs

- A visitor can land on `?page=2` from Google and see only that page's products. That was already possible.
- Indexing is Google's decision: the link adds a path, not a guarantee.
