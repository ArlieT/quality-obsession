# Example report

A short, honest report looks like this. Replace the details; keep the shape.

---

## Quality pass: event detail page

**Looked at**
- `/events/sunday-run` at 375px and 1280px, light and dark (4 screenshots).
- States: loaded, no image, 4-line title, signed out, signed in and joined.

**Fixed**
- The share control was a full-width button under the description; it is now an icon at the end of the title row, 44px, with an accessible label.
- The title wrapped under the icon at 375px with a 4-line title; added a gap and a `shrink-0` on the icon.

**Left as polish items**
- Dark mode: the date line over the photo is under AA contrast on bright photos (hero, top of page).
- The join button has no loading state on slow networks; the label does not change while the request runs.

**Not seen**
- Messenger's in-app browser (no device available).
- The failed-request state (could not force a failure).
- German strings (locale not switched).

---

What makes it good: concrete places, concrete fixes, and a "not seen" list that stops the reader from assuming everything was checked.
