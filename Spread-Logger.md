# Spread Logger

[← Back to Home](Home)

The Spread Logger is the main interactive feature in Marcy’s Deck Grimoire.

It allows users to create, organize, save, edit, clone, search, and review tarot and oracle readings using cards from any of the five supported decks.

The logger supports both simple layouts and large multi-section spreads while preserving the deck, card, position, orientation, and notes for every entry.

## Feature Overview

The Spread Logger supports:

* Built-in spread templates
* Custom spreads
* Mixed-deck readings
* Section headers
* Card reordering
* Section reordering
* Duplicate card rows
* Card-level notes
* Spread-level tags
* Overall questions
* Overall synthesis
* Editing
* Cloning
* Searchable pull history
* JSON backup and restoration

## Spread Form Structure

Each saved spread begins with general information about the reading.

| Field               | Purpose                                             |
| ------------------- | --------------------------------------------------- |
| `Date`              | Records when the reading was completed              |
| `Spread Name`       | Identifies the layout or reading                    |
| `Overall Question`  | Stores the main question being asked                |
| `Tags`              | Categorizes the reading                             |
| `Spread Cards`      | Contains cards and section headers                  |
| `Overall Synthesis` | Stores the interpretation of the reading as a whole |

A spread may contain cards from one deck or several decks.

## Creating a Spread

To create a reading:

1. Open **Pull Tracker**
2. Select a built-in template or choose **+ Add Card**
3. Enter the spread name and overall question
4. Add or rename positions
5. Select a deck and card for each row
6. Choose upright or reversed orientation
7. Add card-level notes
8. Add section headers when needed
9. Select relevant tags
10. Write an overall synthesis
11. Select **Log This Spread**

After saving, the spread appears in Pull History.

## Card Row Structure

Each card row represents one card in the reading.

A card row includes:

| Field         | Purpose                                           |
| ------------- | ------------------------------------------------- |
| `Deck`        | Identifies the card’s source deck                 |
| `Card`        | Stores the selected card                          |
| `Position`    | Defines the role of the card in the spread        |
| `Orientation` | Records upright or reversed                       |
| `Notes`       | Stores the interpretation for that reading        |
| `Section`     | Associates the row with a section when applicable |

Conceptually, a saved card entry resembles:

```js
{
  deck: "sailor",
  card: "The Moon",
  position: "Current Energy",
  orientation: "upright",
  notes: "Uncertainty, intuition, and incomplete information.",
  section: "Main Reading"
}
```

The logger stores reading-specific notes separately from permanent personal card notes.

## Mixed-Deck Support

Each card row has its own deck selector.

This allows one reading to contain several systems.

Example:

```text
Card 1 — Sailor Moon Tarot
Card 2 — Sailor Moon Tarot
Card 3 — Erotic Tarot
Card 4 — Kimbition Oracle
Card 5 — Heaven & Hell Oracle
Card 6 — African Goddess Rising
```

The spread keeps the original deck attached to every card.

This is important because cards with similar names or themes may have different meanings depending on the source deck.

## Adding Cards

Selecting **+ Add Card** creates a new card row.

A new row includes:

* Move controls
* Deck selector
* Card selector
* Position field
* Orientation selector
* Notes field
* Duplicate control
* Remove control

The card selector updates when the chosen deck changes.

This prevents cards from one deck from appearing under another deck’s selection list.

## Duplicating Card Rows

The **⧉ Copy** control duplicates an existing card row.

This is useful when:

* Several cards come from the same deck
* Similar positions are being created
* A large spread contains repeated formatting
* The user wants to avoid selecting the same deck repeatedly

The duplicated row can then be edited independently.

Cloning a row does not link the two rows together.

## Removing Cards

Each row includes a remove control.

Removing a row:

* Deletes it from the current form
* Does not delete the card from the reference library
* Does not affect previously saved spreads
* Does not remove permanent card notes

The action only changes the spread currently being created or edited.

## Reordering Rows

Card rows include up and down controls.

These controls allow the user to change the visual and saved order of:

* Cards
* Section headers
* Cards within sections
* Entire reading groups

The saved array order determines how the spread appears in Pull History.

## Section Headers

Large spreads can be divided into named sections.

Selecting **+ Add Section** creates a section-header row.

Examples include:

```text
Personality
Appearance
Career
Timing
Relationship Dynamic
Challenges
Outcome
```

Section headers help organize readings that would otherwise appear as one long flat list.

## Section Row Structure

A section header contains:

* A section label
* An editable section name
* Move controls
* Remove controls

Conceptually, the logger treats card rows and section rows as different row types.

```js
{
  type: "section",
  name: "Personality"
}
```

A card entry may follow that section:

```js
{
  type: "card",
  deck: "sailor",
  card: "Queen of Talisman",
  position: "Communication Style",
  orientation: "upright",
  notes: "Direct, observant, and emotionally controlled."
}
```

This allows the spread to preserve its internal layout.

## Sectioned Spread Display

When a saved spread contains sections, Pull History groups the cards beneath their section headings.

Sections can be expanded or collapsed.

This is useful for:

* Large readings
* Multi-part questions
* Future spouse spreads
* Timeline spreads
* Character profiles
* Spiritual councils
* Comparative readings

The section title remains visible even when its cards are collapsed.

## Spread Templates

Templates prefill card positions and optional section names.

The application supports two template models.

### Simple Template

A simple template contains one flat list of positions.

```js
{
  name: "Past, Present, Future",
  positions: [
    "Past",
    "Present",
    "Future"
  ]
}
```

### Sectioned Template

A sectioned template contains named groups.

```js
{
  name: "My Template",
  sections: [
    {
      name: "Section One",
      positions: [
        "Position 1",
        "Position 2"
      ]
    },
    {
      name: "Section Two",
      positions: [
        "Position 3"
      ]
    }
  ]
}
```

Selecting a template generates the required section and card rows automatically.

## Built-In Templates

The application includes 10 built-in spread templates.

Examples include:

* Three-card layouts
* Celtic Cross
* FS Spread
* Ancestral Council
* Soul Map
* Other structured layouts

The FS Spread uses six named sections.

This demonstrates the sectioned template model and supports a larger multi-topic reading.

## Custom Spreads

A user does not need to select a built-in template.

A custom spread can be created by:

1. Adding card rows manually
2. Entering custom position names
3. Adding section headers
4. Reordering rows
5. Naming the spread
6. Saving it normally

Custom spreads are stored with the same structure as template-generated spreads.

## Position Names

The position field explains what a card represents within the reading.

Examples:

```text
Current Energy
Main Challenge
Hidden Influence
Advice
Likely Outcome
How They See Me
Timing
Career
Communication Style
```

Positions are searchable in Pull History.

This allows users to locate readings based on a recurring question or role even when the spread name is different.

## Orientation

Each card row records orientation.

Supported values include:

```text
upright
reversed
```

The meaning of orientation depends on the deck.

| Deck                   | Upright               | Reversed                                    |
| ---------------------- | --------------------- | ------------------------------------------- |
| Sailor Moon Tarot      | Upright tarot meaning | Reversed tarot meaning                      |
| Erotic Tarot           | Upright expression    | Reversed or distorted expression            |
| African Goddess Rising | Main card expression  | May be interpreted through its shadow field |
| Kimbition Oracle       | Main expression       | May be interpreted through shadow or lesson |
| Heaven & Hell          | Angel expression      | Demon expression                            |

The logger stores the selected orientation consistently even though each deck interprets it differently.

## Card-Level Notes

Each card row includes a notes field.

These notes are specific to the current reading.

Example:

```text
This card suggests the delay is caused by uncertainty rather than rejection.
```

Card-level spread notes are different from personal card notes stored in the card modal.

| Note Type          | Scope                         |
| ------------------ | ----------------------------- |
| Personal card note | Applies to the card generally |
| Spread card note   | Applies only to one reading   |
| Overall synthesis  | Applies to the entire spread  |

This separation prevents one reading’s interpretation from replacing a permanent personal reference note.

## Overall Question

The Overall Question field stores the main question for the spread.

Example:

```text
What do I need to understand about my current job search?
```

This field provides context for every card in the reading.

It is displayed in Pull History and included in free-text search.

## Overall Synthesis

The Overall Synthesis field stores the interpretation of the reading as a whole.

It is designed for:

* Identifying a through-line
* Connecting repeated suits or themes
* Resolving apparent contradictions
* Summarizing the main message
* Recording the reader’s final conclusion

The synthesis is saved with the spread and appears beneath the card list in Pull History.

## Tags

A spread can have one or more tags.

Available tags include:

```text
Love
Shadow
Career
Spirit
Body
Ancestors
Timing
General
Fun
Social
Travel
Fantasy
Erotic
Grief
Money
Health
Past
Future
Dream
```

Tags support later filtering in Pull History.

Multiple tags may be selected for a single spread.

Example:

```text
Career + Future + Timing
```

## Spread Data Model

A complete saved spread conceptually resembles:

```js
{
  id: 1722812400000,
  date: "2026-08-04",
  spreadName: "Career Check-In",
  question: "What should I know about my job search?",
  tags: [
    "career",
    "future",
    "timing"
  ],
  cards: [
    {
      type: "section",
      name: "Current Situation"
    },
    {
      type: "card",
      deck: "sailor",
      card: "Guardian of Crystals",
      position: "Current Energy",
      orientation: "upright",
      notes: "Steady progress through practical experience."
    }
  ],
  synthesis: "The spread emphasizes gradual progress and skill-building."
}
```

The exact stored structure may vary as the application evolves, but these fields represent the major components.

## Spread IDs

Each saved spread needs a unique identifier.

The identifier is used for:

* Editing
* Deleting
* Cloning
* Expanding and collapsing
* Tracking open Pull History entries

A timestamp-based identifier can provide uniqueness for locally created spreads.

## Validation

Before saving, the logger checks the form for required information.

Important validation concerns include:

* Missing spread name
* Empty card rows
* Missing card selections
* Missing deck selections
* Invalid date
* Empty positions
* Section headers without names

Validation prevents incomplete form state from becoming unusable saved data.

## Save Flow

The general save process is:

```text
User completes form
        ↓
Read spread-level fields
        ↓
Read card and section rows
        ↓
Validate required data
        ↓
Create spread object
        ↓
Add or update spread array
        ↓
Serialize to JSON
        ↓
Save to localStorage
        ↓
Reset form
        ↓
Re-render history and statistics
```

Saved spreads are stored under:

```text
marcyDeckPulls
```

## Editing a Spread

Selecting **Edit** loads an existing spread back into the form.

The editing process restores:

* Date
* Spread name
* Overall question
* Tags
* Cards
* Sections
* Positions
* Orientations
* Notes
* Overall synthesis

Saving the edited spread replaces the original entry rather than creating a second copy.

## Editing Flow

```text
Select Edit
    ↓
Locate spread by ID
    ↓
Load spread-level data
    ↓
Recreate section and card rows
    ↓
Restore tags and synthesis
    ↓
Modify fields
    ↓
Save updated object
```

The interface may also change the save button label while edit mode is active.

## Cloning a Spread

Cloning creates a new spread based on an existing one.

The clone can preserve:

* Spread structure
* Section names
* Positions
* Card selections
* Orientations
* Card-level notes
* Tags

The synthesis is cleared when cloning so the new reading does not automatically inherit the previous conclusion.

The clone receives a new identifier when saved.

## Edit vs Clone

| Action | Result                                      |
| ------ | ------------------------------------------- |
| Edit   | Replaces the original spread                |
| Clone  | Creates a new spread from the old structure |

Clone is useful for recurring layouts and repeated check-ins.

## Deleting a Spread

A saved spread can be removed from Pull History.

The deletion process:

1. Identifies the spread by ID
2. Removes it from the stored array
3. Saves the updated array
4. Re-renders Pull History
5. Recalculates statistics

Deleting a spread also removes its cards from calculated statistics because those counts are derived from current history.

## Pull History Display

Each saved spread appears as an expandable entry.

The collapsed view can show:

* Spread name
* Date
* Overall question
* Tags
* Card count
* Expand indicator

The expanded view can show:

* Sections
* Card positions
* Card names
* Decks
* Orientations
* Notes
* Overall synthesis
* Edit control
* Clone control
* Delete control

## Expanded Entry State

The application stores expanded Pull History entries in:

```text
marcyOpenPulls
```

This allows the interface to remember which spreads were open.

The stored value is an array of spread IDs.

## Pull History Search

Saved spreads can be searched using free text.

The search may match:

* Spread name
* Overall question
* Date
* Card name
* Position
* Card notes
* Deck
* Tags
* Overall synthesis
* Section name

This makes the history useful as a searchable journal rather than only a chronological list.

## Deck Filtering

Pull History can be filtered by deck.

A spread appears under a deck filter when at least one card in the spread belongs to that deck.

Example:

A mixed spread containing Sailor Moon, AGR, and Kimbition cards may appear under all three relevant filters.

## Tag Filtering

The tag filter limits history to spreads containing the selected tag.

Example:

```text
career
```

Only spreads tagged `career` remain visible.

Tag filters can be combined with:

* Deck filters
* Search terms
* Sort order

## Sorting

Pull History supports:

* Newest first
* Oldest first
* Most cards
* Least cards

Sorting occurs before pagination.

This ensures that each page reflects the chosen order.

## Pagination

Pull History displays 8 spreads per page.

Pagination includes:

* Previous button
* Next button
* Page numbers
* Active page indicator
* Ellipsis for larger page ranges

When a search or filter changes, the page resets to page 1.

This prevents the interface from remaining on a page number that no longer exists in the filtered result set.

## Statistics Integration

Saving, editing, or deleting a spread updates statistics.

The Spread Logger provides data for:

* Total spread count
* Per-deck counts
* Most Pulled Cards
* Upright and reversed counts
* Card History Search
* Orientation percentages

The statistics are derived from the saved spread array rather than stored separately.

This prevents statistics from becoming out of sync with Pull History.

## Local Storage

Spread history is stored in browser localStorage.

Primary key:

```text
marcyDeckPulls
```

The value is serialized as JSON.

Example:

```js
localStorage.setItem(
  "marcyDeckPulls",
  JSON.stringify(spreads)
);
```

On application load:

```js
const spreads = JSON.parse(
  localStorage.getItem("marcyDeckPulls") || "[]"
);
```

## Export Support

Saved spreads are included in the application’s JSON export.

The backup may include:

* Spread history
* Card notes
* Favorites
* Deck-specific meanings
* Other supported user data

Exporting allows the user to preserve spread data outside the browser.

## Import Support

The import feature restores saved spread history from a compatible JSON backup.

After import, the application:

1. Saves restored data to localStorage
2. Re-renders Pull History
3. Recalculates statistics
4. Restores supported personal data

Invalid JSON or unsupported data should be rejected without overwriting valid saved information.

## Strengths of the Logger

* Supports five decks
* Handles mixed-deck readings
* Supports large sectioned spreads
* Stores reading-specific context
* Provides templates and custom layouts
* Allows editing and cloning
* Integrates with search and statistics
* Works offline
* Requires no user account
* Preserves data through JSON backups

## Current Limitations

* Data is tied to the current browser
* No cloud synchronization
* No collaboration or shared readings
* No drag-and-drop row ordering
* Large spreads require manual data entry
* Import validation is limited
* No automatic spread interpretation
* No automated tests for form behavior
* No undo after deletion
* No saved custom-template builder separate from spread history

## Possible Future Improvements

Potential improvements include:

* Drag-and-drop row reordering
* Reusable user-created templates
* Autosave for unfinished spreads
* Draft mode
* Undo deletion
* Duplicate spread detection
* Better mobile controls
* Rich-text synthesis formatting
* Optional image attachment
* Export individual spreads
* Print-friendly spread view
* Validation summaries
* Keyboard navigation
* Automated form tests
* Custom tag creation

## Related Pages

* [Spread Templates](Spread-Templates)
* [Search and Filtering](Search-and-Filtering)
* [Statistics](Statistics)
* [Data Management](Data-Management)
* [Card Data Models](Card-Data-Models)
* [Architecture](Architecture)

---

[← Back to Home](Home)
