# Plan: Section 7.8 Interactive California Housing Explorer

## Current state

- `housing` is loaded from `california_housing.csv`; it has 20,640 rows and includes `Longitude`, `Latitude`, `HouseAge`, `MedInc`, and `MedHouseVal`.
- `draw_california(ax)` reads `california_boundary.json`, draws the simplified Census MultiPolygon outline and land patch, sets the map view, and returns a `PathPatch` suitable for clipping.
- The Section 7.8 calculation cell (`summarize_cells`, cell `884cf8cdfcc9f61d`) and interface cell (`launch_explorer`, cell `56cc4eee2c63fd54`) are placeholders. The following cell calls the interface.
- Section 7.6 has already tested the interactive Matplotlib backend. The notebook permits Matplotlib widgets or ipywidgets; this plan uses Matplotlib widgets.

## Implementation plan

1. **Calculation cell — `summarize_cells(frame, age_range=None, income_range=None, cell_size=0.25)`**
   - Keep all calculation helpers in the provided calculation cell.
   - Apply optional `HouseAge` and `MedInc` ranges independently with inclusive endpoints; when both are supplied, combine them with AND.
   - Exclude coordinates outside the half-open domain `[-125, -114) × [32, 42.5)`. Compute zero-based indices from origin `(-125, 32)` using `floor((longitude + 125) / cell_size)` and `floor((latitude - 32) / cell_size)`.
   - Convert `MedHouseVal` from USD 100,000 units to USD, then group by `(ix, iy)` to produce the observation count `n` and median `median_usd`.
   - Return columns in the required order `ix`, `iy`, `n`, `median_usd`, including that schema for empty selections. Use temporary results rather than adding or changing columns in `frame`.

2. **Map and grid**
   - In `launch_explorer`, use a 44-column by 42-row grid at the required fixed 0.25-degree size and domain. Build longitude/latitude cell edges from the specified origin.
   - Aggregate with `summarize_cells`; represent empty cells as masked values so they remain uncoloured.
   - Draw the grid over the existing California outline and clip the colored mesh to the returned land patch. Keep the outline visible above the mesh.
   - Set the color normalization once from the minimum and maximum `MedHouseVal` values in the full dataset, converted to USD. Do not recompute the scale when filters change. Label the colorbar in USD.

3. **Live filters and status**
   - Use Matplotlib `RangeSlider`s for `HouseAge` and `MedInc`, with full-data ranges as defaults and inclusive endpoints. Label the income slider in its original dataset units.
   - Retain the figure, map axes, mesh, sliders, button, status/detail artists, and callback references in the object returned by `launch_explorer`.
   - On slider changes, recompute the summary and update the existing mesh and selected-observation count in place. If no rows match, show count zero and leave all cells uncoloured without changing the fixed color scale.

4. **Cell details, reset, and navigation**
   - Handle click events only on the map axes. Convert an in-domain click to its grid indices and display the cell's lower/upper longitude and latitude bounds plus its current filtered median in USD.
   - For an in-grid cell with no current observations, show a clear empty-cell message. For clicks outside the grid, clear any stale cell detail and show a clear outside-grid message.
   - Add a Reset button that restores both full-range filters, clears selection/details, refreshes the count and map, and restores the original map limits. Do not interfere with ordinary Matplotlib pan/zoom.

5. **Plan and submission artifacts**
   - Preserve the reviewed initial plan in `outputs/InteractiveMapPlan.md`; after implementation append a short summary of changes, checks actually performed, and any remaining limitations.
   - Save `outputs/map_default.png` for all rows and `outputs/map_filtered.png` for `HouseAge` 20–40 and `MedInc` 3–6. Keep Python implementation code in the notebook.

## Verification

- Exercise `summarize_cells` on small hand-checkable inputs for index assignment, exact lower/upper grid boundaries, inclusive filter endpoints, AND behavior, medians/counts, out-of-domain exclusion, empty result schema, and unchanged input.
- Run the notebook definition and launch cells with the interactive backend. Confirm default count, filtered count updates, fixed color limits, empty selection behavior, clipped mesh and visible outline, cell details for populated/empty/outside clicks, Reset behavior, and pan/zoom.
- Generate and inspect both requested PNG snapshots. Restart the kernel and run all notebook cells before submission; record only checks actually performed and any limitations in the plan artifact.

## Scope decisions

- Use Matplotlib `RangeSlider`, `Button`, and map click events for one integrated ipympl interface.
- Keep the requested geographic grid fixed at 0.25 degrees for the explorer; retain the calculation function's `cell_size` parameter for the specified interface.
- No repository code is written until this plan is approved.

## Implementation summary

- Implemented `summarize_cells` in the calculation cell with half-open domain filtering, zero-based grid indexing, inclusive age/income filters combined with AND, USD medians, counts, stable empty-result columns, and no mutation of the input frame.
- Implemented `launch_explorer` with a masked 44-by-42 grid clipped to the supplied California land patch, a full-data fixed USD color scale, live Matplotlib range sliders, selected-row status, cell-bound/median details, empty/outside-click messages, and Reset with restored map limits. Callback references are retained on its returned object.
- Generated and inspected `outputs/map_default.png` (all 20,640 rows) and `outputs/map_filtered.png` (HouseAge 20–40 and MedInc 3–6; 5,775 rows).

## Checks performed

- Ran focused calculation checks for grid-edge and half-open domain behavior, inclusive AND filters, USD median/count aggregation, out-of-domain exclusion, empty result schema, and input preservation.
- Exercised the UI programmatically with a small frame: default and empty counts, fixed color limits, clipping path, populated/empty/outside clicks, filter updates, Reset, view restoration, and input preservation.
- Executed all 19 notebook cells in a fresh kernel without errors. Confirmed the filtered count independently against the source DataFrame and visually inspected both saved PNGs.

## Remaining limitations

- Toolbar pan/zoom and pointer interactions were not manually exercised in a live Jupyter front end; interaction callbacks were simulated programmatically, and the notebook executed with the widget backend.

## Layout refinement

- Moved both RangeSliders, Reset, the selected-count status, and click details into a full-width control area below the map. The USD colorbar remains beside the map, with clear vertical separation from the controls and their labels.
- Regenerated and visually inspected `outputs/map_default.png` and `outputs/map_filtered.png`; no slider label overlaps the colorbar.
- Re-executed all 19 notebook cells in a fresh kernel after the layout change; execution completed without errors.
