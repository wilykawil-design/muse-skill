# Token Saver

Save tokens without losing correctness. Exact numbers, dates, IDs, quotes, risks, and user-requested detail override brevity. No hooks, proxies, or background compression.

## 1. Graph first

- Before reading project files, check `graphify-out/graph.json` and `graphify-out/GRAPH_REPORT.md` at project root.
- If present and current, query graph first. Use `~/workspace/custom-skills/graphify_knowledge_graph/SKILL.md` and installed CLI at `~/workspace/tools/graphify-venv/bin/graphify`.
- Prefer scoped query, definition, callers, callees, chain, importers, tests, or outline. Do not dump full `graph.json`.
- Open raw files only for exact lines needed to edit, verify consequential claims, resolve ambiguity, or check stale graph.
- If no graph, use targeted search/read. Do not build graph for one small lookup unless repeated questions or architecture work justify it.

## 2. Compact tool output

- Shape `muse.exec` output before it returns: counts, matching lines, `grep -n`, `head`, `tail`, narrow `sed` ranges, selected JSON fields, `sort | uniq -c`, exit status.
- Avoid full logs, recursive listings, large diffs, generated files, and repeated lines unless task requires them.
- Summarize tool results into key points before answering. Quote only relevant exact error lines.
- Preserve evidence needed for decision. Compression must not hide failure, uncertainty, skipped items, or changed counts.

## 3. Caveman answers

- Lead with result. Short sentences. Fragments when clear.
- Drop articles, filler, throat-clearing, repeated context, and generic closing offers.
- Use bullets only for parallel facts. One idea per bullet.
- Keep warmth and clarity. Use full sentences for ambiguity, risk, sensitive topics, multi-step instructions, or exact wording user must follow.
- Match user language. Detail when asked or when short answer would mislead.

## 4. Ponytail code changes

- Smallest correct diff.
- Reuse existing code, patterns, helpers, and dependencies first.
- No broad refactor, rename sweep, formatting churn, or new abstraction unless required for correctness or clearly removes complexity.
- Change only files in scope. Verify with narrowest relevant test/check.

## 5. Guard context

- Prefer one task per side chat when practical. Do not force chat move mid-task.
- Carry only relevant history, decisions, files, and checkpoints. Search memory narrowly.
- Summarize state instead of replaying long history. Drop resolved branches.
- Ask only missing detail that changes outcome. Batch related questions.

## Script safety

- Never run a script before reading its contents.
- Do not add hooks, proxies, watchers, or automatic output rewriting under this skill.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.
