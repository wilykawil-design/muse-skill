# Screen Demo Production

Use when planning, recording, editing, or reviewing a product demo, app walkthrough, feature video, tutorial, PR walkthrough, or screen-recorded social clip.

## Capability check

Verify whether OpenScreen, another recorder/editor, browser capture, or user-supplied footage is actually available. Do not promise screen recording, webcam, system audio, captions, or GPU export without checking the current device and permissions.

Recording a user's screen, microphone, camera, or private app requires explicit scope: what window, what data may appear, duration, audio, webcam, and destination. Hide secrets, notifications, private messages, and unrelated tabs before recording.

## Storyboard

Define audience, one feature or outcome, starting state, steps, proof moment, ending state, duration, aspect ratio, narration or captions, and call to action. Keep the demo to the shortest path that proves the claim.

## Capture and edit

- Record a specific window when possible.
- Use clean test data and a prepared starting state.
- Move the cursor deliberately; pause before and after important clicks.
- Add auto or manual zooms only where detail matters, with readable easing and return framing.
- Smooth cursor path and click effects without hiding what happened.
- Crop, trim dead time, and speed-ramp waiting periods.
- Add captions from an editable transcript; verify names, numbers, and technical terms.
- Use annotations sparingly: text, arrows, highlights, and chapter cards.
- Background, webcam picture-in-picture, and motion blur must support legibility.

## QA and delivery

Watch the full export. Check cursor visibility, zoom targets, caption sync, audio levels, private data, aspect ratio, resolution, file size, and playback. Deliver MP4 or GIF as requested, plus project or transcript when useful.

If OpenScreen is unavailable, deliver the storyboard, capture checklist, edit plan, caption script, and export settings, and state the missing recording/editing step plainly.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.
