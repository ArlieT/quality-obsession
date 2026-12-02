# quality-obsession

Rules that make coding agents (and people) sweat the details of a product's UI, speed and feel.
Drop it into any app. Works with Claude Code via `CLAUDE.md` / `AGENTS.md`; the text is plain Markdown, so any agent can read it.

The idea, borrowed from teams like Linear: quality is thousands of small decisions, made on purpose, by people who use the product. This repo turns that into things an agent can follow and a reviewer can check.

## What is in here

| File | Use |
|---|---|
| `snippets/CLAUDE.snippet.md` | Paste into the app's `CLAUDE.md`: the UI quality bar, taste log, product opinions |
| `snippets/AGENTS.snippet.md` | Paste into `AGENTS.md`: the "done means screenshots" rule |
| `docs/ui-quality-bar.md` | The full checklist the snippet points to |
| `docs/speed.md` | Speed as quality: optimistic updates, no spinners you can avoid |
| `templates/taste-log.md` | One line per "I don't like X" decision. The most valuable file over time |
| `templates/field-notes.md` | What the owner noticed using the app for real (dogfooding) |
| `templates/product-opinions.md` | The few product opinions agents must not undo |
| `templates/polish-lane.md` | A standing polish lane for the task queue |
| `skills/quality-pass/SKILL.md` | A Claude Code skill: run one quality pass on a screen |

## Adopt it in an app (10 minutes)

1. Copy `docs/` and `templates/` into the app's `docs/quality/` folder.
2. Paste `snippets/CLAUDE.snippet.md` into `CLAUDE.md` and `snippets/AGENTS.snippet.md` into `AGENTS.md`. Fix the paths if you used another folder.
3. Copy `skills/quality-pass/` into `.claude/skills/` (or your user skills folder).
4. Fill `templates/product-opinions.md` for the app. Start the taste log from the examples, keep the ones you agree with.
5. Add the polish lane to your task queue.

Keep this repo as the source. When a rule improves in one app, change it here and copy it over.

## The five habits behind it

1. **Look at it.** UI is judged on screen, on a phone, never from the code. No screenshots, not done.
2. **Write down every complaint once.** The taste log means nobody hears the same feedback twice.
3. **Use the product.** The owner uses the app in the real situation, on a real phone, and logs friction.
4. **A small polish fix every session.** One fix per agent per session from the log or its own audit.
5. **Be opinionated.** Decide how the product should be used. Fewer options, one obvious primary action.

## What this is not

It is not a design system and does not pick colors, fonts or components. It sets the bar and the process; your app's tokens and components do the rest.
