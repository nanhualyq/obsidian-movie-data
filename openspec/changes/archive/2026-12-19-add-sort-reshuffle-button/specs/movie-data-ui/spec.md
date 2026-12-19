## MODIFIED Requirements

### Requirement: Movie sort toggle (newest first / random)
The movies view SHALL provide a sort control in its toolbar that switches the movies list between the default newest-first order and a random order. The control SHALL be a two-state toggle that reflects the current mode. Activating it to enter random order SHALL produce a fresh random ordering each time — re-entering random order after leaving it SHALL reshuffle rather than reuse a previous random order. While random order is active, the toolbar SHALL additionally provide a dedicated reshuffle control, separate from the toggle, that re-randomizes the list in a single activation without leaving random mode; each activation SHALL produce a fresh random ordering and SHALL reset the list to page 1. The reshuffle control SHALL be visible only while random order is active (it SHALL NOT appear in newest-first mode) and SHALL NOT appear in the actors view. While random order is active, changing filters (tag chips, the actor dropdown) or the page SHALL NOT reshuffle the order already chosen; the filters and page reveal a stable subset of the current random order. The actors list SHALL be unaffected, and neither sort control SHALL appear in the actors view. The selected mode SHALL be session-only: it resets to newest-first when the view is closed or the plugin reloads and is not persisted to disk.

#### Scenario: Toggle to random shuffles the list
- **WHEN** the user activates the sort control to switch the movies list from newest-first to random
- THEN the movies list is shown in a random order that differs from newest-first

#### Scenario: Re-entering random reshuffles
- **WHEN** the user switches the movies list back to newest-first and then activates the control to enter random again
- THEN the movies list shows a newly shuffled order, not necessarily the same as the previous random order

#### Scenario: Reshuffle re-randomizes in one activation
- **WHEN** random order is active and the user activates the reshuffle control
- THEN the movies list shows a newly shuffled random order without the user leaving random mode, and the list returns to page 1

#### Scenario: Reshuffle control only appears in random mode
- **WHEN** the movies list is in newest-first mode
- THEN the toolbar shows only the sort toggle and no reshuffle control

#### Scenario: Filters do not reshuffle a random order
- **WHEN** random order is active and the user selects a tag chip, changes the actor dropdown, or moves to another page
- THEN the movies shown keep the same relative order from the current random ordering (a stable subset), with no reshuffle

#### Scenario: Actors view has no sort control
- **WHEN** the user switches to the Actors tab
- THEN the actors list is ordered newest-first and neither the sort toggle nor the reshuffle control is present

#### Scenario: Mode is session-only
- **WHEN** the user sets the movies list to random and then closes the view (or reloads the plugin)
- THEN reopening the view shows the movies list in the default newest-first order
