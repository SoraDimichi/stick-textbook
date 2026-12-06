# Notes: the chapter note and the index

Load the `obsidian-markdown` skill before every write to a note: the index, a chapter note, and every later fix or back-fill. Write lean Obsidian markdown: properties, callouts, wikilinks, embeds. Write every note in technical Globish: short sentences, plain words, exact identifiers.

## Chapter note

Path: `<textbook folder>/NN <Chapter title>.md`. Sections, in this order:

1. **Properties:** `tags`, `aliases`, `chapter`, `status`, `lesson` (`"[[lessons.html]]"`), `created`. Status is `done` after the grill, `written, not quizzed` before it.
2. `# Chapter N. Title`, then one line `Back: [[…]] · Up: [[00 …]] · Next: [[…]]`.
3. `> [!abstract] In one minute`: 3 to 5 bullets. Mark the one key idea with `==highlight==`.
4. `> [!tip] Watch the scenes first`: `[[lessons.html|Open the lesson page]]`, then the section of chapter N.
5. `> [!warning] What chapter N simplified`: only when this chapter corrects an earlier simplification.
6. "On the map": one line that places the chapter on the map of chapter 1.
7. The body: one `##` section per idea, each with its scene still (`![[<prefix>-chNN-name.png]]`), tables, code, and "Simplified on purpose" callouts where the simplification happens.
8. A **worked example** with every number, when the chapter has numbers. Name the `tools/` script that computed it.
9. `## Check yourself`, then `### While learning`, then `### Final grill, round 1`, `round 2`, …
   Each question is a folded callout `> [!question]- Qn. …`. Inside it put:
   - the answer
   - `My answer: "…"` in the user's own words, and the verdict (✅, ½ or ❌) with one line why
   - every retry, with its answer and verdict
   
   End the section with `> [!todo] To repeat at the start of the next grill` when anything was passed forward.
10. `## Questions I asked`: one folded `> [!faq]-` callout per question, with the user's words and the short answer, and where the answer now lives in the chapter.
11. `## Words from chapter N`: a table of each word and its meaning. Use one word per thing across the whole book.
12. `## See also`: wikilinks, source files, `tools/` scripts.

Pictures: export scene stills with the stick-scene `frames.mjs` (one frame, `--fw 600`), and SVG figures with a headless-browser screenshot in the light theme. Save them as `images/<prefix>-chNN-<name>.png`.

## Index

Path: `<textbook folder>/00 <Textbook title>.md`. Sections:

- **Properties:** `tags`, `aliases`, `lesson` (`"[[lessons.html]]"`), `code` or `source`, `created`.
- One paragraph: what the book teaches. Chapter 1 is the map, and every later chapter zooms into one part.
- `> [!info] How every chapter is made`: watch the scenes, answer the quiz, keep the note.
- **Chapters:** a table with the columns #, Chapter (a wikilink once the note exists), Source, and Status (`done`, `written, not quizzed`, `planned`).
- **The chain of ideas:** one line per chapter that is done.
- **Cheat sheet:** the whole topic so far in one code block. Update it every chapter.
- **Simplified on purpose:** a table of each simplification, where it is made, and where it is explained.
- **Colour code of the scenes.**
- **Files in this folder.**
- **See also.**

Update the index after every chapter note: status, wikilink, chain, cheat sheet, simplifications.
