# DOCX Word Checks

## Choose the implementation

- Read this amendment with the base documents skill whenever a task creates or edits a `.docx` or `.dotx` file. It adds Word-specific package checks and does not replace the base artifact, evidence, or delivery rules.

- Use the installed `python-docx` route for new documents and simple edits. Use raw XML for tracked changes, comments, and precise formatting that `python-docx` cannot express.

- Check optional tools before relying on them. Do not assume the npm `docx` package or `pandoc` is installed. Use `muse.read` or the bundled DOCX extractor for reading, and use LibreOffice with `pdftoppm` for rendering when they are available.

- Preserve page size, margins, styles, headers, and footers from a user template. For a new Indonesian document with no template, set A4 explicitly unless the user asks for another size because the default `python-docx` template is US Letter.

- For landscape pages, set the section orientation and swap the section width and height explicitly. Verify the rendered page before delivery.

## Build stable structure

- Define every heading level used with its font, size, spacing, and keep-with-next setting. Use built-in heading styles or set an outline level when a table of contents must find the heading.

- Turn table autofit off when exact layout matters. Set the grid column widths and every cell width in absolute units, and keep their sum within the section text width.

- Repeat the header row for a table that may span pages. Set cell shading with the clear pattern and a fill color in XML, and avoid the solid pattern because some renderers show it as black.

- Use real numbering, heading styles, and paragraph borders. Use a right tab stop with a dot leader for right-aligned text on the same line instead of repeated spaces or dots, and verify it in the rendered page.

## Validate the final package

- Reopen the final file with `python-docx` and confirm the expected title, sections, paragraphs, and tables. Check ZIP integrity and confirm the package contains `[Content_Types].xml`, `_rels/.rels`, and `word/document.xml`.

- Repack edited XML without directory-only entries and without an extra top-level folder. Parse every XML part changed and check relationships and content type overrides for comments or other new parts.

- Compare edited XML with the original after redlining and confirm every text change sits inside a tracked change wrapper authored for the task. Check any header, footer, or footnote part touched by the edit.

- Render the final delivered file through LibreOffice to PDF, rasterize it with `pdftoppm`, and read every page image. Fix layout problems in the generator or XML source and render again before delivery.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.
