# Animation & Responsiveness Improvement Plans

Self-contained implementation plans for [index.html](../index.html), generated using the `improve-animations` audit playbook.

| # | Title | Severity | Status | File |
| :--- | :--- | :--- | :--- | :--- |
| 001 | Fix cross-device responsiveness for countdown, intro scene, nav, and event cards | HIGH | DONE | [001-responsive-breakpoints-and-nav-overflow.md](001-responsive-breakpoints-and-nav-overflow.md) |
| 002 | Gate hover-only styles behind `@media (hover: hover) and (pointer: fine)` | HIGH | DONE | [002-gate-hover-styles-for-touch.md](002-gate-hover-styles-for-touch.md) |
| 003 | Consolidate motion tokens and align UI durations to 300ms budget | HIGH | DONE | [003-consolidate-motion-tokens-and-durations.md](003-consolidate-motion-tokens-and-durations.md) |
| 004 | Stop infinite intro petal and seal ring animations after dismiss | MEDIUM | DONE | [004-stop-intro-animations-after-dismiss.md](004-stop-intro-animations-after-dismiss.md) |
| 005 | Animate lightbox (`#lb`) entrance and exit with opacity and subtle scale | MEDIUM | DONE | [005-animate-lightbox-entrance-and-exit.md](005-animate-lightbox-entrance-and-exit.md) |
| 006 | Add subtle 45ms stagger to event cards (`.evg .ec`) on scroll reveal | LOW | DONE | [006-event-card-stagger.md](006-event-card-stagger.md) |

## Recommended Execution Order

1. **003** (defines `:root` motion tokens `--ease-out`, `--dur-ui`, `--dur-overlay` that later plans can reference)
2. **001** (fixes mobile portrait/landscape layout & `nav` scroll cue)
3. **002** (gates `:hover` rules for touch devices)
4. **004** (stops offscreen infinite animations after intro dismiss)
5. **005** (adds smooth lightbox entrance/exit)
6. **006** (adds 45ms stagger to `.evg .ec` cards)

All six plans target `index.html` with non-overlapping CSS/JS sections; executing them sequentially in the order above avoids merge/line-number drift.
