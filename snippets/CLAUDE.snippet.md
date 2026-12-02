## UI quality bar

The owner is a phone-first, detail-obsessed reviewer. Judge UI by looking at it, never from the code alone. Full checklist: the `quality-pass` skill's `references/ui-quality-bar.md`. These are defaults; this project's taste log wins.

- **One primary action per area.** The main action is filled; the rest are outline, ghost or icon. Nothing is larger than its importance.
- **Icons for repeated or secondary actions** (share, edit, copy), with an `aria-label`. Give each button a label that names its own purpose; no captions under buttons.
- **Phone first:** check 375px, then desktop, light and dark. Touch targets 44px or larger.
- **Every interactive element has every state:** hover, focus, pressed, disabled, loading, error.
- **Stress the content:** a 4-line title, a long translated string, no image, zero and one item, a failed request. Nothing overflows, wraps badly or shifts.
- **Explain where the choice is made,** not under every button (a hint on the form page, a link to the sibling form).
- **Same job, same pattern** everywhere: same icon, position and label.
- **Feel fast:** optimistic updates for taps people repeat; no spinner where data can be prefetched. See the skill's `references/speed.md`.

Read `docs/quality/taste-log.md` and `docs/quality/product-opinions.md` before touching UI. Add a line to the taste log each time the owner says "I don't like X".
