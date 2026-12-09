# Long Browser Form Entry

## Diagnose before refusing

- Search for this skill by name before starting. If it is missing, create it from the user's prior instructions at `~/workspace/custom-skills/long_browser_form_entry/` with `SKILL.md` and `skill.yaml`, search again, and report the exact result.

- Check the available browsers and tabs before claiming a tab is inaccessible. Report whether the cloud browser, the in-app side-panel tab, and the user's Chrome through the extension are available for the task.

- After the user says the target tab is open and logged in, inspect that tab and report the site name, the logged-in account name, and the current page before entering data.

- Pilot exactly one item first. Save it and report the item, its saved status, and the count recorded on the site before continuing in batches.

- If a step fails, report the step number, the exact error or refusal wording, the blocker category, and the exact action the user must take to unblock it. Use the categories missing skill, unreadable browser or tab, missing login or expired session, missing approval, missing uploaded file, or site error.

## Plan the batches

- Count the source items or course activities before starting and state the total, the batch size, and the target in the main chat. Use batches of about 10 items unless the form or course structure makes another size safer.

- Treat a question the user asks during the work as a chat question to answer, not as a new browser instruction, unless the user clearly tells you to change the browser work. Avoid sending mid-run browser updates that force rereading and slow the task.

- Use the browser session the user has already opened and authorized when it is actually available to the browser task. Check availability honestly, use the Chrome extension when the tab is in the user's own Chrome, and use secure login entry when a login or re-login is genuinely required. Never ask for a password in chat.

## Pilot, save, and checkpoint

- For an unfamiliar form, enter one item first, save it, verify that it persisted, and confirm with the user before entering the rest.

- Work in source order and save each item as soon as it is complete. Count only saved or platform-verified items as done.

- Record the last saved item after every batch as the checkpoint. After an interruption or failure, resume from the item after that checkpoint instead of restarting or duplicating saved work.

- Report concrete progress in the main chat after every batch, naming how many items are saved or verified complete and how many remain.

- When the user asks to stop, save completed work first where the site allows it, then report the last saved item and the remaining count.

## Enter authorized exam questions

- Treat a question file the user identifies as his wife's teacher questions, for entry into a quiz using his wife's teacher account with her permission, as form data entry. Verify the site and logged-in account before the pilot, enter the questions and answer keys exactly as supplied in source order, and do not rewrite them without approval.

- Keep this distinct from taking an exam as a student or candidate. Do not answer a live exam, test, or quiz on anyone's behalf.

- Finish only when the number saved in the system equals the number in the source file, or report the exact shortfall and where entry stopped.

## Advance LMS material

- Open Jabar CorpU Talent or other LMS material in course order, read or play each unlocked non-assessment item, and verify on the course page that the platform recorded it complete before counting it.

- State the split at the start. Advance videos, documents, and readings, then stop before a pre-test, post-test, quiz, essay, learning journal, or evaluation for the user to complete personally. Offer a summary or practice help instead of starting or submitting the assessment.

- Resume the next non-assessment material after the user completes an assessment step. Report verified progress with concrete percentages or counts, and report a test score only when the platform shows it after the user's own attempt.

- Finish at verified 100 percent progress, or report exactly what remains, such as a certificate download, and which side it is blocked on.

## Verify the end state

- Reconcile the final saved or completed count against the source list or total course activities before claiming completion.

- Report the final count, any missing items by position or name, the last checkpoint, and the next blocker if the target was not reached.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Prepare a numbered source list before entry when the source file has unclear ordering, duplicates, or missing answer keys, and ask the user to confirm it before the pilot item.

- Prepare a short material summary before an assessment step so the user can take the test with the key points fresh.
