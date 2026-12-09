# XLSX Spreadsheet Checks

Use with the `documents` skill for `.xlsx`, `.xlsm`, `.xltx`, `.csv`, and `.tsv` work when the deliverable is a spreadsheet file. Follow `/opt/muse/skills/documents/spreadsheet/GUIDE.md`, its formula guide, and its visual guide first. This amendment adds workbook-preservation and verification checks adapted for Muse.

## Choose the route

- Create or edit formulas and formatting with `openpyxl` 3.1.2, available here.
- Move bulk tabular data with `pandas` 2.1.4, available here, or Python `csv` when that is simpler.
- Use `muse.read` for a quick sheet look. It has no cell coordinates, so do not plan edits from that view.
- `markitdown` is not installed here. Do not claim it is available or install it unless a task genuinely needs it and installation is approved.
- Read a model in two `load_workbook` passes: default for formulas, `data_only=True` for cached values. Never save the `data_only=True` workbook; doing so replaces formulas with literals.

## Preserve existing workbooks

- Existing conventions override defaults. Find designated input cells by font color, fill, or shading; write only there and leave existing formulas untouched unless changing them is the request.
- Match exact tab names, headers, fonts, number formats, print settings, and formula patterns.
- In merged ranges, write only the top-left anchor.
- Load `.xlsm` with `keep_vba=True` when macros must survive.
- Use `rich_text=True` when partly bold or italic cell text must survive; its value may be `CellRichText`, not `str`.
- Before saving an uploaded workbook with openpyxl, inspect the package for drawings, text boxes, shapes, and slicers. Openpyxl can drop them. If present and important, warn the user and use direct sheet-XML editing or another route that preserves them.
- Check for malformed number formats, invalid defined names, duplicate or empty table headers, and unbalanced formula brackets. Openpyxl may save them as written and Excel may offer repair.
- For external-workbook links, preserve cached values before any openpyxl save. Recalculation cannot fetch the linked file here.

## Build formulas correctly

- Write formulas, never hardcoded results, when inputs may change.
- Follow the user's exact formula and structure when specified.
- Document assumptions and hardcoded numbers in a comment or adjacent labeled cell. Cite the real source when one exists; say plainly when the user supplied the number.
- For a fill-in workbook, add a short legend naming editable cells and one realistic example row. Never add an example row to an existing file being edited.
- Set `number_format` on every new formula cell that needs date, percent, currency, or another display format.
- Prefer LibreOffice-compatible functions such as `SUMIFS`, `INDEX`, `MATCH`, `IFERROR`, and `SUMPRODUCT`.
- Prefix post-2007 functions that require it in stored XML: `_xlfn.TEXTJOIN`, `_xlfn.CONCAT`, `_xlfn.IFS`, `_xlfn.SWITCH`, `_xlfn.MAXIFS`, `_xlfn.MINIFS`.
- Avoid `XLOOKUP`, `XMATCH`, `SORT`, `FILTER`, `UNIQUE`, and `SEQUENCE` in openpyxl-written files; use `INDEX`/`MATCH` and prepare sorted, filtered, or deduplicated values in Python.
- Quote sheet names containing spaces in cross-sheet references.
- Pilot 2–3 formulas and verify expected values before building a full grid. Clean recalculation proves evaluation, not correctness.

## Charts

- On every new chart, set `chart.roundedCorners = False` and `overlay = False` on the legend and every title used.
- For charts with axes, set `chart.x_axis.delete = False` and `chart.y_axis.delete = False`.
- With a `DateAxis`, set `chart.y_axis.crossAx = 500`.
- Render or inspect the workbook layout before delivery when chart placement, labels, or print fit matter.

## Recalculate and validate

- Whenever formulas exist, run Muse's recalculation script after saving:

```sh
python3 /opt/muse/assets/artifacts/scripts/recalc_xlsx.py output.xlsx
```

- Read its JSON, not only exit code. `errors_found` can still exit 0. An `error` key means nothing was recalculated.
- Trust `total_errors`, not the number of listed locations; locations may be truncated.
- Do not deliver with formula errors. Prove an allegedly pre-existing error by checking the original cached value at that cell.
- Treat `not_computed` formulas explicitly: LibreOffice may not evaluate newer functions or external links. Preserve formulas, report stale or missing cached values, and do not present fallback values as verified.
- Then validate structure:

```sh
python3 /opt/muse/assets/artifacts/scripts/validate_xlsx.py output.xlsx
```

- Reopen the recalculated workbook with `data_only=True` and spot-check key formula results, totals, counts, and reconciliations against source data.
- Inspect important sheets and print layout. Report sheet, populated-cell, and formula counts when validation provides them.

## Financial models

- Unless the user or existing file says otherwise: blue text for hardcoded inputs, black for formulas, green for same-workbook links, red for external-file links, yellow fill for key assumptions and fill-in cells.
- Name currency units in headers. Store percentages as fractions and format as `0.0%`. Store years as text.
- Put each assumption in its own labeled cell and reference it. Keep formulas consistent across periods and guard zero denominators.
- Use one professional font throughout; Liberation Sans or Liberation Serif are the local Arial/Times stand-ins.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.
