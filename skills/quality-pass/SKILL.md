---
name: quality-pass
description: Run one detail-obsessed quality pass on a screen or flow. Use after changing visible UI, when the owner says a screen "feels off", or at the start of a session to take one polish item. Looks at the real app on a phone-width screen, checks every state, logs findings.
---

# Quality pass

Judge by looking, not by reading the code.

## Steps
1. Read `docs/quality/taste-log.md` and `docs/quality/product-opinions.md`. They override your own taste.
2. Run the app and open the screen. Take screenshots at **375px** and desktop, **light and dark**.
3. Go through `docs/quality/ui-quality-bar.md`, sections 1 to 7. For each failure, write one line: where, what, why it matters.
4. Stress the content: long title, long translated string, no image, zero and one item, failed request, slow network.
5. Check every state of every interactive element: hover, focus, pressed, disabled, loading, error.
6. Fix the failures your change introduced. Log the rest as `[polish]` items in `docs/quality/polish-lane.md`.
7. If you made a decision the owner will want applied everywhere, add it to the taste log.

## Report
- What you looked at (screens, widths, themes), with the screenshots.
- What you fixed, what you logged.
- What you did **not** see (could not run, state not reachable, device not tested). Never say "verified" for something you did not look at.

## Rules
- One primary action per area; icons for secondary actions; no captions under buttons unless the taste log says otherwise.
- Do not add options. Remove noise before adding decoration.
- Reuse the app's existing components and tokens.
