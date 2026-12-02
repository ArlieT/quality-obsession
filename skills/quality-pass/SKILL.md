---
name: quality-pass
description: Run one detail-obsessed quality pass on a screen or flow of a web or mobile-web app. Use after changing visible UI, when someone says a screen "feels off", or to take one small polish item. Looks at the running app at phone width and desktop, checks every state, and reports what was and was not seen.
---

# Quality pass

Judge UI by looking at it, not by reading the code. A pass ends with a report that says what you saw and what you did not.

## Before you start (optional files)
If the project has them, read them first; they override your own taste:
- a taste log (one line per past "I don't like X" decision), often `docs/quality/taste-log.md`
- product opinions (how the product should be used), often `docs/quality/product-opinions.md`

If they do not exist, carry on with the references in this skill. Suggest creating them at the end if you made a decision worth keeping.

## Steps
1. **Run the app** and open the screen. Use any browser tool you have (a browser MCP, Playwright, a dev-tools screenshot). If you cannot run it or cannot take screenshots, say so now and limit your claims to what the code shows.
2. **Capture** the screen at **375px** and at desktop width, in **light and dark** if the app has both.
3. **Check the list** in `references/ui-quality-bar.md`, sections 1 to 7. For each failure, write one line: where, what, why it matters.
4. **Stress the content:** a very long title, a long translated string, no image, zero and one item, a failed request, a slow network.
5. **Check every state** of every interactive element: hover, focus, pressed, disabled, loading, error.
6. **Check speed** against `references/speed.md` for any tap people repeat or any screen reached by navigation.
7. **Fix** the failures your own change introduced. List the rest as small polish items with where and what.
8. **Optional critique:** if a design-critique skill or agent is available, run it and fix what it raises. If not, skip this step; the list above is enough.

## Report
Use the shape in `references/example-report.md`:
- **Looked at:** screens, widths, themes, with the screenshots.
- **Fixed** and **left as polish items.**
- **Not seen:** anything you could not run, reach or test. Never write "verified" for something you did not look at.

## Rules
- One primary action per area; icons for secondary or repeated actions, with an accessible label.
- Remove noise before adding decoration. Do not add options.
- Reuse the app's own components and tokens.
- Opinions in `references/` are defaults. A project's taste log wins over them.
