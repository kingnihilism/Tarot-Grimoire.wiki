# Search and Filtering

[← Back to Home](Home)

Marcy’s Deck Grimoire includes several search, filtering, sorting, and navigation systems.

These tools help users locate cards, review saved readings, identify recurring cards, and narrow large collections of data without leaving the browser.

The main systems are:

* Card Lookup
* Deck filtering
* Keyword search
* Pull History search
* Pull History deck filtering
* Tag filtering
* Sorting
* Pagination
* Card History Search

## System Overview

| Feature             | Searches or Filters                         |
| ------------------- | ------------------------------------------- |
| Card Lookup         | Card reference data across all five decks   |
| Deck Filter         | Limits Card Lookup or Pull History by deck  |
| Keyword Search      | Matches AGR and Kimbition thematic keywords |
| Pull History Search | Searches saved spreads and their contents   |
| Tag Filter          | Limits saved spreads by category            |
| Sort Control        | Changes Pull History order                  |
| Pagination          | Divides filtered history into pages         |
| Card History Search | Finds every saved appearance of one card    |

These controls are designed to work together rather than as isolated features.

## Card Lookup

Card Lookup searches the full normalized card collection.

The interface contains:

* A free-text search field
* An All Decks option
* One filter for each deck
* A dynamically generated result list
* An empty state when no records match

The search field calls:

```js
filterLookup()
```

whenever the user types.

## Searchable Decks

Card Lookup supports:

| Filter                 | Internal Value |
| ---------------------- | -------------- |
| All Decks              | `all`          |
| Sailor Moon Tarot      | `sailor`       |
| Erotic Tarot           | `erotic`       |
| African Goddess Rising | `agr`          |
| Kimbition Oracle       | `kimbition`    |
| Heaven & Hell Oracle   | `hh`           |

When All Decks is active, the function searches the complete `ALL_CARDS` collection.

When a specific deck is selected, it first reduces the collection to matching records.

Conceptually:

```js
let cards =
  lookupFilter === "all"
    ? ALL_CARDS
    : ALL_CARDS.filter(card =>
        card.deck === lookupFilter
      );
```

## Search Normalization

The search query is converted to lowercase before comparison.

```js
const query = document
  .getElementById("lookupSearch")
  .value
  .toLowerCase();
```

Searchable card fields are also converted to lowercase.

This makes matching case-insensitive.

For example, these queries are treated the same:

```text
The Moon
the moon
THE MOON
```

## Searchable Card Fields

Card Lookup can search several properties depending on the selected card model.

```js
card.name
card.altName
card.demon
card.demonTheme
card.meaning
card.shadow
card.embodiment
card.lesson
card.keywords
```

Because not every deck uses every field, the function checks whether each optional property exists before searching it.

## Search Behavior by Deck

### Sailor Moon Tarot

Search can match:

* Displayed card name
* Standard tarot name
* Upright meaning
* Reversed meaning when supported by the current implementation

Examples:

```text
Crescent
Ace of Cups
intuition
conflict
```

### Erotic Tarot

Search can match:

* Displayed card name
* Standard tarot name
* Upright meaning
* Reversed meaning when supported
* Renamed Major Arcana titles

Examples:

```text
Shells
Judgement
The Awakening
desire
```

### African Goddess Rising

Search can match:

* Goddess or card name
* Temple label
* Main meaning
* Shadow expression
* Embodiment prompt
* Keywords

Examples:

```text
Yemaya
water
healing
shadow
protection
```

### Kimbition Oracle

Search can match:

* Card or archetype name
* Main meaning
* Shadow expression
* Lesson
* Keywords

Examples:

```text
trust
desire
power
control
vulnerability
```

### Heaven & Hell Oracle

Search can match:

* Angel name
* Demon name
* Angel theme
* Demon theme
* Main meaning
* Alternate card label

Examples:

```text
Vehuiah
demon name
protection
distortion
```

## Keyword Search

African Goddess Rising and Kimbition cards contain keyword arrays.

Example:

```js
keywords: [
  "water",
  "healing",
  "intuition",
  "protection"
]
```

Card Lookup checks each keyword individually.

```js
card.keywords.some(keyword =>
  keyword.toLowerCase().includes(query)
)
```

This allows cards to appear even when the search term is not part of the card’s title.

For example:

```text
Search: water
Result: cards whose keyword arrays include water
```

## Visible Keyword Matches

Version 11 displays matching keywords beneath relevant AGR and Kimbition results.

This helps users understand why a result appeared.

A result may show:

```text
Yemaya
Matching keywords: water · motherhood · protection
```

This is useful because thematic matching is less obvious than a direct card-name match.

## Partial Matching

The search uses:

```js
includes(query)
```

This supports partial matches.

Examples:

```text
heal
```

may match:

```text
healing
healer
emotional healing
```

Similarly:

```text
moon
```

may match:

```text
The Moon
Moon-related alternate names
Meanings containing moon
```

## Search Result Limit

Card Lookup limits rendered results to the first 60 matches.

Conceptually:

```js
cards.slice(0, 60)
```

This prevents the interface from rendering the entire reference collection at once when a broad search or All Decks view is active.

The current interface does not paginate Card Lookup results.

## Card Lookup Result Structure

Each result can display:

* Deck icon
* Card name
* Favorite marker
* Alternate name
* Angel and demon pair
* Matching theme
* Deck name
* Matching keywords
* Arrow indicating that the row is clickable

Selecting a result opens the reusable card modal.

## Empty Card Lookup State

When no cards match, the application displays an empty state rather than leaving a blank area.

Example:

```text
No cards found
```

This confirms that the search completed successfully but returned no matches.

## Changing the Deck Filter

Deck filter controls use:

```js
toggleFilter(element, filter)
```

The function:

1. Updates the selected deck value
2. Removes the active class from the previous control
3. Adds the active class to the selected control
4. Runs Card Lookup again

The current text query remains in place, allowing users to compare the same search across multiple decks.

Example:

```text
Search: shadow
All Decks → AGR → Kimbition
```

## Combined Card Search and Deck Filtering

The card query and deck filter are applied together.

Conceptually:

```text
Full card collection
        ↓
Apply selected deck
        ↓
Apply text query
        ↓
Render matching records
```

This means selecting AGR and searching `water` returns only AGR cards associated with water.

## Pull History Search

Pull History includes a separate free-text search field.

It searches saved spreads rather than reference card data.

The field calls:

```js
renderPullLog()
```

whenever the query changes.

The page also resets to page 1.

```js
currentPage = 1;
renderPullLog();
```

## Searchable Pull History Content

Pull History search can inspect:

* Spread name
* Overall question
* Date
* Card name
* Card position
* Card-level notes
* Deck
* Tags
* Overall synthesis
* Section names

This allows users to search by either the identity of a reading or its contents.

## Pull History Search Examples

### Search by Spread Name

```text
Career Check-In
```

### Search by Question

```text
What should I know about graduation?
```

### Search by Card

```text
The Tower
```

### Search by Position

```text
Outcome
```

### Search by Notes

```text
delayed but still moving
```

### Search by Synthesis

```text
building a stable foundation
```

### Search by Section

```text
Personality
```

## Pull History Deck Filter

Pull History has deck controls separate from Card Lookup.

Available values include:

```text
all
sailor
erotic
agr
kimbition
hh
```

A spread matches a deck filter when at least one card in that spread belongs to the selected deck.

Example:

A mixed spread containing Sailor Moon, AGR, and Heaven & Hell cards can appear under all three of those deck filters.

The filter does not require every card in the spread to come from the chosen deck.

## Applying a Pull History Deck Filter

The interface calls:

```js
filterLog(element, filter)
```

The function:

1. Updates the active history deck filter
2. Changes the active filter control
3. Resets pagination to page 1
4. Re-renders Pull History

## Tag Filtering

The application supports 19 tags.

| Tag       | Internal Value |
| --------- | -------------- |
| Love      | `love`         |
| Shadow    | `shadow`       |
| Career    | `career`       |
| Spirit    | `spirit`       |
| Body      | `body`         |
| Ancestors | `ancestors`    |
| Timing    | `timing`       |
| General   | `general`      |
| Fun       | `fun`          |
| Social    | `social`       |
| Travel    | `travel`       |
| Fantasy   | `fantasy`      |
| Erotic    | `erotic`       |
| Grief     | `grief`        |
| Money     | `money`        |
| Health    | `health`       |
| Past      | `past`         |
| Future    | `future`       |
| Dream     | `dream`        |

Selecting a tag limits Pull History to spreads containing that tag.

## Tag Filter Behavior

The interface calls:

```js
filterTag(element, tag)
```

The function:

1. Stores the selected tag
2. Updates the active tag control
3. Resets the current page
4. Re-renders Pull History

Selecting All clears the tag filter.

## Combined Pull History Filters

Pull History can combine:

* Search query
* Deck filter
* Tag filter
* Sort order

Example:

```text
Search: interview
Deck: Sailor Moon
Tag: Career
Sort: Newest First
```

Only spreads satisfying the active conditions remain visible.

## Filtering Order

The conceptual process is:

```text
All saved spreads
        ↓
Apply deck filter
        ↓
Apply tag filter
        ↓
Apply free-text search
        ↓
Apply sort order
        ↓
Apply pagination
        ↓
Render current page
```

Filtering occurs before pagination.

This ensures page counts are based on the current matching result set.

## Sorting

Pull History supports four sort modes.

| Option       | Internal Value |
| ------------ | -------------- |
| Newest First | `newest`       |
| Oldest First | `oldest`       |
| Most Cards   | `mostCards`    |
| Least Cards  | `leastCards`   |

The sort selector calls:

```js
updatePullSort()
```

Changing the sort order resets the current page and re-renders the results.

## Newest and Oldest Sorting

Date sorting uses the saved spread date.

### Newest First

Most recent readings appear first.

### Oldest First

Earliest readings appear first.

If multiple readings have the same date, their original stored order may affect the final display.

## Card Count Sorting

### Most Cards

Spreads with the largest card arrays appear first.

### Least Cards

Spreads with the smallest card arrays appear first.

Section headers may exist inside the stored structure, so the implementation must consistently determine whether the sort count includes only cards or all rows.

The intended user-facing behavior is to compare the number of cards in each spread.

## Pagination

Pull History displays 8 spreads per page.

Pagination was added to prevent long reading histories from creating one extremely large page.

The system includes:

* Previous button
* Next button
* Numbered page controls
* Current page indicator
* Ellipsis for large page ranges

## Pagination Reset

The page resets to 1 whenever the user changes:

* Search text
* Deck filter
* Tag filter
* Sort order

This prevents the interface from remaining on a page that does not exist in the newly filtered results.

Example:

```text
Before filtering: Page 5 of 8
After filtering: Page 1 of 1
```

## Pagination Calculation

Conceptually:

```js
const start = (currentPage - 1) * spreadsPerPage;
const end = start + spreadsPerPage;
const pageItems = filteredSpreads.slice(start, end);
```

The application uses:

```text
8 spreads per page
```

## Empty Pull History State

When no saved spreads match the active filters, the interface displays an empty state.

Possible causes include:

* No spreads have been saved
* Search text does not match
* Selected deck is absent
* Selected tag is absent
* Combined filters are too restrictive

The filters can be cleared to return to the complete history.

## Card History Search

Card History Search is separate from the general Pull History search.

Its purpose is to find every saved appearance of a specific card.

The interface contains:

* A card-name search field
* Summary counts
* Orientation totals
* Matching spread entries

The field calls:

```js
renderCardHistory()
```

whenever the query changes.

## Card History Search Results

Results may include:

* Card name
* Total appearances
* Upright appearances
* Reversed appearances
* Spread name
* Date
* Position
* Deck
* Card-level notes

This allows users to study how a card has appeared across multiple readings.

## Orientation Summary

Card History Search separates:

```text
upright
reversed
```

For example:

```text
The Moon
Total appearances: 8
Upright: 5
Reversed: 3
```

For Heaven & Hell, the orientation also distinguishes angel and demon expressions.

## Deck Identity in Card History

Cards with the same name can exist in multiple decks.

The intended identity pattern is:

```text
deck::cardname
```

Examples:

```text
sailor::The Moon
erotic::The Moon
```

Deck-aware identity prevents unrelated appearances from being merged.

This same approach is used in personal notes and Most Pulled Cards.

## Search and Statistics Relationship

Search systems do not permanently modify stored data.

They create temporary result sets from:

```text
ALL_CARDS
```

or:

```text
marcyDeckPulls
```

Statistics and Pull History remain based on the full saved data unless a specific interface is intentionally showing filtered results.

## Search State

The application stores several temporary interface values in JavaScript variables.

Examples include:

```text
lookupFilter
logFilter
activeTagFilter
pullSort
currentPage
```

These values control the current view but are not all necessarily saved between browser sessions.

## Performance Considerations

The current search system uses in-memory array filtering.

This is appropriate because:

* The card library is relatively small
* Pull History is stored locally
* No network request is required
* Results update immediately
* The implementation remains simple

As the reading history grows, repeatedly searching every nested field may become more expensive.

For the current project scale, the approach is practical.

## Search Strengths

* One Card Lookup for five different data models
* Case-insensitive matching
* Partial matching
* Searchable alternate names
* Searchable oracle keywords
* Searchable angel and demon data
* Combined Pull History controls
* Deck-aware card identity
* Card appearance history
* Offline operation

## Current Limitations

* Card Lookup renders only the first 60 results
* Card Lookup does not have pagination
* Search does not currently support exact-match mode
* Search does not highlight matching text inside meanings
* There is no multi-deck filter selection
* Pull History supports one active tag filter at a time
* No saved search presets
* No date-range filter
* No orientation filter in general Pull History
* No Temple-specific AGR filter
* No fuzzy spelling correction
* No advanced query syntax
* Search state may reset when the application reloads

## Possible Future Improvements

Potential improvements include:

* Highlight matching text
* Add Card Lookup pagination
* Add fuzzy matching
* Add exact-match search
* Add date-range filtering
* Filter by orientation
* Filter AGR by Temple
* Filter tarot by suit
* Filter by favorites
* Select multiple tags
* Select multiple decks
* Save recent searches
* Add search suggestions
* Add result counts
* Add clear-all-filters control
* Search deck-specific Major Arcana meanings
* Export filtered Pull History
* Add keyboard shortcuts

## Testing Search Behavior

Useful manual test cases include:

### Card Name

```text
The Moon
```

Expected result:

* Matching cards from relevant decks

### Alternate Name

```text
Ace of Cups
```

Expected result:

* Renamed Sailor Moon or Erotic Tarot equivalent

### AGR Keyword

```text
water
```

Expected result:

* AGR cards with `water` in their keyword arrays

### Kimbition Keyword

```text
power
```

Expected result:

* Kimbition cards associated with power

### Heaven & Hell Entity

```text
Vepar
```

Expected result:

* The matching paired Heaven & Hell record

### Combined Pull History Filter

```text
Search: job
Deck: Sailor Moon
Tag: Career
```

Expected result:

* Only matching career spreads containing at least one Sailor Moon card

### Pagination Reset

1. Navigate to a later Pull History page
2. Change the tag filter

Expected result:

```text
Current page resets to 1
```

## Related Pages

* [Card Data Models](Card-Data-Models)
* [Spread Logger](Spread-Logger)
* [Statistics](Statistics)
* [Data Management](Data-Management)
* [Architecture](Architecture)
* [Five-Deck System](Five-Deck-System)

---

[← Back to Home](Home)
