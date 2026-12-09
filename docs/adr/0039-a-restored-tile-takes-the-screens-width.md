# A restored tile takes the screen's width

**Status:** Accepted (stage 45, 2026-12-08). Amends
[ADR-0027](0027-restore-seat-and-frameless-corners.md): its restore seat no
longer brings the column width back when `[columns]` presets are configured.
New pure function `daemon::restore_seat::restored_column_width`.

## Context

`[columns] presets` give every monitor a current preset: `flow dispatch
width` resizes every column on that monitor to it, and every new column is
made at it (`monitor_preset_px`, the strip's base column width; a pattern
such as `2/3+1/3` pins each column to its screen slot, ADR-0017). Stage 33
(ADR-0027) remembers the seat a minimized or hidden tile leaves
(`RestoreSeat`: monitor, workspace, column, row, alone, **width**) and puts
it back there, at that width.

On the host (`presets = ["1/2", "1/1"]`, book layout) a tile minimized while
its screen was on 1/2 and restored after the user moved the screen to 1/1
came back as a 1/2 column among 1/1 columns. The screen's preset is a
statement about every column on it; the remembered width is a statement
about a screen that no longer exists.

## Considered Options

- **(a) A column of its own is made like any new column; the remembered
  width only without presets.** Chosen.
- (b) Re-apply the preset to the whole strip after every restore. Rejected:
  it would also undo a width the user set by hand on another column since
  the last preset change (`expand-column` with single-fraction presets), and
  it does the same work as (a) for every column instead of one.
- (c) Forget the width in `RestoreSeat` altogether. Rejected: without a
  `[columns]` section widths are manual (upstream behaviour), and a restore
  there should keep the width the user gave the column.

## Decision

- **The rule** (`restored_column_width(seat_width, monitor_preset_px)`,
  pure): with a `[columns]` preset on the monitor the restored column gets
  no width of its own (`None`), so `ScrollingSpace::restore_window_at` makes
  it at the strip's base column width, which is the current preset's first
  term, exactly as `add_window` does for a new column; under a pattern the
  same apply pins it to its slot (`pin_to_slots`), so nothing here computes
  a pattern width. Without presets the remembered width is used (`Some`).
- **Where it applies:** every path through `readd_tile_with`: a restore
  from minimize, a re-show after a hide (stage 33b), and the unpark of a
  tile that answers again (`readd_tile_to_seat`, ADR-0035). It covers a seat
  that is still alone, a seat whose index is now past the end (a column was
  closed: appended as a new column), a seat on another workspace (a new
  column in the visible one) and a full old column (a new column after it).
  The hotplug reconcile never used the seat width (it seats at the base
  width already).
- **A tile that rejoins an existing column never changes that column's
  width** (unchanged from ADR-0027: `restore_window_at` only adds a row).
- **`RestoreSeat.width_px` stays an `i32`**: it is the no-presets fallback,
  captured as before; `SeatPlan.width_px` became `Option<i32>`. The seat is
  process-local, so neither the loadout nor `flow query all` changes.
- **Log line** (debug), when a restored tile with presets lands in a column
  of its own: `restore: 0x.. back in a new column at the monitor N preset
  <label> (<px>px; it left at <px>px)`, the width read back from the
  applied layout (the pattern's slot width under a pattern).

## Measured (VM)

Suite `test-stage45.ps1` (`guest\stage45-lib.ps1`; stand-ins `testwin43`
for minimize / restore / hide / show / close on command and `testwin41` for
a frozen UI thread), DISPLAY1 1920 px wide, book layout, widths read from
`flow query all` (the monitor's columns and the window's column). Baseline:
the stage 44 build (8f6a849). Stage 44 build 10 passed / 5 failed, this
build 15 / 0.

| case | stage 44 build | this build |
|---|---|---|
| (a) minimized at 1/2 (936 px), `width next` to 1/1, restored | back at column 1 at 936 among 1888 columns | column 1 at 1888, every column 1888 |
| (b) minimized at 1/1, `width 1/2`, restored | 1888 among 936 columns | 936 |
| (c) no preset change | same column, same width | the same |
| (d) a stacked tile (row 1) minimized, `width 1/1`, restored | rejoins its column at row 1; the column keeps 1888 | the same, no "new column" line |
| (e) minimized from the last column, another column closed, `width 1/1`, restored | appended as the last column at 936 | appended at 1888 |
| (h) hidden (tray-style) at 1/1, `width 1/2`, shown | 1888 among 936 columns | 936 |
| (i) parked as not responding at 1/2 (ADR-0035), `width 1/1`, answers again | back at 936 | back at 1888 |
| (f) `presets = ["1/3", "2/3+1/3", "1/2", "1/1"]`, minimized at 1/2, `width 2/3+1/3`, restored | every column on a slot (618 / 1253): the pattern pin already overrode the remembered width | the same |
| (g) no `[columns]`: a column widened by `expand-column` to 936 (base 460), minimized, restored | 936 | 936 (the remembered width) |
| ERROR / WARN in the log (three daemon runs) | none | none |

## Consequences

- After `flow dispatch width`, every column on the screen has the preset's
  width, including the ones that were minimized or hidden at the time.
- A width set by hand (`expand-column` under a single-fraction preset) on a
  column that is then minimized is not kept across the restore: the column
  comes back at the preset. That is the price of "the preset is the screen's
  width"; without a `[columns]` section the hand width is kept.
- No cost: one `Option` per restore.

## Tests

Unit tests: `restore_seat` (`a_column_of_its_own_takes_the_preset_only_with_presets`,
`with_presets_the_plan_carries_no_remembered_width`, the existing plan tests
with the preset argument) and `width_preset`
(`a_restored_column_takes_the_screens_current_preset`,
`a_restored_column_takes_its_slot_under_a_pattern`,
`without_presets_a_restored_column_keeps_the_width_it_left_at`,
`a_tile_rejoining_its_column_leaves_the_column_width_alone`).
