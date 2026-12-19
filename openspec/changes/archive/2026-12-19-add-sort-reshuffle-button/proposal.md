# Proposal: add-sort-reshuffle-button

## Why

Reshuffling the movies list currently takes two clicks: while in random mode the only sort control is a toggle that exits random order, so the user must switch back to `Sort: Newest` and then click again to re-enter random with a fresh seed. Users who browse in random mode want a single click to get a new random order (and a single click to return to the default), with no extra steps.

## What Changes

- Add a dedicated **Reshuffle** button to the movies toolbar, visible only while random order is active; clicking it assigns a fresh shuffle seed and shows a new random order immediately (one click).
- Keep the existing sort toggle as the mode switch: it still enters random order from newest-first and returns to newest-first from random mode (one click each way).
- Reshuffle resets pagination to page 1 (a new ordering is a new result set), consistent with existing mode switches.
- No change to: seeded-shuffle ordering logic, filter/page stability in random mode, actors view (still no sort controls), session-only persistence.

## Capabilities

### New Capabilities

- (none)

### Modified Capabilities

- `movie-data-ui`: The "Movie sort toggle" requirement gains a one-click reshuffle control — random mode gains a dedicated re-randomize action so re-randomizing no longer requires exiting and re-entering random mode; the reshuffle control is hidden outside random mode and outside the movies view.

## Impact

- Code: `src/ui/components/Toolbar.tsx` (new button + props), `src/ui/components/ListView.tsx` (reshuffle handler wiring), `styles.css` (minimal styling for the new button).
- Tests: `test/ui.test.tsx` (sort toggle suite — reshuffle behavior, visibility rules); no changes expected in `state.ts` ordering logic (`shuffleSeeded`, `computeResults` untouched).
- Specs: delta for `openspec/specs/movie-data-ui/spec.md`.
- No data migration, no persistence changes, no API/dependency changes.
