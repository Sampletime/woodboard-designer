# Woodboard Designer — Project Status

Last reviewed: 28 December 2026

## Project direction

- Primary product: browser application hosted on GitHub Pages.
- Future option: package the browser application as a desktop application if useful.
- Keep the existing public Bitly address unchanged.
- Treat the GitHub repository as the central source of truth for the published browser application.
- Retain the Python edition as a reference implementation and calculation/test resource.

## Current repository baseline

Repository: https://github.com/Sampletime/woodboard-designer
Default branch: `main`
Published application files:
- `index.html`
- `README.md`
- `icon.svg`
- `manifest.webmanifest`
- `service-worker.js`

The five files in the supplied Browser Edition ZIP were compared with the GitHub repository using Git blob SHA values. All five match exactly. The ZIP therefore represents the current repository file contents at this review.

The browser application is a self-contained HTML/CSS/JavaScript application. Calculations, preview drawing and SVG export run locally in the browser. The service worker provides caching for offline use after the application has been loaded, subject to browser storage policies.

## Implemented functionality

- Editable wood species library, including species names and colours.
- Multiple glue-up strips with selectable species and individual widths.
- Add, remove and reorder strips.
- Configurable starting panel length, original strip thickness, cross-cut length and saw kerf.
- Live calculation and SVG board preview.
- Optional reversal of alternate rows (labelled experimental in the interface).
- Calculated dimensions and material-use table.
- SVG preview export.
- Progressive Web App manifest and service-worker caching.

## Reference implementation and tests

The supplied Python v0.10 ZIP contains:
- `woodboard_designer_web.py`
- `woodboard_engine.py`
- `woodboard_pattern.py`
- `woodboard_preview.py`
- `test_woodboard_engine.py`

The Python test suite was run during the baseline review: 18 tests passed, 0 failed.

The browser edition's JavaScript syntax check also passed. This is not a substitute for full browser interaction testing.

## Known limitations and questions

- No persistent save/open facility for individual designs has been identified; current browser design state is held in memory.
- Browser calculation logic should be cross-checked systematically against the Python reference tests.
- SVG export parity between the Python and browser editions has not yet been fully assessed.
- The UI labels alternate-row reversal as experimental; its intended geometry and physical validity should be reviewed.
- Version identifiers are inconsistent across the Python source modules and startup text (v0.10 project folder/README, v0.9 startup text, v0.3 engine and v0.5 preview). The browser edition does not currently establish a single clear application version.

## Development priorities

1. Preserve the existing working application and avoid unnecessary rewrites.
2. Review and validate the board geometry and dimension calculations, using the Python implementation and tests as reference.
3. Compare browser and Python calculation behaviour, including edge cases.
4. Review SVG output and ensure exported dimensions and geometry are correct.
5. Consider a deliberate design save/export format and reopening workflow.
6. Establish a consistent application versioning approach.
7. Consider desktop packaging only after the browser application is stable.

## Working rules

- Inspect the latest source before making changes.
- Explain significant proposed changes before implementation.
- Make targeted changes and preserve working functionality.
- Test modifications wherever practical and report failures.
- Do not publish changes to the live application without Paul's approval.
- Update this file with meaningful changes, known bugs and next priorities.
- Keep conversational summaries concise; use source files and this status record as the project reference.

## Dual Panel Mode — Stage 1 (development branch)

Development branch: `development/dual-panel-stage-1`

Stage 1 interface work:
- Added a mode switch in the header; Standard Mode remains the default.
- Added an independently configurable Panel B with its own strip list, strip widths, starting panel length and original strip thickness.
- Panel A and Panel B use the same wood species library, while retaining separate strip arrangements.
- Added a separate live striped-panel preview and dimension summary for Panel B.
- Species name and colour edits are shared; a species cannot be deleted while either panel still uses it.
- Reset Example restores both panels to their initial example settings.
- Slice generation, inventory, final-board assembly and manufacturing calculations are deliberately not part of Stage 1.

Safety:
- These changes are confined to `development/dual-panel-stage-1`.
- The `main` branch and live published application have not been changed.
- Browser interaction testing is still required before treating this stage as accepted.


## Dual Panel Mode — Stage 2 (development branch)

Implemented initial slice inventory:
- Calculates the number of complete cross-cut slices available from Panel A and Panel B using the shared cross-cut length and saw kerf.
- Generates unique source-prefixed IDs (A01, A02 … and B01, B02 …).
- Displays per-panel slice count, nominal slice dimensions, and remaining end length.
- Lists the generated slice IDs as an inventory; allocation and rotation are not yet implemented.
- Inventory appears only when Dual Panel Mode is enabled.

Validation still required:
- Browser interaction and responsive-layout testing.
- Confirm calculation edge cases, particularly zero complete slices and exact-fit cuts.
- Compare the slice-count and remainder calculations against the reference engine.


## Dual Panel Mode — Stage 3 (development branch)

Implemented the first shared assembly model and paired views:
- Each available slice can be allocated to Board 1, Board 2 or Unused.
- Each slice can be marked as rotated through 180 degrees.
- Added a sequence view for each board, with up/down controls to change slice order.
- Added a physical-grid view for each board. It uses the same ordered slice list as the sequence view, so changes are reflected in both.
- Slice previews show the strip species colours and reverse their strip order when the slice is marked rotated.
- Allocation/order entries are reconciled when source settings change and slice IDs become unavailable.

Validation:
- JavaScript syntax check passed after the Stage 3 change.
- GitHub Pages deployment should be checked before user testing.
- Full browser interaction and physical interpretation of the rotation axis/grid arrangement still require review. The grid is currently a schematic arrangement of slices, not a dimensionally scaled finished-board rendering.
- Finished-board dimension calculations and manufacturing details remain for later stages.


## Stage 3 visual refinement

- Replaced the duplicate physical-grid view with a larger finished-board end-grain face preview for each board.
- The preview lays the allocated slices out in sequence and shows each slice's wood-species colour pattern; changing sequence order or 180-degree rotation updates the preview.
- The current drawing is explicitly labelled schematic. It is intended to show the visual pattern and assembly order, not yet claim final physical dimensions or a fully validated grain orientation.


## Stage 3 dimensional board-face preview refinement

- The finished-board face now uses the narrowest allocated slice width as a common finished width.
- Wider slices are symmetrically trimmed in the drawing so both long edges are straight and aligned.
- Each row height is drawn from that slice's source strip thickness; total face length is the sum of the allocated slice thicknesses.
- Board thickness is shown as the common cross-cut length.
- Saw kerf remains accounted for in the number of available slices and source-panel remainder; it is not incorrectly inserted between assembled slices.
- The preview reports finished face width, length and board thickness. It remains a planning preview; a separate user-defined finishing allowance for squaring the two short ends has not yet been added.


## Finished-board contextual controls

- Added controls alongside each board preview.
- Users can select a slice by clicking its row in the preview or choosing its ID from the adjacent selector.
- Controls rotate the selected slice, promote/relegate it in the assembly order, or return it to Unused.
- The preview and sequence update together; selected slice is highlighted.

## 27 December 2026 — slice adjustment controls reintroduced
- Restored the complete working `index.html` baseline after the previous truncated edit.
- Reintroduced per-board slice controls in a separate, bounded change: select a slice, rotate it 180°, promote/relegate it, or return it to unused.
- The original single-board preview, drawing function, dimensions table and controls remain present.
- JavaScript syntax parse check passed. Browser interaction still needs user verification.


## 27 December 2026 — dual-panel allocation bug fix

- Diagnosed why the slice inventory and allocation workflow did not appear: the `selectedBoardSlices` state object was referenced but never declared. The resulting JavaScript error stopped inventory rendering before it could be shown.
- Moved the finished-board selector and adjustment-button event wiring out of the Reset Example handler so those controls initialise on page load.
- Reset Example now clears slice assignments, board orders and selected-slice state before rebuilding the two source panels and inventory.
- Clarified that Panel B slices are listed separately in the shared inventory and can be allocated to either finished board.
- Updated the service-worker cache version to force clients to load the corrected application.
- Browser interaction verification remains outstanding; the user should confirm that Panel B slice allocation now appears and updates the selected finished-board preview.


## 28 December 2026 — simplified slice allocation interface

- Removed the redundant sequence views and the separate per-board selector/control panels.
- Finished Board 1 and Finished Board 2 previews remain as the primary assembly views.
- Replaced each slice's allocation dropdown with two mutually exclusive checkboxes: Board 1 and Board 2. Clearing a checkbox returns the slice to Unused.
- Kept the 180° rotation checkbox beside each slice.
- Added per-slice promote/relegate arrow controls beside slices assigned to a board; arrows are disabled at the ends of each board's order.
- Allocation and order changes continue to drive the finished-board previews.
- JavaScript syntax and full browser interaction testing still need verification; user review is required before considering this UI accepted.


## Dual Panel Mode — assembly-side slice controls (28 December 2026)

- Moved slice rotation and promote/relegate controls out of the Slice Inventory cards.
- Each allocated slice now has its rotation checkbox and ordering arrows displayed alongside its corresponding row in the relevant finished-board end-grain preview.
- Slice Inventory retains only the Board 1 and Board 2 allocation checkboxes.
- Browser interaction testing remains outstanding; verify alignment and behaviour on desktop and narrow screens.


## 28 December 2026 — responsive slice-control alignment correction

- Corrected the assembly preview layout so rotation and promote/relegate controls are positioned alongside the corresponding slice rows using the SVG's actual rendered scale.
- Previously, control heights were based on SVG viewBox units but rendered as CSS pixels; the responsive SVG scaled while the controls did not, causing them to drift far away from the slices.
- Added a matching top offset for the SVG's internal drawing margin and corrected the CSS rule formatting.
- Bumped the service-worker cache to v7 so the browser retrieves the updated layout.
- Needs user confirmation at desktop width and, if possible, a narrow-screen check.
