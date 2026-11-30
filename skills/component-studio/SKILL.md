---
name: component-studio
description: Guided workflow for original, tactile web UI components made from real-world objects. Asks a short set of questions with suggested answers, turns them into a brief, saves it as a reusable preset, then runs the creative-components skill (ideas, concept images, build, verify, polish) and the dream-loop skill (realistic polish against a target image) in order, stopping only where the user must decide. Use when the user types /component-studio, $component-studio or @component-studio, asks to "start a component session", "run the component workflow", "make creative components with the full workflow", or names a saved component preset.
---

# Component Studio

You run a fixed sequence so the user never has to retype it:

**Questions → brief → ideas → concept images → build → verify → polish → Dream Loop → deliver.**

You orchestrate. The two skills below do the real work; follow their instructions once loaded and do not rewrite them. Talk to the user in their language.

This skill works in any agent that supports Agent Skills (Claude Code, Codex, Cursor, Gemini CLI, GitHub Copilot, OpenCode, Windsurf and others). Where it says "if you can", use the closest feature your agent has; see "Capabilities" at the end.

## 0. Check the two skills are installed

You need the skills `creative-components` and `dream-loop`. Check whether your agent already lists them, or look for `<name>/SKILL.md` in your agent's skills folders (project and global), for example:

| Agent | Project folder | Global folder |
|---|---|---|
| Claude Code | `.claude/skills/` | `~/.claude/skills/` |
| Codex | `.agents/skills/` | `~/.agents/skills/` |
| Cursor | `.agents/skills/` | `~/.cursor/skills/` |
| Gemini CLI | `.agents/skills/` | `~/.gemini/skills/` |
| GitHub Copilot | `.agents/skills/` | `~/.copilot/skills/` |
| OpenCode | `.agents/skills/` | `~/.config/opencode/skills/` |

If one is missing, install it from its original repo with the cross-agent installer (it detects which agents are installed and puts the skill in the right folder). Show the command and ask before running it:

```
npx skills add madebysourasith-sudo/creative-components-skill --skill creative-components -g
npx skills add achimala/dream-loop --skill dream-loop -g
```

Do not install Dream Loop from skill-directory mirrors: some copy only `SKILL.md` and drop the `references/` workflow files it needs. After installing, tell the user to start a new session (skills load at start), then stop.

Also check the local tools creative-components needs: `node --version` (22+), Google Chrome (or `CHROME_BIN`), `python3 -c "import PIL"`, `ffmpeg -version` (only for demo videos). Report anything missing in one line; carry on unless Node or Chrome is missing.

## 1. Preset or new brief

Presets live in `components/.studio/presets/<name>.md` in the current project (commit them to share with the team).

- If the user named a preset, or presets exist, offer them first as a question: each preset as an option, plus "New brief". A chosen preset skips to step 3 (show it, ask "run as is, or change something?").
- Otherwise go to step 2.

## 2. Questions

Ask every question as a choice with 2–4 suggested answers, one question per topic. Never bundle several questions into one sentence. The user can always type their own answer.

- If your agent has a multiple-choice question tool (Claude Code `AskUserQuestion`, or your agent's equivalent), use it, one round per call.
- Otherwise send one round as a numbered list, each question with lettered options and the recommended one marked, and tell the user they can reply like `1b 2a 3a,c` or in their own words. Wait for the answer before the next round.

Before asking, look for clues in the current project (README, `package.json` name and description, page titles, existing copy). If you find the brand or page, offer it as the first option, marked "(Detected)".

**Round 1: the page**
1. *Page type*: Detected page (if any) · SaaS / product landing page · Shop or product page · Portfolio or agency site · Event or campaign page
2. *Visitors*: First-time visitors deciding to sign up · Shoppers comparing options · Existing customers or members · Clients or recruiters judging the work
3. *UI patterns needed* (several allowed): Hero / headline · Cards or carousel · Pricing or checkout · Forms, inputs or buttons. (Their own answer covers nav, testimonials, loaders, steppers, toasts, empty states…)

**Round 2: the ideas.** Write these suggestions yourself from the Round 1 answers; they must fit that page, not be generic.
1. *Theme*: 3 themes that suit the page and its visitors (e.g. for a coffee shop: café counter, vintage kitchen, roastery tools), plus "Surprise me". Put your best fit first with "(Recommended)" and say why in a few words.
2. *Objects to start from* (several allowed): 3–4 real objects from the themes above whose movement matches a chosen UI pattern, each written as *object → move → pattern* (e.g. "Luggage tags → swing and punch → pricing"). Skip anything in creative-components' `references/inventory.md`.
3. *Lifespan*: Must work all year (Recommended) · Seasonal is fine
4. *How many to build*: 3 (Recommended) · 1 · 5 · Let me pick from the ideas

**Round 3: how to make it**
1. *Rendering*: Let the skill pick per object (Recommended) · True 3D (three.js) · 2.5D paper, labels, photographic materials · Physical, non-3D (liquid, fabric, ink, light)
2. *Concept images*: Generate them, quote the price first (Recommended) · No images, describe each idea in 3 lines
3. *Effort for builders*: High (Recommended) · Medium (faster, rougher first round)
4. *Dream Loop polish*: Yes, loop until the judge scores 8/10 · Yes, with a 30-minute budget per component (Recommended) · No, stop after the creative-components polish

Dream Loop needs an image-generation tool. If none is available and the user chose Dream Loop, say so now and offer: connect one, supply their own target images, or skip Dream Loop.

## 3. Brief

Fill `references/brief-template.md` with the answers and write it to `components/.studio/brief.md`. Show it, then ask as a choice: Run it (Recommended) · Edit something · Run and save as a preset. When saving, ask for a short preset name (kebab-case) and copy the brief to `components/.studio/presets/<name>.md`.

## 4. Stages 1–5: creative-components

Load the `creative-components` skill and give it the brief as the request: *"Use the brief in components/.studio/brief.md."* Let it run its own steps. Keep its stop points; they are the user's decisions:

- **Ideas:** the user picks which to build. Respect the brief's count and lifespan when it marks favourites.
- **Concept images:** price first, generate only after a yes (or within a budget in the brief).
- **Build / verify / polish:** creative-components builds with parallel helper agents and sends fixes back to the same helper. Follow "Capabilities" below for what to do if your agent can't. Builders use the brief's effort where your agent lets you set it. Use your strongest model for heavy true-3D or three.js scenes, a fast strong model for the rest.

At the end of its polish rounds, show the board and ask as a choice which components go to Dream Loop: all (Recommended) · pick some · none.

## 5. Stage 6: Dream Loop

Skip if the brief says no. For each chosen component, load the `dream-loop` skill with this request (fill the brackets):

> Use the Pro workflow. The product is the existing component `components/<file>.html`. Screenshot its current state and use it as the baseline for the target image, so the target refines it rather than diverging. Make the objects and materials look real: <materials from the brief>. Keep the layout, copy, CONFIG, events and accessibility exactly as they are. Keep working files in `.dream-loop/<component-slug>/` instead of `.dream-loop/`. Time budget: <from the brief, or none>. Target: 60 fps on a laptop.

Notes:
- Always say "Pro workflow". Otherwise Dream Loop chooses by ChatGPT subscription tier, which may not apply; Pro is the mode with the independent judge and the 8/10 exit.
- If your agent has subagents, run up to 3 components at once, one per component, each with its own `.dream-loop/<slug>/` folder; more fight over the GPU during screenshots. If not, do them one after another, and run the judge as a separate, fresh step: judge only from the two screenshots and the rubric, not from what you remember building.
- Before starting, copy each file to `<file>-pre-dream.html` with `cp -n`, so the user can compare.
- Make sure `.dream-loop/` is in `.gitignore`.
- With no time budget Dream Loop loops until the score reaches 8 and can use many tokens. Say this once before starting.

## 6. Deliver

- A before/after board (`board.py --pairs` from creative-components) of pre-Dream-Loop vs final, with each judge score.
- A table: component · UI pattern · file · score · what is still weak (honest).
- Remind the user to add the new components to creative-components' `references/inventory.md`, so future ideas stay new. Offer to do it.
- If the brief was not saved as a preset, offer once.

## Capabilities

Use what your agent has; never stop just because a feature is missing.

| Needed | If you have it | If you don't |
|---|---|---|
| Multiple-choice questions | Your question tool | Numbered list with lettered options, as in step 2 |
| Subagents / parallel helpers | Run builders and the Dream Loop judge as subagents | Build components one at a time yourself; run the judge as a separate fresh step |
| Send fixes back to the same helper | Message that helper again (Claude Code: `SendMessage`) | Fix the component yourself, using the numbered review list |
| Image generation | Built-in tool or a connected one (Codex image gen, Higgsfield, Nano Banana, GPT Image…) | Text concepts in step 2; Dream Loop only with user-supplied target images |
| Shell + Node + Chrome | Run creative-components' scripts (`ctest.mjs`, `board.py`) | Ask the user to run them, or check in your built-in browser if you have one |
