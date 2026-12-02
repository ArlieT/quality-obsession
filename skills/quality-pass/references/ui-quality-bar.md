# UI quality bar

Use this on every screen you build or change. A box you cannot tick is a defect, not a nice-to-have.

## 1. Hierarchy and actions
- [ ] One primary action per area, visibly the strongest thing there.
- [ ] Secondary actions are outline, ghost or icon. Icon-only controls have an `aria-label`.
- [ ] No control is larger than its importance (a share action is an icon, not a full-width button).
- [ ] Two similar actions are told apart by label and icon, not by captions beneath them.
- [ ] The explanation of a choice lives where the choice is made (a form's intro, a link to the sibling flow).

## 2. Phone first
- [ ] Looks right at 375px before anything else; then tablet and desktop.
- [ ] Touch targets 44px or larger; no two small targets side by side.
- [ ] Nothing important sits under a fixed bar, the keyboard or the notch (safe areas).
- [ ] Works in an in-app browser (Messenger, Facebook, Instagram) when links are shared there.

## 3. Every state
- [ ] Hover, focus (visible), pressed, disabled, loading, error, success.
- [ ] Empty state says what to do next, not just "nothing here".
- [ ] Loading shows the shape of what is coming (skeleton), not a lone spinner.
- [ ] Error states say what happened and offer a retry or a way out.
- [ ] Submit buttons disable while pending and show progress.

## 4. Stress the content
- [ ] A very long title, name and location.
- [ ] A long translated string (German runs about 30% longer than English).
- [ ] No image, a broken image, a very tall or very wide image.
- [ ] Zero items, one item, a thousand items.
- [ ] A failed request halfway through.
- [ ] Nothing shifts layout when data arrives.

## 5. Theme and a11y
- [ ] Light and dark both checked, using tokens, not one-off colors.
- [ ] Contrast meets AA, including text over photos.
- [ ] Reduced-motion is respected; motion has a purpose.
- [ ] Keyboard order is sensible; focus is never lost after an action.

## 6. Motion and microinteractions
- [ ] Menus, sheets, toasts and route changes animate deliberately and briefly.
- [ ] Feedback is immediate: a tap changes something within one frame.
- [ ] Tooltips are only for desktop hover extras; never the only way to learn something on a phone.

## 7. Copy
- [ ] Labels name what happens ("Post a run"), not the mechanism ("Submit").
- [ ] Same word for the same thing everywhere.
- [ ] Errors are human, specific and blame no one.

## How to review
Open the screen, go through sections 1 to 7 at 375px, then desktop, light then dark. Note each failure as a polish item. Fix the ones you introduced before reporting; log the rest in `polish-lane.md`.
