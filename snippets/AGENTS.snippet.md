## Definition of done for visible changes

A change that users can see is not done until:

1. The app was run and the change was **looked at**: screenshots at 375px and desktop, light and dark (drive the app in a real browser; use a verify skill if the project has one).
2. It was judged against the UI quality bar in `CLAUDE.md`, including the content stress cases.
3. A design critique pass was run (e.g. `design:design-critique`, or the `quality-pass` skill) and its findings fixed.
4. The report lists what was **not** seen. If the app could not be run, say so; do not call it verified.

Each session, every agent also fixes **one small polish item** from the polish lane (`docs/quality/polish-lane.md`), taken from the taste log, the field notes or its own audit.

Never use tree-changing git (`stash`, `reset`, `checkout`, `restore`, `clean`, `rebase`) in a shared worktree. Compare against a baseline with `git worktree add <tmp-dir>`.
