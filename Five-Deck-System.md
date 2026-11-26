# Six-Deck System

[← Back to Home](https://github.com/kingnihilism/Tarot-Grimoire/wiki)

Marcy's Deck Grimoire supports six decks across three divination systems: Tarot, Oracle, and Lenormand.

Each deck has its own structure, purpose, interpretation method, and role within the reading system.

## System Overview

| Deck | Type | Cards | Role |
|---|---|---:|---|
| 🌙 Sailor Moon Tarot | Tarot | 78 | Main narrative of the reading |
| 💋 Erotic Tarot | Tarot | 78 | Erotic archetypes and underlying energetic dynamics |
| 🌺 African Goddess Rising | Oracle | 44 | Spiritual authority and integration |
| 🌶️ Kimbition Oracle | Oracle | 45 | Manifestations of fantasy, desire, and power |
| 😇😈 Heaven & Hell Oracle | Paired Oracle | 72 | Alignment and distortion |
| 🦉 Romantic Lenormand | Lenormand | 37 | Practical circumstances, interactions, and developments |
| **Total** | **Three systems** | **354** | |

## Individual Deck Roles

### 🌙 Sailor Moon Tarot

Provides the main narrative and establishes the central situation of a reading.

- General life circumstances
- Emotional movement
- Personal development
- Conflict and motivation
- Major life themes

**Structure:** 78 cards, including 22 Major Arcana and 56 Minor Arcana.

### 💋 Erotic Tarot

Explores attraction, intimacy, vulnerability, desire, and underlying energetic dynamics.

- Erotic archetypes
- Sexual chemistry
- Relationship dynamics
- Attachment and vulnerability
- Power exchange

**Structure:** 78 cards with deck-specific suit translations and interpretations.

### 🌺 African Goddess Rising Oracle

Provides spiritual authority, ancestral perspectives, and integration.

- Spiritual guidance
- Ancestral themes
- Embodiment
- Healing
- Shadow work
- Personal power

**Structure:** 44 cards organized across nine Temples.

### 🌶️ Kimbition Oracle

Explores the manifestations of fantasy, desire, and power dynamics.

- Hidden desires
- Attraction
- Fantasy
- Dominance and submission
- Personal expression
- Relationship power dynamics

**Structure:** 45 archetype-based oracle cards with meanings, shadow expressions, lessons, and keywords.

### 😇😈 Heaven & Hell Oracle

Examines alignment, distortion, and different expressions of an energy.

- Balanced expressions
- Blocked expressions
- Self-sabotage
- Internal conflict
- Alignment and misalignment

**Structure:** 72 paired angel-and-demon entries.

| Orientation | Expression |
|---|---|
| Upright | Angel or aligned expression |
| Reversed | Demon or distorted expression |

### 🦉 Romantic Lenormand

Introduced in **Version 14 — Romantic Lenormand Expansion**.

Romantic Lenormand by Anna Oginski explores the practical circumstances surrounding a situation.

- Everyday life and circumstances
- Romantic and interpersonal relationships
- Career and financial matters
- Communication and social dynamics
- Decisions and alternative pathways
- Travel and relocation
- Obstacles and potential complications
- Developments over time

**Structure:** 37 physical cards covering 36 numbered positions.

Birds and Owls are distinct alternatives for card 12, with individual meanings and separate card frequency tracking.

#### Lenormand Polarity

| Classification | General Expression |
|---|---|
| 🟢 Positive | Favorable or supportive symbolism |
| 🟡 Neutral | Context-dependent symbolism |
| 🔴 Negative | Challenging symbolism |

Lenormand follows an upright-only reading system. Each card has an explicit meaning and polarity classification.

Surrounding cards, placement, and pull order influence the interpretation of a combination.

## Layering the Six Decks

Each deck contributes a specific perspective within a multi-deck reading.

```mermaid
flowchart TD
    A["🌙 Sailor Moon — Main narrative"]
    B["💋 Erotic Tarot — Underlying mechanism"]
    C["😇😈 Heaven & Hell — Alignment and distortion"]
    D["🌶️ Kimbition — Manifestation of desire"]
    E["🦉 Romantic Lenormand — Practical developments"]
    F["🌺 African Goddess Rising — Spiritual integration"]

    A --> B --> C --> D --> E --> F
```

The selection of decks depends on the question and the type of information being explored.

## Dedicated Pull Trackers

Version 14 introduces two tracker views with dedicated histories and statistics.

| Feature | Tarot and Oracle | Lenormand |
|---|---|---|
| Manual card entry | Yes | Yes |
| Custom spreads | Yes | Yes |
| Card notes | Yes | Yes |
| Editable reading history | Yes | Yes |
| Card History Search | Yes | Yes |
| Orientation tracking | Yes | — |
| Polarity statistics | — | Yes |
| Ordered combination tracking | — | Yes |
| JSON backup support | Yes | Yes |

Both trackers use consistent interface components and responsive layouts for desktop and mobile devices.

## Lenormand Spread Templates

| Template | Card Count |
|---|---:|
| Single Card | 1 |
| Three-Card Line | 3 |
| Five-Card Line | 5 |
| Nine-Card Box | 9 |
| Grand Tableau | 36 |
| Custom Spread | Flexible |

Lenormand cards are recorded in their original pull order.

For example:

```text
Crossroads → Ship → Owls
```

The line can be examined through neighboring pairs and their combined interpretation.

## Orientation Differences

Each divination system follows its own interpretation model.

| Deck | Interpretation Model |
|---|---|
| Sailor Moon Tarot | Upright and reversed meanings |
| Erotic Tarot | Upright and reversed energetic expressions |
| African Goddess Rising | Main meaning, shadow, and embodiment |
| Kimbition Oracle | Main meaning, shadow, and lesson |
| Heaven & Hell Oracle | Angel and demon expressions |
| Romantic Lenormand | Upright-only meanings, polarity, and combinations |

## Deck-Aware Data Management

Personal notes and favorites use compound identifiers to distinguish cards across decks.

```text
deck::cardname
```

Examples:

```text
sailor::The Moon
erotic::The Moon
lenormand::Moon
lenormand::Birds
lenormand::Owls
```

Lenormand reading records can include:

- Reading layout
- Interpretation style
- Reading category
- Ordered card entries
- Assigned positions
- Individual card notes
- Overall synthesis
- Personal reflections
- Tags

Personal combination interpretations are saved independently and included in JSON backups.

## Technical Significance

The six-deck system demonstrates how a single application can accommodate multiple data models through shared interface components and deck-specific logic.

Shared functionality includes:

- Card lookup
- Search and filtering
- Personal notes
- Favorites
- Modal rendering
- Spread logging
- Reading history
- Local data persistence

Deck-specific functionality includes:

- Tarot suit and court translations
- Temple-based organization
- Archetypal shadow and lesson fields
- Angel-and-demon pairings
- Lenormand polarity classifications
- Ordered combination analysis

Version 14 continues the project's development through HTML, CSS, and vanilla JavaScript.

## Related Pages

- [Card Data Models](Card-Data-Models)
- [Spread Logger](Spread-Logger)
- [Spread Templates](Spread-Templates)
- [Statistics](Statistics)
- [Data Management](Data-Management)
- [Search and Filtering](Search-and-Filtering)
- [Architecture](Architecture)

---

[← Back to Home](https://github.com/kingnihilism/Tarot-Grimoire/wiki)