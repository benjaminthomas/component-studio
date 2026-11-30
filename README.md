# Component Studio

A skill for AI coding agents that runs the whole "real object → UI component" workflow from one command, so you don't have to retype the same prompt sequence every time. Works as a Claude Code plugin, and as a skill in Codex, Cursor, OpenCode, Gemini CLI, GitHub Copilot, Windsurf and other agents that support [Agent Skills](https://agentskills.io).

The idea: pick a real object, think about how your hand moves with it, and give that move to the part of a website that needs it. A rolodex you turn becomes a testimonials carousel; luggage tags you punch become a pricing table.

## What it does

Start it and it:

1. Checks the two skills it uses are installed (and offers to install them).
2. Asks three short rounds of questions, each with suggested answers you can click or pick by letter. Round 2's suggestions are written for your page, not generic.
3. Writes a brief to `components/.studio/brief.md` and can save it as a **preset** you rerun later.
4. Runs **Creative Components**: ideas → concept images → parallel build → browser checks → polish.
5. Runs **Dream Loop** on the components you pick: a realistic target image, then build → screenshot → judge until the score reaches 8/10.
6. Delivers a before/after board and an honest table of what's still weak.

It stops only where you must decide: which ideas to build, approving image costs, and which components go to Dream Loop.

### The questions

| Round | Questions |
|---|---|
| 1. The page | Page type (detected from your project when possible) · who visits · which UI patterns you need |
| 2. The ideas | 3 themes that suit your page · 3–4 starting objects as *object → move → pattern* · all-year or seasonal · how many to build |
| 3. How to make it | Rendering (3D / 2.5D / physical) · concept images · builder effort · Dream Loop on or off, with a time budget |

## Install

**Claude Code (as a plugin):**

```
/plugin marketplace add benjaminthomas/component-studio
/plugin install component-studio@component-studio
```

**Codex, Cursor, OpenCode, Gemini CLI, GitHub Copilot, Windsurf and other Agent Skills agents:**

```
npx skills add benjaminthomas/component-studio --skill component-studio -g
```

The [`skills` installer](https://github.com/vercel-labs/skills) detects which agents you have and puts the skill in each one's folder. Pick specific ones with `-a codex cursor opencode`. Leave out `-g` to install into the current project only. Needs Node 22.20+.

**Without the installer:** copy `skills/component-studio/` into your agent's skills folder:

| Agent | Project folder | Global folder |
|---|---|---|
| Claude Code | `.claude/skills/` | `~/.claude/skills/` |
| Codex | `.agents/skills/` | `~/.agents/skills/` |
| Cursor | `.agents/skills/` | `~/.cursor/skills/` |
| OpenCode | `.agents/skills/` | `~/.config/opencode/skills/` (also reads `~/.claude/skills` and `~/.agents/skills`) |
| Gemini CLI | `.agents/skills/` | `~/.gemini/skills/` |
| GitHub Copilot | `.agents/skills/` | `~/.copilot/skills/` |

On first run it offers to install the two skills it depends on:

- [Creative Components](https://github.com/madebysourasith-sudo/creative-components-skill) by Made by Sourasith (MIT)
- [Dream Loop](https://github.com/achimala/dream-loop) by @anshuc / achimala (MIT)

Install Dream Loop from its original repo. Some skill-directory mirrors copy only `SKILL.md` and leave out the workflow files it needs.

## Start it

Start a new session after installing (skills load at start), then:

| Agent | Type |
|---|---|
| Claude Code, Cursor and most others | `/component-studio` |
| Codex | `$component-studio` |
| OpenCode | `@component-studio` |
| Any agent | "run the component studio workflow" |

To test local changes in Claude Code without installing: `claude --plugin-dir ~/path/to/component-studio`.

## Needs

- Node 22+, Google Chrome, Python 3 with Pillow, ffmpeg (demo videos only)
- An image-generation tool for concept images and Dream Loop (e.g. Codex's built-in one, Higgsfield, Nano Banana, GPT Image). Without one, ideas are described in text and Dream Loop is skipped unless you supply target images.

## Presets

Saved in your project at `components/.studio/presets/<name>.md`. Commit them to share a setup with the team, then start Component Studio and pick the preset to skip the questions.

## How it adapts to each agent

| If the agent has no… | It does this instead |
|---|---|
| Multiple-choice question tool | Asks each round as a numbered list with lettered suggestions; reply like `1b 2a 3a,c` |
| Subagents | Builds components one at a time, and runs the Dream Loop judge as a separate step |
| Image tool | Describes concepts in text; Dream Loop needs target images you supply |

## Updating

- **Claude Code:** `/plugin marketplace update component-studio`, then restart.
- **Other agents:** run the same `npx skills add …` command again, or `npx skills update`, then start a new session.

## Good to know

- Dream Loop's README says it has only been tested with GPT-6 Astra in Codex. Component Studio always asks for its **Pro workflow** (independent judge, 8/10 exit).
- Without a time budget Dream Loop keeps looping until it hits 8/10, which can use a lot of tokens. The recommended answer sets 30 minutes per component.
- Creative Components' scripts and fix rounds were written for Claude Code. In other agents, Component Studio's fallbacks cover those steps, so results may be slower or rougher.
- Tested so far in Claude Code only. Reports from Codex, Cursor and OpenCode are welcome.
- Based on the video [How I Design UI Nobody Has Seen Before (Claude Skill)](https://www.youtube.com/watch?v=67VRBFpwims).

## License

MIT
