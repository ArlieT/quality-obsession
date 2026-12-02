# quality-obsession

A Claude Code skill, plus a few small templates, that makes coding agents (and people) sweat the details of a web app's UI, speed and feel.

Inspired by teams known for product polish, such as Linear: quality comes from many small decisions made on purpose, by people who use the product. This repo turns that into steps an agent can follow and a reviewer can check. It is not affiliated with any company, and the checklist is this repo's own.

## Quick start: just the skill

Copy one folder:

```
skills/quality-pass/   →   <your-project>/.claude/skills/quality-pass/
```

(or into your user skills folder to have it everywhere). Then ask an agent: *"run a quality pass on this page"*.

The skill is self-contained: the checklist, the speed rules and an example report are in its `references/` folder. It works without anything else from this repo.

## Full kit: make agents obsessive over a whole project

| Piece | Use |
|---|---|
| `skills/quality-pass/` | The pass itself: run the app, look at it, check every state, report what was and was not seen |
| `snippets/CLAUDE.snippet.md` | Paste into your `CLAUDE.md`: the UI quality bar in short form |
| `snippets/AGENTS.snippet.md` | Paste into your `AGENTS.md`: "done means screenshots" |
| `templates/taste-log.md` | One line per "I don't like X". The most valuable file over time |
| `templates/field-notes.md` | What the owner noticed using the app for real |
| `templates/product-opinions.md` | The few product decisions agents must not undo |
| `templates/polish-lane.md` | A standing queue of small fixes, one per agent per session |

Steps:
1. Install the skill (above).
2. Copy `templates/` into your project as `docs/quality/`.
3. Paste the two snippets into `CLAUDE.md` and `AGENTS.md`. They point at `docs/quality/` and at the skill's `references/`; fix the paths if yours differ.
4. Fill `product-opinions.md`. Keep the taste-log examples you agree with and delete the rest.
5. Add the polish lane to your task queue.

## The five habits behind it

1. **Look at it.** UI is judged on screen, on a phone, not from the code. No screenshots, not done.
2. **Write down every complaint once.** The taste log means nobody hears the same feedback twice.
3. **Use the product.** Use it in the real situation, on a real phone, and note the friction.
4. **A small polish fix every session.**
5. **Be opinionated.** Decide how the product should be used; fewer options, one obvious primary action.

## About the opinions in here

The checklist and the taste-log examples are **opinionated defaults** (for example: icons for secondary actions, no captions under buttons, one primary action per area). They reflect one team's taste. Keep what fits your product and change the rest. A project's own taste log always wins over these defaults.

## What this is not

Not a design system. It does not pick colors, fonts or components. It sets the bar and the process; your app's tokens and components do the rest.

## License

MIT. See `LICENSE`.
