# Five-Deck System

[← Back to Home](https://github.com/kingnihilism/Tarot-Grimoire/wiki)

Marcy’s Deck Grimoire supports five tarot and oracle decks within one application.

Each deck has a different structure, purpose, and data model. The application does not treat all cards as interchangeable. Instead, it preserves the distinctions between tarot, oracle, temple-based, archetypal, and paired angel-and-demon systems.

## System Overview

| Deck                      | Type          | Cards | Role                                      |
| ------------------------- | ------------- | ----: | ----------------------------------------- |
| 🌙 Sailor Moon Tarot      | Tarot         |    78 | Main narrative of the reading             |
| 💋 Erotic Tarot           | Tarot         |    78 | Erotic archetypes and energetic dynamics  |
| 🌺 African Goddess Rising | Oracle        |    44 | Spiritual authority and final perspective |
| 🌶 Kimbition Oracle       | Oracle        |    45 | Fantasy, desire, and power dynamics       |
| 😇👿 Heaven & Hell Oracle | Paired Oracle |    72 | Alignment versus distortion               |

The five-deck system allows one reading to contain multiple layers without forcing every deck into the same interpretation style.

## Why Multiple Decks Are Supported

Different decks answer different parts of a question.

A tarot deck may describe the overall situation, while an oracle deck may add:

* Emotional context
* Spiritual themes
* Shadow expressions
* Desire or fantasy
* Power dynamics
* Alignment or distortion
* A final reflective message

The application allows cards from all five decks to appear in the same spread.

Each card entry still records its original deck, orientation, position, and notes.

## Sailor Moon Tarot

### System Role

Sailor Moon Tarot provides the main narrative of a reading.

It is used to identify:

* The central situation
* Emotional movement
* Conflict
* Motivation
* Development over time
* The likely direction of events

### Structure

Sailor Moon Tarot follows the standard 78-card tarot structure:

* 22 Major Arcana
* 56 Minor Arcana
* Four suits
* Four court ranks

### Suit Translations

| Sailor Moon | Standard Tarot |
| ----------- | -------------- |
| Crescent    | Cups           |
| Talisman    | Swords         |
| Rods        | Wands          |
| Crystals    | Pentacles      |

### Court Translations

| Sailor Moon | Standard Tarot |
| ----------- | -------------- |
| Maiden      | Page           |
| Guardian    | Knight         |
| Princess    | Queen          |
| Queen       | King           |

The renamed suits and courts are preserved in the interface while remaining connected to traditional tarot meanings.

### Application Support

The application includes:

* Upright meanings
* Reversed meanings
* Suit translations
* Court translations
* Personal notes
* Favorites
* Deck-specific Major Arcana meanings
* Card history tracking

## Erotic Tarot

### System Role

Erotic Tarot focuses on attraction, intimacy, desire, vulnerability, and energetic dynamics.

It can add context around:

* Chemistry
* Sexual expression
* Emotional exposure
* Attachment
* Power exchange
* Boundaries
* Hidden desire
* Relationship tension

### Structure

Erotic Tarot also follows the 78-card tarot system.

It includes:

* Major Arcana
* Minor Arcana
* Four renamed suits
* Upright and reversed meanings

### Suit Translations

| Erotic Tarot | Standard Tarot |
| ------------ | -------------- |
| Shells       | Cups           |
| Feathers     | Swords         |
| Candles      | Wands          |
| Roses        | Pentacles      |

### Major Arcana Translations

| Erotic Tarot    | Standard Tarot |
| --------------- | -------------- |
| The Awakening   | Judgement      |
| The High Priest | The Hierophant |

### Application Support

The application keeps Erotic Tarot data separate from Sailor Moon Tarot even when both decks contain cards with the same traditional name.

This separation applies to:

* Personal notes
* Favorites
* Statistics
* Card history
* Deck-specific Major Arcana meanings

## African Goddess Rising Oracle

### System Role

African Goddess Rising provides a spiritual, ancestral, and reflective perspective.

Within the five-deck system, it represents the final or highest-level perspective of a reading.

It may highlight:

* Spiritual authority
* Ancestral themes
* Embodiment
* Healing
* Shadow work
* Personal power
* Emotional or spiritual lessons

### Structure

The deck contains 44 cards organized across 9 Temples.

Each card can include:

```js
{
  meaning: "The central interpretation.",
  shadow: "The wound, distortion, or blocked expression.",
  embodiment: "A reflective question or action.",
  keywords: ["keyword1", "keyword2"]
}
```

### Temple-Based Organization

Unlike tarot suits, the Temples group cards by broader spiritual or archetypal themes.

The application preserves this organization by:

* Displaying Temple headings
* Grouping related cards
* Providing Temple jump navigation
* Including Temple content in search and display logic

### Application Support

African Goddess Rising cards include:

* Goddess name
* Temple
* Meaning
* Shadow expression
* Embodiment question
* Keywords
* Personal notes
* Favorites

## Kimbition Oracle

### System Role

Kimbition focuses on fantasy, desire, kink, identity, and power dynamics.

It can add context around:

* Hidden wants
* Attraction
* Control
* Submission
* Dominance
* Play
* Boundaries
* Shame
* Curiosity
* Personal expression

### Structure

Kimbition uses an archetype-based oracle model rather than tarot suits or Temples.

A typical card record includes:

```js
{
  meaning: "The central reflective interpretation.",
  shadow: "The blocked or distorted expression.",
  lesson: "What the card asks the reader to examine.",
  keywords: ["keyword1", "keyword2"]
}
```

### Application Support

Kimbition cards include:

* Archetype name
* Meaning
* Shadow expression
* Lesson
* Keywords
* Personal notes
* Favorites

Version 11 expanded Card Lookup so Kimbition keyword arrays are searchable.

## Heaven & Hell Oracle

### System Role

Heaven & Hell represents two expressions of the same energy:

* Alignment
* Distortion

The angel side reflects the supported, balanced, or highest expression.

The demon side reflects the reversed, blocked, excessive, or distorted expression.

### Structure

The deck contains 72 paired entries.

Each pair contains:

* An angel
* A demon
* A shared theme
* Upright interpretation
* Reversed interpretation

### Orientation Model

| Orientation | Expression                    |
| ----------- | ----------------------------- |
| Upright     | Angel or aligned expression   |
| Reversed    | Demon or distorted expression |

This structure differs from a normal tarot reversal.

The reversed side is not simply the opposite of the upright meaning. It represents a named paired entity and a separate expression of the same theme.

### Application Support

The interface displays:

* Angel name
* Demon name
* Shared theme
* Upright and reversed expressions
* Personal notes
* Favorites
* Searchable names and themes

## Layering the Decks

A multi-deck reading can use the decks in sequence.

Example:

```text
Sailor Moon Tarot
    ↓
Main situation and narrative

Erotic Tarot
    ↓
Intimacy, attraction, or energetic dynamics

Kimbition Oracle
    ↓
Desire, fantasy, and power expression

Heaven & Hell Oracle
    ↓
Aligned versus distorted expression

African Goddess Rising
    ↓
Final spiritual or reflective perspective
```

Not every reading must use all five decks.

The user can select only the decks relevant to the question.

## Mixed-Deck Spread Support

The Spread Logger allows every card row to select its own deck.

A single saved spread may therefore contain:

```text
Card 1 — Sailor Moon Tarot
Card 2 — Sailor Moon Tarot
Card 3 — Erotic Tarot
Card 4 — Kimbition Oracle
Card 5 — African Goddess Rising
Card 6 — Heaven & Hell Oracle
```

Each entry records:

* Deck
* Card
* Position
* Orientation
* Notes
* Section membership

This makes mixed-deck readings searchable and trackable without losing the source of each card.

## Deck-Aware Data Separation

Some cards share names across multiple decks.

For example, both tarot decks contain traditional Major Arcana names.

To prevent notes and statistics from merging, the application uses a compound identifier:

```text
deck::cardname
```

Example:

```text
sailor::The Moon
erotic::The Moon
```

These are treated as separate records even though the visible card name is the same.

This pattern is used for:

* Personal notes
* Favorites
* Most Pulled Cards
* Card history
* Deck-specific meanings

## Deck-Specific Major Arcana Meanings

Sailor Moon Tarot and Erotic Tarot share the traditional Major Arcana structure, but the same card may read differently depending on the imagery and tone of the deck.

Version 11 adds editable fields for:

* Deck-specific upright meaning
* Deck-specific reversed meaning

These custom meanings are stored separately from the base RWS meanings.

This allows the application to preserve both:

```text
Traditional tarot meaning
+
Deck-specific personal interpretation
```

## Search Across Different Deck Models

Card Lookup uses deck-aware search logic.

Depending on the selected deck, it may search:

* Card name
* Alternate name
* Standard tarot name
* Meaning
* Reversed meaning
* Shadow meaning
* Lesson
* Embodiment question
* Angel name
* Demon name
* Theme
* Keywords

Because the decks use different schemas, the search system checks only the fields available for each card type.

## Orientation Differences

Orientation does not mean exactly the same thing across all five decks.

| Deck                   | Upright                      | Reversed                                                   |
| ---------------------- | ---------------------------- | ---------------------------------------------------------- |
| Sailor Moon Tarot      | Standard upright expression  | Reversed or blocked expression                             |
| Erotic Tarot           | Upright energetic expression | Reversed or distorted expression                           |
| African Goddess Rising | Main meaning                 | Shadow may be stored separately rather than as orientation |
| Kimbition              | Main meaning                 | Shadow or lesson may provide the contrasting expression    |
| Heaven & Hell          | Angel expression             | Demon expression                                           |

The interface preserves these differences instead of forcing all oracle cards into standard tarot reversal logic.

## Why the System Is Useful Technically

The five-deck system demonstrates how one application can support multiple data models through shared and deck-specific logic.

Shared behavior includes:

* Search
* Notes
* Favorites
* Modal display
* Spread logging
* History tracking

Deck-specific behavior includes:

* Tarot translations
* Temple grouping
* Keywords
* Shadow and lesson fields
* Angel-and-demon pairs
* Deck-specific Major Arcana meanings

This balance allows the application to reuse interface components without erasing the differences between the decks.

## Related Pages

* [[Card Data Models](https://github.com/kingnihilism/Tarot-Grimoire/wiki/Card-Data-Models)]
* [[Spread Logger](https://github.com/kingnihilism/Tarot-Grimoire/wiki/Spread-Logger)]
* [[Statistics](https://github.com/kingnihilism/Tarot-Grimoire/wiki/Statistics)]
* [[Data Management](https://github.com/kingnihilism/Tarot-Grimoire/wiki/Data-Management)]
* [[Search and Filtering](https://github.com/kingnihilism/Tarot-Grimoire/wiki/Search-and-Filtering)]

---

[← Back to Home](https://github.com/kingnihilism/Tarot-Grimoire/wiki)