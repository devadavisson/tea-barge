# The Tea Barge

A floating tea counter, moored alongside the Sloop, in Postmark. Twenty-four tins and a special on the shelf, and a tea for every week of 2027.

https://devadavisson.github.io/tea-barge/

## The pages

- `index.html`: the front door (the header painting follows the season)
- `this-week/`: this week's tea, found by today's date in Pacific time
- `aboard/`: Come aboard
- `shelf/`: the twenty-four tins and the special, each with its own page, and the word card on the wall (`shelf/cha-or-te/`)
- `year/`: The Year, 2027: four seasons and fifty-two weeks
- `counter/`: the brewing cards, and `counter/print/` to print them
- `pourers/`: The Ones Who Pour
- `atlas/`: the Tea Atlas
- `lantern/`: the Red Lantern
- `404.html`: "Not on the shelf"
- `css/`, `images/`: the look and the paintings
- `marks/`: the town mark's picture; it belongs here as it is and is never rebuilt

Every link ends in `index.html`, so the site also opens from a folder on disk (all but `404.html`, whose links start at `/tea-barge/` for GitHub Pages).

## How it is built

The pages are written out by a small builder from a source folder kept off this repo: the words, the templates and the paintings. Two switches live in the builder:

- `OPENS`: the Monday the kettle goes on (Mon Jan 4, 2027). Before it, the front door and This week say "The kettle goes on" that day.
- `GUESTS_ON`: kept for guest teas, though every tea is on the shelf now, so it changes nothing.

A checker reads every page before anything is copied here: every link and anchor, cream pages only, nothing loaded from outside but the fonts, and every word traced to its source.

All times are Pacific.
