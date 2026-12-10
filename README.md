# Arcade

Browser games, published with GitHub Pages.

## How the site is laid out

- `index.html` is the homepage, with a list of the games.
- `games/` has one folder per game. Each folder has the game's `index.html` in it.

## Adding a game

1. Make a new folder inside `games/`, named in lowercase with hyphens, like `games/my-new-game/`.
2. Put the game's HTML file in that folder and name it `index.html`.
3. In the top-level `index.html`, copy one of the `<li> ... </li>` blocks. In the copy, change the link (`games/my-new-game/`), the title, the description and the note.
4. To give the new game its own colors, copy one of the `.g-...` lines in the `<style>` section, rename it, and change `--fill` (the button and highlight color) and `--on` (the text color on top of it).
5. Commit your changes. The site updates a minute or two later.

## Changing the site name

The name "Arcade" appears in `index.html` in three places: `<title>`, `og:title`, and the `<h1>` near the top. Search the file for "Arcade" and replace each one.
