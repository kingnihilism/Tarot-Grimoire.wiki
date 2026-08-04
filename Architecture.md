# Architecture

[← Back to Home](https://github.com/kingnihilism/Tarot-Grimoire/wiki)

Marcy’s Deck Grimoire is a client-side web application built with HTML, CSS, and vanilla JavaScript.

The project uses a single-file architecture: the interface, styling, data objects, and application logic are all contained in `index.html`. There is no server, framework, package manager, or build process.

## High-Level Structure

The application is organized into four main layers:

1. Presentation
2. Application data
3. Interaction and rendering logic
4. Browser persistence

```text
index.html
├── CSS
│   ├── Design tokens
│   ├── Layout
│   ├── Components
│   ├── Deck-specific styles
│   └── Responsive rules
├── HTML
│   ├── Header and navigation
│   ├── Card Lookup
│   ├── Pull Tracker
│   ├── Deck reference pages
│   ├── Modals
│   └── Footer
├── JavaScript Data
│   ├── Tarot card definitions
│   ├── Oracle card definitions
│   ├── Deck profiles
│   ├── Keywords
│   └── Spread templates
└── JavaScript Logic
    ├── Rendering
    ├── Search and filtering
    ├── Spread creation
    ├── Statistics
    ├── Modal handling
    ├── Import and export
    └── localStorage persistence
```

## Presentation Layer

The presentation layer is responsible for the visual interface and user experience.

It includes:

* A responsive navigation bar
* Deck overview cards
* Search fields
* Filter controls
* Card lists
* Detail modals
* Spread-building forms
* Pull-history entries
* Statistics
* Pagination
* Back-to-top controls

The project uses CSS variables to define the visual system, including fonts, spacing, surfaces, borders, shadows, and the blush, lavender, rose, gold, cream, and parchment color palette.

The interface uses system font stacks so the application can remain fully offline without loading Google Fonts or another external service.

## Section-Based Interface

The application behaves like a single-page interface without using a framework or router.

Each major area is stored as an HTML section:

```text
home
lookup
tracker
sailor
erotic
agr
kimbition
hh
```

Only one section is displayed as active at a time.

The navigation system:

1. Removes the active state from all sections
2. Hides inactive sections
3. Displays the requested section
4. Updates the active navigation button
5. Scrolls the page back to the top

This approach provides tab-like navigation without requiring separate HTML pages or a JavaScript routing library.

## Application Data Layer

Card information is stored in JavaScript data objects inside the main application file.

The major datasets include:

```text
MAJOR_ARCANA
MINOR_ARCANA
AGR_CARDS
KIMBITION_CARDS
HH_CARDS
DECK_DESCRIPTIONS
SPREAD_TEMPLATES
```

These objects are separated from the rendering functions so the interface can be generated from structured data rather than repeated static HTML.

## Multiple Card Models

The five decks do not all use the same structure.

The application supports several distinct models:

### Tarot Model

Sailor Moon Tarot and Erotic Tarot share the traditional 78-card tarot structure.

Their data includes:

* Major and Minor Arcana
* Upright meanings
* Reversed meanings
* Alternate card names
* Renamed suits
* Renamed court cards
* Deck-specific meanings
* Personal notes

### Temple-Based Oracle Model

African Goddess Rising is organized into 9 Temples.

Its card objects include:

```js
{
  meaning: "What this goddess represents.",
  shadow: "The shadow or wound side.",
  embodiment: "A question to sit with.",
  keywords: ["keyword1", "keyword2"]
}
```

### Reflective Oracle Model

Kimbition cards use a structure based on reflective interpretation:

```js
{
  meaning: "Spiritual or reflective meaning.",
  shadow: "The shadow side.",
  lesson: "What the card is asking the reader to examine."
}
```

### Paired Angel and Demon Model

Heaven & Hell uses paired card records.

The upright expression represents the angel, while the reversed expression represents the corresponding demon or distorted expression.

These differences are handled through deck-aware rendering rather than forcing all five decks into one identical schema.

## Rendering Layer

The rendering layer converts the stored data into interface elements.

Examples include:

* Card reference lists
* Search results
* Deck profiles
* Translation tables
* Template cards
* Spread rows
* Pull-history entries
* Statistics
* Keyword chips
* Modal content

Many interface sections are generated dynamically so that updates to the data objects automatically appear in the application.

This reduces repeated markup and allows one set of functions to serve multiple decks.

## Modal Architecture

Card details are displayed in a reusable modal.

The modal content changes depending on the selected deck and card type.

Possible modal sections include:

* Deck name
* Card name
* Alternate translation
* Upright meaning
* Reversed meaning
* Shadow expression
* Embodiment question
* Lesson
* Keywords
* Personal notes
* Deck-specific Major Arcana meanings

The application uses `openModalByIndex(idx)` instead of passing complete card objects through inline `onclick` handlers.

This design was introduced because apostrophes and special characters inside card data could break inline JSON. Index-based modal access provides safer and more consistent behavior across all five decks.

## Spread Builder Architecture

A spread is composed of two possible row types:

```text
card
section header
```

A card row can contain:

* Deck
* Card
* Position
* Orientation
* Notes

A section header groups related cards inside a larger reading.

The spread builder supports:

* Adding cards
* Adding sections
* Removing rows
* Duplicating rows
* Moving rows up
* Moving rows down
* Loading templates
* Editing saved spreads
* Cloning saved spreads

## Spread Template Models

The application supports two template structures.

### Simple Template

```js
{
  name: "Past, Present, Future",
  positions: ["Past", "Present", "Future"]
}
```

### Sectioned Template

```js
{
  name: "My Template",
  sections: [
    {
      name: "Section One",
      positions: ["Card 1", "Card 2"]
    },
    {
      name: "Section Two",
      positions: ["Card 3"]
    }
  ]
}
```

Sectioned templates allow larger readings to preserve their internal organization.

## Search Architecture

Card Lookup uses a normalized search query and checks it against several possible fields.

Depending on the deck, searchable content can include:

* Card name
* Alternate name
* Standard tarot name
* Meaning
* Reversed meaning
* Shadow meaning
* Lesson
* Theme
* Goddess name
* Angel name
* Demon name
* Keyword arrays

Version 11 expanded thematic lookup for African Goddess Rising and Kimbition by matching search terms against their existing keyword arrays.

Matching keywords are displayed beneath the result so the user can see why the card appeared.

## Pull-History Search and Filtering

Pull History can combine several controls at once:

* Free-text search
* Deck filter
* Tag filter
* Sort order
* Pagination

The search checks multiple fields within each saved spread, including:

* Spread name
* Overall question
* Card name
* Card position
* Card notes
* Deck
* Tags
* Synthesis

Filtering and sorting occur before pagination so page counts reflect the active result set.

## Statistics Architecture

Statistics are calculated from saved spread data.

The application derives:

* Total spread count
* Per-deck card count
* Most-pulled cards
* Upright count
* Reversed count
* Orientation percentages
* Card appearance history

Cards are counted using a compound identifier:

```text
deck::cardname
```

This prevents shared Major Arcana names from different tarot decks from being merged into one statistic.

The same deck-aware key pattern is used for personal notes.

## Persistence Layer

The application uses browser `localStorage` for persistence.

Primary keys include:

| Key                  | Purpose                             |
| -------------------- | ----------------------------------- |
| `marcyDeckPulls`     | Saved spreads                       |
| `marcyCardNotes`     | Personal card notes                 |
| `marcyFavoriteCards` | Favorited cards                     |
| `marcyOpenPulls`     | Expanded pull-history state         |
| `marcyDeckMeanings`  | Deck-specific Major Arcana meanings |

The originally documented storage keys cover pulls, notes, favorites, and expanded entries.

Version 11 adds `marcyDeckMeanings` for custom Sailor Moon and Erotic Tarot Major Arcana interpretations.

## Save Flow

When a user saves a spread:

```text
Form input
    ↓
Validation
    ↓
Spread object creation
    ↓
Add or replace stored entry
    ↓
Serialize to JSON
    ↓
Save to localStorage
    ↓
Re-render history and statistics
```

Because the application is local-first, no data is sent to a server.

## Export and Import Flow

### Export

```text
Read stored application data
    ↓
Combine into one backup object
    ↓
Serialize as JSON
    ↓
Download backup file
```

### Import

```text
Select JSON file
    ↓
Read file contents
    ↓
Parse JSON
    ↓
Restore supported data fields
    ↓
Save to localStorage
    ↓
Re-render the interface
```

Deck-specific meanings are included in the v11 backup lifecycle.

## Error Prevention and Data Separation

Several architecture decisions were introduced in response to real bugs.

### Shared Card Names

Problem:

Sailor Moon and Erotic Tarot contain Major Arcana cards with identical names.

Earlier storage logic could merge their notes or statistics.

Solution:

```text
deck::cardname
```

### Apostrophes in Card Data

Problem:

Inline serialized card objects could break when meanings contained apostrophes.

Solution:

```text
openModalByIndex(idx)
```

### Sectioned Spread Complexity

Problem:

Large readings need internal grouping instead of one flat card list.

Solution:

Support section-header rows alongside card rows.

These fixes show how the architecture evolved as the project gained more data and features.

## GitHub Pages Deployment

The repository uses a GitHub Actions workflow to publish the static application through GitHub Pages.

The workflow:

1. Runs when changes are pushed to `main`
2. Checks out the repository
3. Configures GitHub Pages
4. Uploads the static site files
5. Deploys the site

The application itself does not require compilation or a build command.

## Architectural Strengths

* Works offline
* No server maintenance
* No framework dependencies
* Easy to download and share
* Local-first privacy
* Structured data supports five different deck systems
* Reusable rendering functions
* Full JSON backup and restoration
* Simple GitHub Pages deployment

## Architectural Tradeoffs

* The main HTML file is large
* Data, styling, and logic are tightly coupled
* Manual card-data maintenance is time-consuming
* localStorage does not sync between devices
* Browser storage can be cleared
* There is no automated test suite
* Large re-renders may become less efficient as history grows

## Possible Future Refactor

A future modular structure could look like:

```text
Tarot-Grimoire/
├── index.html
├── css/
│   └── styles.css
├── js/
│   ├── app.js
│   ├── storage.js
│   ├── search.js
│   ├── spreads.js
│   ├── statistics.js
│   └── modals.js
├── data/
│   ├── tarot.js
│   ├── agr.js
│   ├── kimbition.js
│   ├── heaven-hell.js
│   └── templates.js
└── docs/
```

This would improve maintainability while preserving the same client-side architecture.

## Related Pages

* [[Know Limitations](https://github.com/kingnihilism/Tarot-Grimoire/wiki/Known-Limitations)]
* [[Card Data Models](https://github.com/kingnihilism/Tarot-Grimoire/wiki/Card-Data-Models)]
* [[Spread Logger](https://github.com/kingnihilism/Tarot-Grimoire/wiki/Spread-Logger)]
* [[Statistics](https://github.com/kingnihilism/Tarot-Grimoire/wiki/Statistics)]
* [[Data Management](https://github.com/kingnihilism/Tarot-Grimoire/wiki/Data-Management)]
* [[Troubleshooting](https://github.com/kingnihilism/Tarot-Grimoire/wiki/Troubleshooting)]
* [[Search and Filtering](https://github.com/kingnihilism/Tarot-Grimoire/wiki/Search-and-Filtering)]

---

[← Back to Home](https://github.com/kingnihilism/Tarot-Grimoire/wiki)