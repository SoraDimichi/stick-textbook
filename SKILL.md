---
name: stick-textbook
description: Use when the user wants to learn a topic, paper or codebase as a textbook of animated stick-figure lessons; when they say "start a textbook", "next chapter", "do chapter N", "grill me", or "add it to the textbook"; or when they ask a question while studying a chapter of an existing textbook.
---

# Stick textbook

The user learns one chapter at a time. Every chapter goes through the same **loop**:
1. Watch animated stick-figure scenes on one lesson page.
2. Answer a **grill**, a quiz that goes on until they pass.
3. Keep a chapter note with the explanation and their own answers.

The textbook is a teacher that adapts: every confusion of the user makes the book better.

## Set up a new textbook

1. **Ask** for the topic and its source (a codebase, a paper, docs), the folder for the notes inside their Obsidian vault, and the programming language the user reads best.
2. **Check the dependencies.** If a required skill is missing, give the user its install command and wait.

   | Skill | Required | Source | Install |
   |---|---|---|---|
   | `stick-scene` | yes: it makes and checks the scenes | github.com/nilbuild/stick-scene | `npx skills add nilbuild/stick-scene` |
   | `grilling` | yes: it runs the quiz rounds | github.com/mattpocock/skills | `npx skills add mattpocock/skills --skill grilling` |
   | `obsidian:obsidian-markdown` | yes: load it before every note write | github.com/kepano/obsidian-skills | `/plugin marketplace add kepano/obsidian-skills`, then `/plugin install obsidian@obsidian-skills` |

   The Claude Code plugin `stick-textbook@stick-textbook` installs all three as plugin dependencies. Then their names can carry a plugin prefix, such as `grilling:grilling`.

   An artifact publisher (`claude-artifacts` or `Artifact`) is optional. Without one, the lesson page stays a local file.
3. **Read the source**, then propose the chapter list. Shape it **map first**:
   - chapter 1 is the whole system at a high level: every part, what it is for, how the parts connect. It ends in one map that names the chapter of each part.
   - every later chapter zooms into one part of that map
   
   Agree on the list with the user.
4. **Create** `<notes folder>/<textbook-slug>/` with the layout below. Pick a short `<prefix>` for picture names: Obsidian finds pictures by name in the whole vault, so the names must be unique. Write the index with every chapter `planned` (see `reference/notes.md`), and start the lesson page from `templates/lessons.html` (see `reference/lesson-page.md`).

```
00 <Title>.md          the index           lessons.html            the lesson page source
NN <Chapter>.md        one note a chapter  scenes/stick.js         stick-scene runtime
images/<prefix>-chNN-<name>.png            scenes/<prefix>-kit.js  shared props and colours
tools/                 scripts that compute every number           scenes/chNN-<name>.js
```

## The loop for one chapter

| # | Step | Done when |
|---|---|---|
| 1 | **Ground** | Every fact of the chapter comes from the source, read now. |
| 2 | **Plan** | One idea per section, at most one scene per idea. You have a list of what this chapter simplifies and what earlier simplification it corrects. |
| 3 | **Numbers** | A script in `tools/` printed every number the chapter shows. |
| 4 | **Scenes** | Every scene, made with the `stick-scene` skill, passed its contact sheet and its motion check. |
| 5 | **Page** | The chapter is a section of the one lesson page, checked in light and dark mode, and republished to the same link (`reference/lesson-page.md`). |
| 6 | **Watch** | You gave the user the link with `#chN`, and they came back. |
| 7 | **Grill** | With the `grilling` skill, a whole round ended ✅, retries included (see Grill). |
| 8 | **Note** | The chapter note has every section of `reference/notes.md`, with the user's answers word for word. |
| 9 | **Index** | Status, wikilink, chain of ideas, cheat sheet and simplifications are updated. |
| 10 | **Next** | You asked "Next chapter?". |

The note comes after the grill because it keeps the user's answers. When the user asks to build several chapters in a row, run steps 1 to 6 for each. Then grill them together, and write the notes after that.

## Teaching rules

These apply to every scene, page and note.

- **What and why first.** A new concept opens with one sentence: what it is, and why it exists. Mechanics come after.
- **Small before real.** Start with the smallest example (2 inputs, whole numbers) and an everyday picture (a balance, a judge, a ruler). Then show the real sizes and the real numbers.
- **One word per thing.** Every word means one thing in the whole book. If a word has two meanings, rename one, and say so in a callout.
- **Simplified on purpose.** Mark each simplification where you make it, and name the chapter that refines it.
- **Labelled diagrams.** Explain a mechanism with a generated SVG that has names and values on its parts, not with a screenshot.
- **Code beside code.** Show the source code, then the same code in the user's language, then a table that explains each line.
- **Computed, never typed.** A script in `tools/` computes every number in a worked example or a quiz. For a codebase, the script runs the real code. One safe way: a git worktree with one extra test that prints the values, removed at the end.
- **Technical Globish.** Short sentences, plain words, no idioms. Keep identifiers exact.

## Grill

Load the `grilling` skill and use its rounds of numbered questions. This skill changes two of its rules, because here the grill is a quiz:
- **Hide the answers.** Replace its "recommended answer" line with nothing. The user sees an answer only after they reply.
- **Rounds of 5 to 7 questions** about the chapter.

1. **Open** with the "To repeat" items from earlier notes, then the new questions. Mix the kinds: compute a small example, explain why, true or false, predict what the code does.
2. **Verdict** for each answer: ✅, ½ or ❌, with one line why. Read voice-typed or broken answers kindly, for their meaning.
3. **For each ½ or ❌:** first explain with a small example. Then ask a **retry** of the same kind with new numbers. Repeat until ✅.
4. **Pass forward:** sometimes the user states the rule right but skips the arithmetic, or asks to move on. Then record "passed forward", add it to the note's "To repeat" list, and go on.
5. **Next round:** aim it at what went wrong. The chapter is passed when one whole round ends ✅.

Keep every question, the user's answer in their words, the verdict and the retries for the note.

## Extend while you learn

A question or a wrong answer shows a gap in the book. Fill the gap at once:

1. **Answer** in the chat, short, with a small example.
2. **Add** the missing piece as its own section in the chapter body on the page (republish). Add it to the note too, if the note exists.
3. **Back-fill** an earlier chapter when the gap comes from its simplification. Open this chapter with "What chapter N simplified".
4. **Record** the question under "Questions I asked".
5. **Tell** the user in one line what you added and where.

When the user finds a real mistake in the book, say so plainly, fix it, and thank them.

## Before you report a step as done

- Each number on the page and in the quiz comes from a `tools/` script.
- Each scene passed the contact sheet and the motion check.
- The page change is in the local `lessons.html`, and the same link was republished.
- You loaded `obsidian:obsidian-markdown` before each note write.
- Each answer you gave in the chat is also in the book.
