# Spread Templates

[← Back to Home](Home)

Spread templates provide reusable reading structures inside Marcy’s Deck Grimoire.

Selecting a template automatically fills the spread name and creates the required card positions. Templates can use either a simple flat layout or a larger sectioned layout.

The application currently includes 11 built-in templates.

## Template System Overview

Templates are stored in the `SPREAD_TEMPLATES` array.

Each template contains:

* A template name
* A list of card positions
* Optional named sections
* A calculated card count

The template system supports two structures:

```text
Simple template
Sectioned template
```

## Using a Template

To use a built-in template:

1. Open **Pull Tracker**
2. Find the **Quick Templates** grid
3. Select a template
4. Review the generated card positions
5. Select a deck and card for each row
6. Add orientations and notes
7. Edit or add positions when needed
8. Save the completed spread

Selecting a template replaces any card rows currently inside the unfinished form.

## Simple Template Structure

A simple template stores all card positions in one array.

```js
{
  name: "Past · Present · Future",
  positions: [
    "Past",
    "Present",
    "Future"
  ]
}
```

When selected, the application creates one card row for every position.

Simple templates do not automatically include section headers.

## Sectioned Template Structure

A sectioned template divides positions into named groups.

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
      positions: ["Card 1"]
    }
  ]
}
```

When selected, the application creates:

1. A section header
2. The card rows belonging to that section
3. The next section header
4. Its associated card rows

This preserves the internal structure of larger readings.

## Built-In Templates

### 1. Single Card

**Cards:** 1

| Position |
| -------- |
| Card 1   |

This is the smallest template and can be used for:

* Daily guidance
* A direct question
* A single theme
* Clarification
* A focused check-in

### 2. Past · Present · Future

**Cards:** 3

| Position |
| -------- |
| Past     |
| Present  |
| Future   |

This template organizes a question across a simple timeline.

### 3. Mind · Body · Spirit

**Cards:** 3

| Position |
| -------- |
| Mind     |
| Body     |
| Spirit   |

This template separates mental, physical, and spiritual influences.

### 4. Situation · Action · Outcome

**Cards:** 3

| Position  |
| --------- |
| Situation |
| Action    |
| Outcome   |

This template examines:

* The current situation
* The action to take
* The likely result

### 5. What I Know · What I Don't · What I Need

**Cards:** 3

| Displayed Template Concept | Generated Position |
| -------------------------- | ------------------ |
| What I Know                | What I Know        |
| What I Don't               | What I Don't See   |
| What I Need                | What I Need        |

This template distinguishes conscious understanding from missing information and practical need.

### 6. Celtic Cross

**Cards:** 10

| Number | Position    |
| -----: | ----------- |
|      1 | Present     |
|      2 | Challenge   |
|      3 | Past        |
|      4 | Future      |
|      5 | Above       |
|      6 | Below       |
|      7 | Advice      |
|      8 | External    |
|      9 | Hopes/Fears |
|     10 | Outcome     |

The Celtic Cross is one of the largest flat templates in the application.

Although it contains 10 cards, it does not use named section headers.

### 7. Why They Chose Me · Their Role · What They Want

**Cards:** 3

| Position               |
| ---------------------- |
| Why They Chose Me      |
| Their Role in My Life  |
| What They Want From Me |

This template examines the purpose and expectations of a relationship, spiritual connection, or recurring presence.

### 8. Doorway · Old One · Young One · Bloodline · Chosen · Why Now · Lesson · How to Reach · Help · Opening

**Cards:** 10

| Number | Position             |
| -----: | -------------------- |
|      1 | The Doorway          |
|      2 | The Old One          |
|      3 | The Young One        |
|      4 | Bloodline Connection |
|      5 | The Chosen           |
|      6 | Why Gathering Now    |
|      7 | Lesson Not Heard     |
|      8 | How to Reach Out     |
|      9 | Immediate Help       |
|     10 | Opening the Door     |

This template is designed as a longer spiritual or ancestral reading.

Its long title summarizes the sequence of the positions.

Like the Celtic Cross, it uses a flat position array rather than section headers.

### 9. Root · Desire · Power · Heart · Mind · Destiny · Integration

**Cards:** 7

| Position    |
| ----------- |
| Root        |
| Desire      |
| Power       |
| Heart       |
| Mind        |
| Destiny     |
| Integration |

This template examines several layers of a subject before ending with an integration card.

### 10. Shadow · Intuition · Wake-Up Message

**Cards:** 3

| Displayed Template Concept | Generated Position  |
| -------------------------- | ------------------- |
| Shadow                     | Subconscious Pain   |
| Intuition                  | Spiritual Intuition |
| Wake-Up Message            | Wake-Up Message     |

This template focuses on hidden pain, intuitive information, and the message requiring attention.

### 11. FS Spread

**Cards:** 15
**Sections:** 6

The FS Spread is the only built-in template that currently uses the sectioned template structure.

#### Personality

| Position |
| -------- |
| Card 1   |
| Card 2   |
| Card 3   |

#### Appearance

| Position |
| -------- |
| Card 1   |
| Card 2   |

#### Timing

| Position |
| -------- |
| Card 1   |
| Card 2   |

#### Feelings

| Position |
| -------- |
| Card 1   |
| Card 2   |
| Card 3   |

#### Connection

| Position |
| -------- |
| Card 1   |
| Card 2   |

#### Outcome

| Position |
| -------- |
| Card 1   |
| Card 2   |
| Card 3   |

The generated labels can be renamed after the template is loaded.

For example, the generic positions under Personality could be changed to:

```text
Core Personality
Communication Style
Emotional Nature
```

The template provides the structure without requiring every reading to use identical position names.

## Template Grid Rendering

The Quick Templates grid is generated from `SPREAD_TEMPLATES`.

For each template, the interface displays:

* Template name
* Total card count
* Number of sections when applicable

For simple templates, the count is based on:

```js
t.positions.length
```

For sectioned templates, the application adds together the number of positions in every section.

```js
t.sections.reduce(
  (sum, section) => sum + section.positions.length,
  0
)
```

The FS Spread therefore displays:

```text
15 cards · 6 sections
```

## Applying a Template

Selecting a template calls:

```js
applyTemplate(index)
```

The function:

1. Retrieves the selected template
2. Copies its name into the Spread Name field
3. Clears the existing spread rows
4. Determines whether the template uses `positions` or `sections`
5. Creates the appropriate section headers and card rows

For a simple template:

```js
t.positions.forEach(position => {
  addSpreadCard("", position, "", "upright", "");
});
```

For a sectioned template:

```js
t.sections.forEach(section => {
  addSpreadSection(section.name);

  section.positions.forEach(position => {
    addSpreadCard("", position, "", "upright", "");
  });
});
```

New template-generated cards default to upright orientation.

## Templates Are Starting Points

Selecting a template does not lock the layout.

After loading one, the user can still:

* Rename the spread
* Change position labels
* Add more cards
* Duplicate card rows
* Remove cards
* Add sections
* Rename sections
* Reorder cards
* Reorder sections
* Mix cards from different decks

The final saved spread reflects the edited form, not only the original template.

## Templates and Mixed-Deck Readings

Templates define positions but do not assign decks.

Every generated card row begins without a selected card, allowing the user to choose any supported deck.

A template can therefore produce a mixed reading such as:

```text
Present — Sailor Moon Tarot
Challenge — Erotic Tarot
Advice — African Goddess Rising
Outcome — Heaven & Hell Oracle
```

The layout and deck selection remain independent.

## Adding a New Simple Template

Add a new object to `SPREAD_TEMPLATES`.

```js
{
  name: "Decision Spread",
  positions: [
    "Option One",
    "Option Two",
    "What I Am Missing",
    "Best Direction"
  ]
}
```

The template grid will calculate the card count automatically.

## Adding a New Sectioned Template

```js
{
  name: "Project Review",
  sections: [
    {
      name: "Current State",
      positions: [
        "What Is Working",
        "What Is Not Working"
      ]
    },
    {
      name: "Next Steps",
      positions: [
        "Priority",
        "Resource Needed",
        "Likely Outcome"
      ]
    }
  ]
}
```

The interface will display the number of cards and sections automatically.

## Template Requirements

Every template requires:

* A unique and understandable `name`
* Either a `positions` array or a `sections` array
* At least one card position

A sectioned template also requires:

* A name for every section
* A `positions` array inside every section

## Invalid Template Examples

### Missing Positions

```js
{
  name: "Incomplete Template"
}
```

This template has no positions to generate.

### Incorrect Section Format

```js
{
  name: "Broken Template",
  sections: [
    "Personality",
    "Timing"
  ]
}
```

Sections must be objects containing both `name` and `positions`.

### Empty Section

```js
{
  name: "Empty Section Template",
  sections: [
    {
      name: "Personality",
      positions: []
    }
  ]
}
```

This would create a section header without any card rows.

## Current Limitations

* Users cannot save new templates through the interface
* Templates must be added directly to the JavaScript source
* There is no template-editing screen
* Generic position names such as `Card 1` must be renamed manually
* Selecting a new template clears the unfinished spread form
* Templates do not assign default decks
* Templates do not include default tags
* Templates do not store instructions or descriptions
* There is no confirmation before replacing unfinished rows

## Possible Future Improvements

Potential additions include:

* User-created templates
* Save current spread as template
* Template descriptions
* Template categories
* Favorite templates
* Default tags
* Default deck assignments
* Template preview
* Confirmation before replacing an unfinished spread
* Import and export of custom templates
* Drag-and-drop template editing
* Template search
* Duplicate-template detection

## Related Pages

* [Spread Logger](Spread-Logger)
* [Architecture](Architecture)
* [Card Data Models](Card-Data-Models)
* [Search and Filtering](Search-and-Filtering)
* [Data Management](Data-Management)

---

[← Back to Home](Home)
