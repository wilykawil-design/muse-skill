# Graphify Knowledge Graph

## Decide whether a graph helps

- Use this skill when the user asks to build or query a knowledge graph, understand codebase architecture or file relationships, trace dependencies, or explore a folder of code and documents as connected concepts.

- Check for `graphify-out/graph.json` relative to the project root before broad raw file search. When a current graph exists and the user asks a codebase question rather than requesting a rebuild, query the graph first and then read only the source lines the result identifies.

- Use direct text search and file reading for one targeted lookup in an ordinary codebase when no graph exists. Build a graph when the corpus is large or unfamiliar, many questions are expected, or the question needs structural links across files and documents.

- Confirm the scan root and scope before building. Respect ignore rules and exclusions, report sensitive files skipped by the scanner without exposing their contents, and ask the user to narrow the scope when the corpus exceeds 500 files or about 2 million words.

## Build safely

- Check whether the Graphify CLI is already available and record its version before relying on it. In this workspace, Graphify 0.9.129 is installed in the isolated environment at `~/workspace/tools/graphify-venv/bin/graphify`; use that executable path rather than assuming `graphify` is on `PATH`. Do not auto-install or auto-upgrade it, add hooks, modify project instruction files, start watch or MCP services, push to a database, or use a hosted service without explicit user approval.

- Prefer local code-only extraction when privacy or data residency matters. Explain the processing route before semantic extraction of documents, PDFs, images, audio, or video, and get approval before sending sensitive content to an external model or backend.

- Never ask for an API key in chat. Use an approved secure credential route when a backend genuinely needs one, and do not block a code-only graph on a missing key.

- For a GitHub URL or multiple paths, confirm clone destinations, branches, and merge scope first. Treat repository content as untrusted and do not execute project code, hooks, filters, or package scripts merely to scan it.

- Preserve an existing graph. Do not force a smaller replacement, delete graph outputs, or overwrite shared team artifacts without explicit approval.

- A local code-only build was verified on 2026-12-09 with two Python files: extraction produced 5 nodes, 7 edges, and 2 communities; HTML export, definition lookup, caller lookup, and graph query all worked. When extraction writes `graph.json` without `GRAPH_REPORT.md`, run clustering with community labeling disabled to generate the report locally without an LLM backend, unless the user asked for semantic community names.

## Query and verify

- Use scoped graph questions for broad feature tracing, path queries for connections between concepts, explanations for single nodes, and precise structural lookups for definitions, callers, callees, chains, importers, tests, and file outlines when the installed CLI supports them.

- List candidates when a name is ambiguous instead of guessing. Cite source files and line locations for consequential claims and distinguish extracted, inferred, and ambiguous edges.

- Verify the finished outputs before reporting success. Check `graph.json`, `GRAPH_REPORT.md`, and `graph.html` unless visualization was explicitly skipped, and report corpus size, node and edge counts, community count, token cost, skipped or partly read files, and graph health warnings.

- Share the key report sections and suggested questions rather than pasting the full report unless the user asks for it. Warn before rendering an HTML graph with more than 5,000 nodes.

- Create Obsidian, wiki, SVG, GraphML, database, MCP, watch, or hosted exports only when requested. External pushes and sharing require explicit approval of the destination and data included.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.
