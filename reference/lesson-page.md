# The lesson page

One HTML page per textbook: `lessons.html` in the textbook folder. Each chapter is a section of it with the anchor `#chN`. The page stays a local file. The notes link to it with `[[lessons.html]]`, and Obsidian opens it in the browser.

## Start it

Copy `templates/lessons.html` from this skill to `<textbook folder>/lessons.html`. It holds:
- the base styles, with light and dark themes through CSS variables
- the header with the chapter list
- one empty chapter
- the Play button and time slider under each scene

The player script increases `el.v.n` when a play ends, so scenes that change with each play (`S.n`) show their next version.

Replace the `UPPER CASE` placeholders. Copy the runtime of the `stick-scene` skill (`runtime/stick.js`) to `scenes/stick.js`.

## Shape of a chapter

- `<section class="chapter" aria-labelledby="chN">` with a header: the eyebrow, `<h2 id="chN">`, and one "On the map" line.
- One `<figure>` per idea:
  - when the idea has a scene: `<div class="stage"><stick-scene scene="chNN-name" play="idle" no-font></stick-scene></div>`
  - always: a `<figcaption>` with `<h3><small>N.M</small> Title</h3>` and the text
- Tables use `class="t"`, numbers use `td.num`, code uses `<pre class="listing">`, and side notes use `<div class="remember">`.
- Labelled SVG diagrams go in `<figure class="netpic">`. Generate them with a script in `tools/`. Colour them only with the theme variables (`var(--ink)`, `var(--muted)`, `var(--surface)`, `var(--weight-ink)`, …). A hard-coded `#fff` disappears in dark mode.
- The chapter ends with a `Words from chapter N` glossary (`<dl class="glossary">`).
- Load the scripts at the end of the page, in this order: `scenes/stick.js`, then `scenes/<prefix>-kit.js`, then the scene files, then the player.
- In the header list, mark the current chapter `aria-current="step"`, finished chapters `class="done"`, and future chapters `class="later"` with no link.

## Check the page

Open the page in a headless browser and check three things:
- there are no console errors
- every `<stick-scene>` has its scene registered
- each new figure looks right in light and in dark mode (`colorScheme`)

## Open it

Tell the user to open `lessons.html` from the index or the chapter note, then go to the section of the chapter. Every change goes into this one file: a new chapter, every "extend while you learn" addition, and every back-fill.
