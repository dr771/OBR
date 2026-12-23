## MODIFIED Requirements

### Requirement: Load more appends the next native result page
When another result page exists, the grid SHALL expose a “Toon meer” control that fetches the next Shopify section page, appends its product cards in order without replacing existing cards or moving the shopper's scroll position, updates the shown/total count, and advances to the following page until exhausted.

#### Scenario: Shopper loads another page
- **WHEN** the shopper activates “Toon meer” while a next page exists
- **THEN** the control becomes busy and ignores further activation, the next page's cards append after the existing cards, and the next-page control/count are refreshed

#### Scenario: Shopper reaches the last page
- **WHEN** the appended section response has no subsequent page
- **THEN** the load-more control is removed and every loaded card remains in the grid

#### Scenario: Load-more request fails
- **WHEN** the section request fails or does not return a usable product grid
- **THEN** existing cards remain unchanged and the control becomes operable again with its original label

#### Scenario: Facet or sort replaces the grid after products were appended
- **WHEN** a shopper changes a facet or sort after using load more
- **THEN** Dawn replaces the grid with the first page of the new state and its matching fresh load-more control

## ADDED Requirements

### Requirement: The next result page is reachable through a link
On a collection listing without active filters, an explicit sort or tags, the load-more control SHALL be a link whose `href` is the collection's own URL with only the next `page` number. The in-stock filter that `plp-hide-sold-out` forces on every collection SHALL NOT count as an active filter here and SHALL NOT appear in the `href`. On filtered, sorted or tag-filtered listings the control SHALL NOT carry an `href`, so facet URLs are not offered to crawlers. This SHALL hold for the served HTML and for controls refreshed after an append or a facet update.

#### Scenario: Crawler reads a collection
- **WHEN** a crawler fetches a collection with more products than one page, without running JavaScript
- **THEN** the HTML contains a link to the next page, and following these links reaches every result page

#### Scenario: In-stock filter forced by the theme
- **WHEN** the collection page has redirected to its in-stock listing and the shopper chose no filter, sort or tag
- **THEN** the control is a link to the plain next page, and a normal click appends in-stock products only

#### Scenario: Shopper opens the control in a new tab
- **WHEN** the shopper activates the link with a modifier key or middle click
- **THEN** the browser opens the full next page and the current grid stays unchanged

#### Scenario: Filtered or sorted listing
- **WHEN** a filter, an explicit sort or a tag is active and another result page exists
- **THEN** the control appends products as usual but is not a link
