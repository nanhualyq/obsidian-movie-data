# Tasks: add-sort-reshuffle-button

## 1. Toolbar reshuffle control

- [x] 1.1 Add an `onReshuffle: () => void` prop to `Toolbar` and render a `↻ Reshuffle` button (aria-label `Reshuffle order`) only when `view === "movies" && sortMode === "random"`, reusing the `.movie-data-sort-btn` styling; verify with `npm run build` (type-check) that the component compiles and the toggle markup/labels are untouched.
- [x] 1.2 Add any minimal `styles.css` rule needed for the reshuffle button to match the toggle (extend `.movie-data-sort-btn` or a sibling class, keeping `white-space: nowrap`); verify with `npm run build` and a visual check that the newest-first toolbar looks unchanged (no extra button).

## 2. Reshuffle handler in ListView

- [x] 2.1 Extract a `freshSeed()` helper shared by the toggle's enter-random branch and a new `reshuffle()` handler that bumps `shuffleSeed`, sets `page: 1`, and resets `barsHidden`, leaving `sortMode: "random"` in place; verify with `npx vitest run test/ui.test.tsx` that the existing sort suite still passes.
- [x] 2.2 Wire `onReshuffle={reshuffle}` into the `<Toolbar>` render in `ListView`; verify with `npm run build` that types check and no other call sites of `Toolbar` break.

## 3. Tests (spec scenarios)

- [x] 3.1 Add a test: with random mode active, one activation of the reshuffle control produces a different movie order, keeps `Sort: Random` active, and returns the list to page 1; verify with `npx vitest run test/ui.test.tsx` (new test passes).
- [x] 3.2 Add tests: the reshuffle control is absent in newest-first mode and absent in the actors view (spec scenarios "Reshuffle control only appears in random mode" / "Actors view has no sort control"); verify with `npx vitest run test/ui.test.tsx`.
- [x] 3.3 Confirm existing scenarios still hold — toggle enters random with a fresh shuffle, filters/page do not reshuffle, mode is session-only; verify by running the untouched existing sort/state tests green (`npx vitest run test/ui.test.tsx test/state.test.ts`).

## 4. Final verification

- [x] 4.1 Run the full suite and build — `npm test` and `npm run build` both pass with no regressions.
- [x] 4.2 Validate the change artifacts — `openspec validate add-sort-reshuffle-button` reports no errors.
- [x] 4.3 Manual check in a dev vault (`npm run dev:open`): one click reshuffles while random, one click returns to newest-first, and the toolbar stays usable on a narrow/mobile-width pane.
