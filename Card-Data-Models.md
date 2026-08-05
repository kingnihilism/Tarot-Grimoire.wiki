# Card Data Models

[← Back to Home](Home)

Marcy’s Deck Grimoire supports five card systems with different structures, meanings, and display requirements.

Rather than forcing every deck into one identical format, the application uses shared fields where possible and deck-specific fields where necessary.

This allows the same search, modal, notes, favorites, spread logger, and statistics systems to work across tarot, oracle, Temple-based, and paired angel-and-demon cards.

## Data Model Overview

The main card datasets are stored as JavaScript objects and arrays inside the application.

```text
MAJOR_ARCANA
MINOR_ARCANA
AGR_CARDS
AGR_MEANINGS
KIMBITION_CARDS
KIMBITION_MEANINGS
HH_CARDS
ALL_CARDS
```

Each source dataset represents the original structure of a deck.

The application then converts those records into normalized card objects inside `ALL_CARDS`.

## Why Normalization Is Used

The five decks do not share the same fields.

For example:

* Tarot cards have upright and reversed meanings
* African Goddess Rising cards have shadow and embodiment fields
* Kimbition cards have shadow and lesson fields
* Heaven & Hell cards contain an angel and demon pair

The normalized `ALL_CARDS` collection gives the interface a shared set of common properties while preserving additional deck-specific properties.

This makes it possible to reuse:

* Card Lookup
* Modal rendering
* Favorites
* Personal notes
* Spread selection
* Card history
* Statistics

## Shared Card Fields

Most normalized card records use some combination of these fields:

| Field        | Purpose                                         |
| ------------ | ----------------------------------------------- |
| `deck`       | Identifies the source deck                      |
| `suit`       | Stores the tarot suit, Temple, or card category |
| `name`       | Primary card name displayed in the interface    |
| `altName`    | Alternate, translated, or descriptive name      |
| `meaning`    | Main upright or central meaning                 |
| `rx`         | Reversed meaning or paired reversed expression  |
| `shadow`     | Shadow, blocked, or distorted interpretation    |
| `embodiment` | Reflective prompt or embodiment guidance        |
| `lesson`     | Lesson or question associated with the card     |
| `keywords`   | Searchable thematic terms                       |
| `demon`      | Paired demon name for Heaven & Hell             |
| `angelTheme` | Upright angel theme                             |
| `demonTheme` | Reversed demon theme                            |
| `num`        | Numeric position in the Heaven & Hell sequence  |

Not every card contains every field.

Rendering and search functions check whether a field exists before using it.

## Deck Identifiers

The application uses short internal deck identifiers.

| Identifier  | Deck                   |
| ----------- | ---------------------- |
| `sailor`    | Sailor Moon Tarot      |
| `erotic`    | Erotic Tarot           |
| `agr`       | African Goddess Rising |
| `kimbition` | Kimbition Oracle       |
| `hh`        | Heaven & Hell Oracle   |

These identifiers are used in:

* Card records
* Filters
* CSS classes
* Notes
* Favorites
* Statistics
* Spread history
* Storage keys

## Tarot Source Data

Sailor Moon Tarot and Erotic Tarot share the same traditional tarot foundation.

The source data is divided into:

```text
MAJOR_ARCANA
MINOR_ARCANA
```

### Major Arcana Model

A base Major Arcana card contains:

```js
{
  name: "The Moon",
  meaning: "Upright meaning.",
  rx: "Reversed meaning."
}
```

The same base record is transformed separately for each tarot deck.

### Minor Arcana Model

Minor Arcana cards are grouped by traditional suit.

```js
const MINOR_ARCANA = {
  cups: [],
  swords: [],
  wands: [],
  pentacles: []
};
```

Each card contains:

```js
{
  name: "Ace of Cups",
  meaning: "Upright meaning.",
  rx: "Reversed meaning."
}
```

The application changes the visible suit and court names when generating deck-specific records.

## Sailor Moon Tarot Model

Sailor Moon Tarot records are generated from the traditional tarot datasets.

A normalized Major Arcana record resembles:

```js
{
  deck: "sailor",
  suit: "major",
  name: "The Moon",
  altName: null,
  meaning: "Base upright meaning.",
  rx: "Base reversed meaning."
}
```

A normalized Minor Arcana record resembles:

```js
{
  deck: "sailor",
  suit: "cups",
  name: "Ace of Crescent",
  altName: "Ace of Cups",
  meaning: "Base upright meaning.",
  rx: "Base reversed meaning."
}
```

### Suit Translation

| Traditional Suit | Sailor Moon Suit |
| ---------------- | ---------------- |
| Cups             | Crescent         |
| Swords           | Talisman         |
| Wands            | Rods             |
| Pentacles        | Crystals         |

### Court Translation

| Traditional Court | Sailor Moon Court |
| ----------------- | ----------------- |
| Page              | Maiden            |
| Knight            | Guardian          |
| Queen             | Princess          |
| King              | Queen             |

The translated name is stored in `name`.

The traditional name is retained in `altName`.

## Erotic Tarot Model

Erotic Tarot records are also generated from the traditional tarot datasets.

A normalized record resembles:

```js
{
  deck: "erotic",
  suit: "cups",
  name: "Ace of Shells",
  altName: "Ace of Cups",
  meaning: "Base upright meaning.",
  rx: "Base reversed meaning."
}
```

### Suit Translation

| Traditional Suit | Erotic Tarot Suit |
| ---------------- | ----------------- |
| Cups             | Shells            |
| Swords           | Feathers          |
| Wands            | Candles           |
| Pentacles        | Roses             |

### Major Arcana Translation

| Traditional Name | Erotic Tarot Name |
| ---------------- | ----------------- |
| Judgement        | The Awakening     |
| The Hierophant   | The High Priest   |

When the displayed name differs from the traditional tarot name, the standard name is stored in `altName`.

## Deck-Specific Major Arcana Meanings

Version 11 adds editable meanings for Major Arcana cards in Sailor Moon Tarot and Erotic Tarot.

These meanings are separate from the base tarot meanings.

The application preserves two layers:

```text
Base RWS meaning
+
Deck-specific personal meaning
```

A deck-specific meaning entry contains upright and reversed text.

Conceptually, the stored record follows this structure:

```js
{
  "sailor::The Moon": {
    upright: "Custom Sailor Moon interpretation.",
    reversed: "Custom Sailor Moon reversed interpretation."
  },

  "erotic::The Moon": {
    upright: "Custom Erotic Tarot interpretation.",
    reversed: "Custom Erotic Tarot reversed interpretation."
  }
}
```

These records are stored in:

```text
marcyDeckMeanings
```

Using the deck and card name together prevents the two tarot decks from overwriting one another.

## African Goddess Rising Source Model

African Goddess Rising is split into two related datasets.

```text
AGR_CARDS
AGR_MEANINGS
```

`AGR_CARDS` organizes card names by Temple.

`AGR_MEANINGS` stores the interpretation data for each goddess.

### Meaning Record

```js
"CardName": {
  meaning: "What this goddess represents.",
  shadow: "The shadow or wound expression.",
  embodiment: "A reflective question or embodiment prompt.",
  keywords: ["keyword1", "keyword2"]
}
```

### Normalized AGR Record

```js
{
  deck: "agr",
  suit: "Temple Name",
  name: "Goddess Name",
  altName: "Temple: Temple Name",
  meaning: "Central interpretation.",
  shadow: "Shadow interpretation.",
  embodiment: "Embodiment guidance.",
  keywords: ["keyword1", "keyword2"]
}
```

The Temple is stored in the `suit` field so the shared interface can group and filter cards without creating a separate category property.

## AGR Field Purposes

| Field        | Purpose                                  |
| ------------ | ---------------------------------------- |
| `suit`       | Temple name                              |
| `name`       | Goddess or card name                     |
| `altName`    | Visible Temple label                     |
| `meaning`    | Central card interpretation              |
| `shadow`     | Wound, blockage, or distorted expression |
| `embodiment` | Reflective action or question            |
| `keywords`   | Searchable themes                        |

Version 11 allows Card Lookup to search the `keywords` array.

## Kimbition Source Model

Kimbition also uses separate card-name and meaning datasets.

```text
KIMBITION_CARDS
KIMBITION_MEANINGS
```

### Meaning Record

```js
"Card Name": {
  meaning: "Spiritual or reflective meaning.",
  shadow: "The shadow expression.",
  lesson: "What the card is asking the reader to examine.",
  keywords: ["keyword1", "keyword2"]
}
```

### Normalized Kimbition Record

```js
{
  deck: "kimbition",
  suit: "oracle",
  name: "Card Name",
  altName: "Card 1",
  meaning: "Central interpretation.",
  shadow: "Shadow interpretation.",
  lesson: "Reflective lesson.",
  keywords: ["keyword1", "keyword2"]
}
```

The numeric card position is converted into a display value such as:

```text
Card 1
Card 2
Card 3
```

This value is stored in `altName`.

## Kimbition Field Purposes

| Field      | Purpose                               |
| ---------- | ------------------------------------- |
| `suit`     | Identifies the card as an oracle card |
| `name`     | Archetype or card title               |
| `altName`  | Card number                           |
| `meaning`  | Main reflective meaning               |
| `shadow`   | Distorted or blocked expression       |
| `lesson`   | Question or lesson                    |
| `keywords` | Searchable themes                     |

Version 11 allows Kimbition cards to be found through keyword searches such as:

```text
power
trust
desire
intimacy
control
vulnerability
```

## Heaven & Hell Source Model

Heaven & Hell uses paired records.

Each source record contains an angel, demon, and theme for both expressions.

A source record resembles:

```js
{
  angel: "Angel Name",
  angelTheme: "Aligned expression.",
  demon: "Demon Name",
  demonTheme: "Distorted expression."
}
```

### Normalized Heaven & Hell Record

```js
{
  deck: "hh",
  suit: "angel",
  name: "Angel Name",
  altName: "Angel 1 · Upright",
  meaning: "Aligned angel theme.",
  rx: "Demon Name — distorted theme.",
  demon: "Demon Name",
  demonTheme: "Distorted theme.",
  angelTheme: "Aligned theme.",
  num: 1
}
```

## Heaven & Hell Orientation Model

For this deck, upright and reversed are not generic versions of the same card.

| Orientation | Stored Expression     |
| ----------- | --------------------- |
| Upright     | Angel and angel theme |
| Reversed    | Demon and demon theme |

The `rx` field combines the demon name and its theme for compatibility with shared tarot-style modal and spread logic.

The separate `demon` and `demonTheme` fields remain available for search and specialized display.

## The `ALL_CARDS` Collection

After each deck is processed, its normalized records are added to:

```text
ALL_CARDS
```

Conceptually:

```js
const ALL_CARDS = [];

ALL_CARDS.push(sailorCards);
ALL_CARDS.push(eroticCards);
ALL_CARDS.push(agrCards);
ALL_CARDS.push(kimbitionCards);
ALL_CARDS.push(heavenHellCards);
```

The actual application pushes each card object individually.

This unified collection powers:

* Card Lookup
* Deck filtering
* Modal opening
* Favorites
* Personal notes
* Spread card selection

## Searchable Fields

Card Lookup checks different fields depending on what exists in the record.

```js
c.name
c.altName
c.meaning
c.rx
c.shadow
c.embodiment
c.lesson
c.keywords
c.demon
c.demonTheme
```

This allows one search interface to support multiple schemas.

For example:

* A tarot search may match `name`, `altName`, or `meaning`
* An AGR search may match `shadow`, `embodiment`, or `keywords`
* A Kimbition search may match `lesson` or `keywords`
* A Heaven & Hell search may match the angel, demon, or either theme

## Keyword Arrays

AGR and Kimbition records store keywords as arrays.

```js
keywords: [
  "healing",
  "water",
  "intuition",
  "protection"
]
```

The search function checks each keyword individually.

```js
c.keywords.some(keyword =>
  keyword.toLowerCase().includes(query)
)
```

Version 11 also displays matching keywords beneath the search result.

This gives users feedback about why a card appeared.

## Missing Data Fallbacks

When an AGR or Kimbition card does not have a matching meaning record, the normalization process provides empty defaults.

### AGR Fallback

```js
{
  meaning: "",
  shadow: "",
  embodiment: "",
  keywords: []
}
```

### Kimbition Fallback

```js
{
  meaning: "",
  shadow: "",
  lesson: "",
  keywords: []
}
```

This prevents missing data from breaking card rendering or search.

## Card Identity

Card names alone are not unique across the application.

Both tarot decks contain cards such as:

```text
The Moon
The Star
The Tower
The Lovers
```

The application therefore uses a compound card key:

```text
deck::cardname
```

Examples:

```text
sailor::The Moon
erotic::The Moon
agr::Yemaya
hh::Vehuiah
```

## Why Compound Keys Matter

Without the deck identifier, cards with the same name could share:

* Notes
* Favorites
* Statistics
* Custom meanings
* History records

The compound key ensures each physical deck has its own identity.

This pattern is used by:

* `marcyCardNotes`
* `marcyFavoriteCards`
* Most Pulled Cards
* Deck-specific meanings
* Other deck-aware lookups

## Personal Notes Model

Personal notes are stored as an object.

```js
{
  "sailor::The Moon": "Personal Sailor Moon notes.",
  "erotic::The Moon": "Personal Erotic Tarot notes."
}
```

Storage key:

```text
marcyCardNotes
```

Older note records that used only the card name can still be read as a fallback, but new notes use the compound key.

## Favorites Model

Favorites are stored as an array of compound keys.

```js
[
  "sailor::The Moon",
  "agr::Yemaya",
  "hh::Vehuiah"
]
```

Storage key:

```text
marcyFavoriteCards
```

A card is considered favorited when its generated key appears in this array.

## Spread Card Records

When a card is added to a spread, the spread does not copy the complete reference object.

Instead, it stores the information needed for that reading.

A spread card record generally contains:

```js
{
  deck: "sailor",
  card: "The Moon",
  position: "Current Energy",
  orientation: "upright",
  notes: "Interpretation for this spread.",
  section: "Main Reading"
}
```

This separates:

* Permanent reference data
* Personal card notes
* Reading-specific notes

## Reference Data vs User Data

The application contains three major data categories.

### Static Reference Data

Stored in the application code:

* Card names
* Base meanings
* Reversed meanings
* Shadows
* Lessons
* Embodiment prompts
* Keywords
* Angel and demon pairings
* Deck profiles

### Persistent User Data

Stored in localStorage:

* Spread history
* Personal card notes
* Favorites
* Deck-specific Major Arcana meanings
* Expanded interface state

### Temporary Interface State

Stored in JavaScript variables while the application is open:

* Active deck filter
* Search query
* Current page
* Sort order
* Selected tags
* Spread rows being edited

## Adding a New AGR Meaning

```js
"New Goddess": {
  meaning: "The central meaning.",
  shadow: "The shadow or wound expression.",
  embodiment: "A question or action to sit with.",
  keywords: ["theme", "healing", "power"]
}
```

The card name must also appear in the appropriate Temple inside `AGR_CARDS`.

## Adding a New Kimbition Meaning

```js
"New Card": {
  meaning: "The central reflective meaning.",
  shadow: "The shadow expression.",
  lesson: "What the card asks the reader to examine.",
  keywords: ["desire", "trust", "identity"]
}
```

The card name must also appear in `KIMBITION_CARDS`.

## Adding a New Heaven & Hell Pair

A new record should include both sides of the pair.

```js
{
  angel: "Angel Name",
  angelTheme: "Aligned expression.",
  demon: "Demon Name",
  demonTheme: "Distorted expression."
}
```

The normalization process will generate the shared `meaning`, `rx`, `altName`, and numeric fields.

## Data Validation Considerations

The current project relies mainly on manually maintained JavaScript data.

Potential data problems include:

* Duplicate card names
* Missing meaning records
* Misspelled entity names
* Inconsistent keywords
* Empty interpretation fields
* Incorrect Temple placement
* Mismatched angel and demon pairs
* Unescaped punctuation

Current protections include:

* Empty fallback objects
* Compound card keys
* Index-based modal opening
* Deck-specific storage
* JSON import error handling

## Future Data Model Improvements

Possible future improvements include:

* Moving deck data into separate JSON files
* Adding schema validation
* Detecting duplicate card keys
* Validating required fields at startup
* Normalizing keyword capitalization
* Adding unique numeric IDs
* Adding data version numbers
* Creating automated data tests
* Separating reference content from application logic
* Adding migration support for older storage formats

A modular future structure could look like:

```text
data/
├── sailor-moon.json
├── erotic-tarot.json
├── african-goddess-rising.json
├── kimbition.json
└── heaven-and-hell.json
```

## Related Pages

* [Architecture](Architecture)
* [Five-Deck System](Five-Deck-System)
* [Search and Filtering](Search-and-Filtering)
* [Spread Logger](Spread-Logger)
* [Statistics](Statistics)
* [Data Management](Data-Management)

---

[← Back to Home](Home)
