# Speed is quality

People feel latency before they notice anything else. You do not need a custom sync engine to get most of the benefit.

## Rules
1. **Optimistic updates for taps people repeat** (join, leave, like, save, mark done). Update the UI immediately, send the request, roll back and toast on failure.
2. **Prefetch before navigation.** Load route data in the router loader and on link hover or intent, so the click shows content, not a spinner.
3. **Skeletons that match the final layout.** Content must not jump when it arrives.
4. **Never block the whole screen** for something that affects one control.
5. **Keep lists bounded.** Page or virtualize; never render an unbounded list.
6. **Measure, then fix.** Check the slowest screen on a mid-range phone on a slow connection, not a laptop.

## Optimistic update checklist
- [ ] The UI flips in the same frame as the tap.
- [ ] The previous state is saved so a failure restores it exactly.
- [ ] The failure path shows a toast with a retry, and the control is usable again.
- [ ] The server is the source of truth: refetch or invalidate after settle.
- [ ] Double taps cannot send two conflicting requests.

## Budget (adjust per app)
- Tap feedback: instant (under 100 ms).
- Navigation to a prefetched route: no spinner.
- Largest contentful paint on a mid-range phone, 4G: under 2.5 s.
