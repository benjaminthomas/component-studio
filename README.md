# Component Studio

A Claude Code plugin that runs the whole "real object → UI component" workflow from one command, so you don't have to retype the same prompt sequence every time.

Type `/component-studio` and it:

1. Checks the two skills it uses are installed (and offers to install them).
2. Asks a few questions: the page, the UI patterns you need, the theme, how many, rendering style, images, effort, and whether to polish with Dream Loop.
3. Writes a brief to `components/.studio/brief.md` and can save it as a **preset** you rerun later.
4. Runs **Creative Components**: ideas → concept images → parallel build → browser checks → polish.
5. Runs **Dream Loop** on the components you pick: a realistic target image, then build → screenshot → judge until the score reaches 8/10.
6. Delivers a before/after board and an honest table of what's still weak.

It stops only where you must decide: which ideas to build, approving image costs, and which components go to Dream Loop.

## Install

**Claude Code (as a plugin):**

```
/plugin marketplace add benjaminthomas/component-studio
/plugin install component-studio@component-studio
```

**Codex, Cursor, Gemini CLI, GitHub Copilot, OpenCode, Windsurf and other Agent Skills agents:**

```
npx skills add benjaminthomas/component-studio --skill component-studio -g
```

The [`skills` installer](https://github.com/vercel-labs/skills) detects which agents you have and puts the skill in each one's folder. Pick specific ones with `-a codex cursor`. Leave out `-g` to install into the current project only. Needs Node 22.20+.

Then start a new session and type `/component-studio` (in Codex: `$component-studio`; in OpenCode: `@component-studio`; in any agent you can also just ask for "the component studio workflow").

**Without the installer:** copy `skills/component-studio/` into your agent's skills folder, e.g. `~/.agents/skills/` (Codex), `~/.cursor/skills/` (Cursor), or `.agents/skills/` in a project (most agents).

On first run it offers to install the two skills it depends on:

- [Creative Components](https://github.com/madebysourasith-sudo/creative-components-skill) by Made by Sourasith (MIT)
- [Dream Loop](https://github.com/achimala/dream-loop) by @anshuc / achimala (MIT)

Install Dream Loop from its original repo. Some skill-directory mirrors copy only `SKILL.md` and leave out the workflow files it needs.

## Needs

- Node 22+, Google Chrome, Python 3 with Pillow, ffmpeg (demo videos only)
- An image-generation tool connected to Claude for concept images and Dream Loop (e.g. Higgsfield, Nano Banana, GPT Image). Without one, ideas are described in text and Dream Loop is skipped unless you supply target images.

## Presets

Saved in your project at `components/.studio/presets/<name>.md`. Commit them to share a setup with the team, then run `/component-studio` and pick the preset.

## Other agents

The skill adapts to what each agent can do:
- **No multiple-choice tool:** questions come as a numbered list with lettered suggestions; reply like `1b 2a 3a,c`.
- **No subagents:** components are built one at a time instead of in parallel, and the Dream Loop judge runs as a separate step.
- **No image tool:** concepts are described in text, and Dream Loop needs target images you supply.

Codex has built-in image generation; most other agents need an image tool connected.

## Good to know

- Dream Loop's README says it has only been tested with GPT-6 Astra in Codex. This plugin always runs its **Pro workflow** (independent judge, 8/10 exit) when Claude is in charge.
- Without a time budget Dream Loop keeps looping until it hits 8/10, which can use a lot of tokens. The recommended answer sets 30 minutes per component.
- Based on the video [How I Design UI Nobody Has Seen Before (Claude Skill)](https://www.youtube.com/watch?v=67VRBFpwims).
