# stick-textbook

An agent skill that turns any topic, paper or codebase into a textbook that you learn one chapter at a time:

- **watch** animated stick-figure scenes on one lesson page,
- **answer** a quiz that goes on until you pass,
- **keep** an Obsidian note with the explanation and your own answers.

The textbook adapts to you. When you ask a question or give a wrong answer, the agent answers it, then adds the missing piece to the lesson page and to your note.

## How one chapter works

| # | Step | What happens |
|---|---|---|
| 1 | Ground | The agent reads the source. No fact comes from memory. |
| 2 | Plan | One idea per section, at most one scene per idea. |
| 3 | Numbers | A script in `tools/` computes every number. For a codebase, the script runs the real code. |
| 4 | Scenes | Animated stick-figure scenes, checked frame by frame and for smooth motion. |
| 5 | Page | The chapter becomes a section of one lesson page, with a Play button and a slider under each scene. |
| 6 | Watch | You get the link and watch. |
| 7 | Grill | Rounds of questions. Each answer gets a verdict: ✅, ½ or ❌. A wrong answer gets an explanation, then a retry. |
| 8 | Note | An Obsidian note keeps the explanation, the pictures, and your answers word for word. |
| 9 | Index | The book's index gets the status, the chain of ideas and a cheat sheet. |
| 10 | Next | "Next chapter?" |

## Teaching rules

- **Map first.** Chapter 1 shows the whole system at a high level. Every later chapter zooms into one part of that map.
- **What and why first.** Each concept opens with one sentence: what it is, and why it exists.
- **Small before real.** First the smallest example with whole numbers and an everyday picture. Then the real sizes.
- **One word per thing.** A word never means two things in the same book.
- **Computed, never typed.** Every number in an example or a quiz comes from a script.
- **Code beside code.** The source code, the same code in the language you read best, and a table that explains each line.
- **Technical Globish.** Short sentences and plain words, easy to read for anyone who reads English as a second language.

## Install

The skill needs three other skills:

| Skill | What it does here |
|---|---|
| [stick-scene](https://github.com/nilbuild/stick-scene) | makes and checks the animated scenes |
| [grilling](https://github.com/mattpocock/skills) | runs the quiz rounds |
| [obsidian-markdown](https://github.com/kepano/obsidian-skills) | writes the notes as Obsidian markdown |

### Without npm: Claude Code plugin

One command installs the skill and its three dependencies. In Claude Code 2.1.275 or later:

```
/plugin install stick-textbook --marketplace SoraDimichi/stick-textbook
```

In earlier versions, add the marketplace first:

```
/plugin marketplace add SoraDimichi/stick-textbook
/plugin install stick-textbook@stick-textbook
```

`.claude-plugin/marketplace.json` lists the dependencies. Each one comes from its own repository.

### With npm: the skills CLI

The [skills CLI](https://github.com/vercel-labs/skills) works with many agents, but it does not install dependencies. Install each skill yourself:

```sh
npx skills add nilbuild/stick-scene
npx skills add mattpocock/skills --skill grilling
npx skills add SoraDimichi/stick-textbook
```

The Obsidian skills come as a Claude Code plugin: `/plugin marketplace add kepano/obsidian-skills`, then `/plugin install obsidian@obsidian-skills`.

Or copy this folder to `~/.claude/skills/stick-textbook/`.

An artifact publisher (for example a `claude-artifacts` server) is optional. With one, the lesson page gets a link that stays the same for the whole book. Without one, the page is a local HTML file.

## Use

Ask your agent, for example:

- "Start a textbook about the training code in this repo."
- "Next chapter."
- "Grill me."
- "Why is the bias added and not multiplied?" while you study a chapter.

At the start, the agent asks for the topic and its source, a folder in your Obsidian vault, and the programming language you read best.

## What a textbook folder looks like

```
<your vault>/<textbook>/
  00 <Title>.md                  the index
  01 <Chapter>.md                one note per chapter
  lessons.html                   the lesson page
  scenes/                        stick-scene runtime, shared props, one file per scene
  images/<prefix>-chNN-*.png     scene stills for the notes
  tools/                         scripts that compute every number
```

## Files in this repo

- `SKILL.md`: the steps of the loop, the teaching rules, the grill.
- `reference/notes.md`: the format of the chapter note and the index.
- `reference/lesson-page.md`: the lesson page and how to publish it.
- `templates/lessons.html`: a starter lesson page with light and dark themes and the scene player.
- `.claude-plugin/marketplace.json`: the Claude Code plugin and its dependencies.

## License

MIT
