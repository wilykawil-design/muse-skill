# PDF Document Checks

## Choose the route

- Read this amendment with the base documents skill whenever a task reads, creates, merges, splits, rotates, watermarks, encrypts, extracts from, or fills a PDF. It adds operation checks and does not replace the base HTML-first creation, evidence, or delivery rules.

- Inventory the source before modifying it with `pdfinfo`, page count and size, encryption status, metadata, a text sample, and rendered pages when layout matters. Preserve the original and write a separate output unless the user explicitly asks to replace it.

- Use Poppler tools when available for information, text, images, rendering, merging, and splitting. Check optional libraries before use and do not assume `pypdf`, `pdfplumber`, `reportlab`, `qpdf`, `pdftk`, `pdf-lib`, or OCR tools are installed.

- Create a new PDF through the base HTML workflow. Use `pypdf` only for an existing PDF operation Poppler cannot do, such as a form fill, overlay stamp, crop, rotation, watermark, or encryption with a user-supplied password, and install it only when the task needs it.

- Treat a PDF password as a secret. Use only a password the user supplied for the task, never store it in memory, a skill, logs, or an output name, and never bypass an unknown password.

## Preserve document features

- Check outlines, links, annotations, attachments, form fields, and signatures before page operations. Page copying or merging can drop or break them, and modifying a signed PDF can invalidate its signature, so report the loss risk before proceeding when a feature matters.

- Keep page order explicit and reconcile the output page count against the selected ranges. For batch work, record each input as succeeded or failed and never silently skip a failed file.

- Treat the rendered page as the visual truth for tables. Use coordinates or a table extractor only after checking availability, then reconcile rows, columns, and totals against the page image before presenting structured data.

- Render and read scanned pages visually. Claim searchable OCR only after an OCR tool actually ran and the extracted text was verified, and report the limitation when no OCR tool is available.

- Treat a black rectangle or overlay as a visual cover, not redaction. True redaction must remove the underlying text, images, and metadata and pass extraction and render checks.

## Fill and verify forms

- Inspect fillable fields before writing and map each field name, page, rectangle, type, options, and export values. Validate that entry boxes do not overlap and can fit the font and value.

- For a non-fillable form, derive coordinates from text bounding boxes or a rendered crop. Convert pixels to PDF points with the page-to-image ratio and validate the boxes before applying an overlay.

- Keep the result interactive unless the user asks for a flattened static form. Verify reopened field values, widgets, and appearances, then render every filled page.

## Validate the output

- Reopen the output and check page count, page size, rotation, metadata, encryption, and form state as relevant. Extract sample text and confirm the expected content and order.

- Rasterize every produced or modified page with `pdftoppm` and read the images. Check that watermarks, rotation, crops, form values, and images are not clipped, stale, or misplaced.

- Report the exact operation, input and output page counts, preserved or lost features, and any failed files or pages. Do not claim success from a command exit code alone.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.
