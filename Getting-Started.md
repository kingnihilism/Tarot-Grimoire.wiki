# Getting Started

[← Back to Home](https://github.com/kingnihilism/Tarot-Grimoire/wiki)

Marcy’s Deck Grimoire is a browser-based tarot and oracle reference and spread-tracking application built with HTML, CSS, and vanilla JavaScript.

The application runs entirely in the browser and does not require an account, server, installation process, or internet connection after the files have been downloaded.

## Open the Live Application

Use the hosted version of the project:

[Open Marcy’s Deck Grimoire](https://kingnihilism.github.io/Tarot-Grimoire/)](https://kingnihilism.github.io/Tarot-Grimoire/)

The application opens directly in a modern web browser.

## Run the Application Locally

To use the project without GitHub Pages:

1. Open the project repository.
2. Download `index.html`.
3. Open the downloaded file in Chrome, Firefox, Safari, or Edge.

Because the project is a self-contained static application, there is no build command or package installation.

## Clone the Repository

Developers can clone the project with Git:

```bash
git clone https://github.com/kingnihilism/Tarot-Grimoire.git
cd Tarot-Grimoire
```

Open `index.html` in a browser to launch the application.

## First Steps

### Browse a Deck

Use the navigation bar to open one of the five supported decks:

* Sailor Moon Tarot
* Erotic Tarot
* African Goddess Rising Oracle
* Kimbition Oracle
* Heaven & Hell Oracle

Each deck page contains a card reference, deck profile, and navigation tools for moving between suits, temples, or card groups.

### Search for a Card

Open **Card Lookup** to search across all five decks.

Search results can match:

* Card names
* Alternate or translated names
* Card meanings
* Themes
* African Goddess Rising keywords
* Kimbition keywords

Deck filters can be used to narrow the results.

### Add Personal Notes

Select a card to open its detail modal.

Personal notes save automatically in the browser. Notes are stored separately by deck so cards with matching names do not overwrite one another.

### Add Deck-Specific Major Arcana Meanings

Major Arcana cards from Sailor Moon Tarot and Erotic Tarot include editable upright and reversed meaning fields.

These fields allow the same traditional card to retain a different interpretation for each deck.

### Log a Spread

Open **Pull Tracker** and complete the following steps:

1. Enter the date, spread name, and question.
2. Choose a built-in template or add cards manually.
3. Add section headers when the spread contains multiple groups.
4. Select the deck, card, position, and orientation for each entry.
5. Add card-level notes.
6. Select one or more tags.
7. Write an overall synthesis.
8. Select **Log This Spread**.

Saved readings appear in Pull History.

## Review Saved Spreads

Pull History supports:

* Free-text search
* Deck filtering
* Tag filtering
* Sorting by date or number of cards
* Expandable spread entries
* Collapsible spread sections
* Editing
* Cloning
* Pagination

The **Card History Search** can also locate every saved spread containing a specific card.

## Back Up Application Data

All saved information is stored in the browser’s localStorage.

This includes:

* Spread history
* Card notes
* Favorites
* Deck-specific Major Arcana meanings
* Interface state

Use **Export Data** to download a JSON backup.

Use **Import Data** to restore the backup in another browser or after clearing browser storage.

## Important Storage Limitation

Application data is tied to the browser and device currently being used.

Data may be lost when:

* Browser storage is cleared
* Private browsing mode is used
* The application is opened in another browser
* The application is opened on another device

Export backups regularly to prevent data loss.

## Browser Support

The application is designed for current versions of:

* Google Chrome
* Mozilla Firefox
* Microsoft Edge
* Safari

No external fonts, content delivery networks, frameworks, or network requests are required.

## Next Pages

* [[Five-Deck System](https://github.com/kingnihilism/Tarot-Grimoire/wiki/Five-Deck-System)](Five-Deck-System)
* [[Card Data Models](https://github.com/kingnihilism/Tarot-Grimoire/wiki/Card-Data-Models)](Card-Data-Models)
* [[Spread Logger](https://github.com/kingnihilism/Tarot-Grimoire/wiki/Spread-Logger)](Spread-Logger)
* [[Spread Templates](https://github.com/kingnihilism/Tarot-Grimoire/wiki/Spread-Templates)](Spread-Templates)
* [[Data Management](https://github.com/kingnihilism/Tarot-Grimoire/wiki/Spread-Templates)](](Data-Management)
* [[Troubleshooting](https://github.com/kingnihilism/Tarot-Grimoire/wiki/Troubleshooting)](Troubleshooting)

---

[← Back to Home](https://github.com/kingnihilism/Tarot-Grimoire/wiki)