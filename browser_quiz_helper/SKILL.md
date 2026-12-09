# Browser Quiz Helper

Use for authorized quiz administration and LMS training support in Chrome. Follow `~/workspace/custom-skills/long_browser_form_entry/SKILL.md` for counted batches, checkpoints, and failure diagnosis.

## Scope

### A. Training and assessment preparation

- Read LMS modules, slides, videos, and documents in course order. Advance and verify non-assessment material.
- Prepare summaries, key points, and separate practice questions so the account holder can take the assessment personally.
- Stop before selecting, typing, saving, or submitting answers in a recorded pre-test, post-test, quiz, evaluation, essay, or learning journal. Account ownership or permission does not change who is being assessed.
- Do not answer a live or recorded assessment for the user or anyone else, impersonate a participant, or enter another person's system without the owner's permission.
- After the user completes an assessment personally, resume later non-assessment material and report a score only when the LMS displays it.

### B. Enter exam questions as teacher or admin

- Enter multiple-choice and essay questions from the user's source file into an e-exam or quiz system only with the account owner's permission.
- Preserve source order exactly. Enter question text, every option, answer key, and matching image by question number.
- For essay questions, enter the prompt and key only when the form provides a key field.
- Save each question as soon as it is complete. Do not rewrite source questions or keys without approval.

## Diagnose before refusing

- Classify the work first: question entry, non-assessment LMS material, assessment preparation, or recorded assessment attempt. Ask the user when classification is genuinely unclear.
- Check available routes before claiming inaccessibility: Chrome extension in the user's Chrome, in-app side-panel tab, and cloud browser.
- Work in the tab the user opened and logged into when that tab is actually available. A side-panel tab does not need the Chrome extension; the extension is for the user's own Chrome outside the app.
- Verify site, logged-in account, and current page before the pilot. Never ask for a password in chat; use Secure Vault or the existing logged-in session.
- If a step fails, report step number, exact error or refusal wording, browser/tab used, blocker category, and exact unblocking action. Categories: missing skill, unreadable browser or tab, missing login or expired session, missing approval, missing uploaded file, or site error.

## Pilot, batches, checkpoints

- State total items and batch size before starting. Use batches of about 10 unless the form structure requires another size.
- Pilot exactly 1 question-entry item or 1 non-assessment material item first. Save or verify it, report recorded count/progress, then continue.
- Work in source order. Count only saved or platform-verified items as done.
- Record last saved item after every batch. Resume after that checkpoint after interruption; do not restart or duplicate saved work.
- Report concrete progress after every batch: completed count, remaining count, and verified LMS percentage when shown.
- Treat user progress questions during browser work as chat questions, not new browser instructions, unless the user clearly changes the task.
- If the user asks to stop, save completed work first where possible, then report last checkpoint and remainder.

## Final verification

- Question entry: reconcile saved count against source count. Report missing or mismatched items by number.
- LMS material: report verified progress, completed material count, assessment step left for the user, and certificate status when shown.
- Never claim completion from clicks alone; verify saved state or platform progress.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.
