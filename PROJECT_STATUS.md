# Woodboard Designer — Project Status

Last reviewed: 23 December 2026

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
