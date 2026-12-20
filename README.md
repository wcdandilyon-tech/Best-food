# Best-food

A small app for keeping a list of the favorite foods we've had, so we never forget them.

## What it does

- **Add a food**: what it was, a 1–5 star rating, type (main, dessert, drink…), where you had it, when, notes, and whether you'd eat it again.
- **Find it again**: search across names, places and notes; filter by type; sort by newest, top rated or A to Z.
- **Pick one for me**: suggests a random favorite (4+ stars that you'd eat again) when you can't decide.
- **Edit or delete** any entry, with undo after a delete.
- **Copy list** puts the current list on the clipboard as plain text.

## Running it

It's a single file with no build step: open `index.html` in a browser. Opened this way, the list is saved in that browser on that device (`localStorage`).

When the page is published as a claude.ai artifact, the list is saved to the page itself instead, so it is the same on every device and for anyone the page is shared with.
