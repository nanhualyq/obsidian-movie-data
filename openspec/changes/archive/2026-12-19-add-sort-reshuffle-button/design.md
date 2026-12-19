# Design: add-sort-reshuffle-button

## Context

The movies toolbar currently has one sort control: a two-state toggle (`Sort: Newest` ↔ `Sort: Random`) rendered by `src/ui/components/Toolbar.tsx` and handled by `toggleSort` in `src/ui/components/ListView.tsx`. Random order is a seeded shuffle (`shuffleSeed` in `ListState`, `shuffleSeeded` in `src/ui/state.ts`), so the order is derived, not stored: the seed alone defines the ordering, and `computeResults` re-derives it on every render. A fresh shuffle today is only produced as a side effect of entering random mode (old design decision D3), which is why re-randomizing costs two clicks. See proposal.md for motivation and the delta spec for the behavior contract.

## Goals / Non-Goals

**Goals:**

- One click to re-randomize while random mode is active; one click to return to newest-first.
- Zero new ordering logic: reuse the existing seeded-shuffle state path.
- Keep the toolbar visually unchanged in newest-first mode (the reshuffle control is random-mode-only).

**Non-Goals:**

- No change to the ordering algorithms (`shuffleSeeded`, `computeResults`, id-timestamp newest-first).
- No persistence of mode or seed; no reshuffle-on-filter behavior changes.
- No segmented/dropdown redesign of the sort control (explicitly chosen against: toggle + reshuffle button).

## Decisions

### D1. Reshuffle = assign a new `shuffleSeed` in existing `ListState`

Clicking reshuffle bumps `list.shuffleSeed` to a fresh random 32-bit value while leaving `sortMode: "random"` untouched. The existing `useMemo` over `computeResults` re-derives the order automatically — no new state fields, no re-wiring, `src/ui/state.ts` unchanged.

- *Alternative:* store the shuffled array directly → rejected; the project deliberately derives order from the seed (old design D1) so filter/page changes reveal a stable subset without recomputation or drift.

### D2. Handler lives in `ListView`, button lives in `Toolbar`

Add an `onReshuffle` prop to `Toolbar`; render the reshuffle button only when `view === "movies" && sortMode === "random"` (the same view gate the toggle already uses). `ListView` provides the handler next to `toggleSort`, sharing its `setBarsHidden(false)` reset so the mobile bars return when the ordering changes.

- *Alternative:* keep all logic inside `Toolbar` by passing `setList` down → rejected; the toolbar stays a presentational component in the current architecture.

### D3. Reshuffle resets pagination to page 1

Same rule as a mode switch: a new ordering is a new result set, and the user should not land on a stale page of the previous shuffle. Implemented inside the same `setList` update as the seed bump.

### D4. One handler for "enter random" and "reshuffle"

The toggle's existing branch already assigns a fresh seed when entering random from newest-first, so `reshuffle` and that branch share a tiny `freshSeed()` helper (or the same expression). Two distinct user actions, one seed-assignment code path — avoids the two implementations drifting.

- *Alternative:* clicking the toggle while in random mode reshuffles instead of exiting → rejected; it would remove the one-click return to default and change the toggle's two-state contract (aria-pressed semantics).

### D5. Label and accessibility

Reshuffle button: visible text `↻ Reshuffle` (glyph + word, matching the chosen design mockup), `aria-label="Reshuffle order"` so it is distinguishable from the toggle's `aria-label="Toggle sort order"` in tests and for screen readers. The toggle keeps its existing label, text, and `aria-pressed`.

### D6. Styling

Reuse `.movie-data-sort-btn` styles for the reshuffle button (or a sibling class extending it) so both toolbar controls match; `white-space: nowrap` already exists for the sort button. No changes to layout beyond the extra button appearing in random mode.

## Risks / Trade-offs

- [Toolbar gets wider in random mode; may crowd narrow/mobile headers] → Reshuffle is short (`↻ Reshuffle`) and only present in one mode; the existing toolbar already holds two buttons, and the header wraps/scrolls per existing mobile overlay behavior — verify visually in the mobile overlay state.
- [Two sort controls may confuse which is which] → Distinct labels (`Toggle sort order` vs `Reshuffle order`), toggle keeps its pressed-state highlight, reshuffle only exists where it is actionable.
- [Tests query the old toggle by accessible name] → Toggle's name and behavior are unchanged; only additions, so existing suites keep passing. New coverage targets the reshuffle button's presence/absence and its seed-bump effect.
- [Reshuffle under active filters reshuffles the whole list, changing which items appear] → Intended and consistent with how entering random mode behaves today (shuffle happens before filtering); no new risk.

## Migration Plan

None required: session-only UI state, no persisted data, no schema change. Rollback = remove the button and handler.

## Open Questions

None.
