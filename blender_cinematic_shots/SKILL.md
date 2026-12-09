# Blender Cinematic Shots

Use when the user wants a short 3D animated shot, product hero, cutaway or x-ray view, map or chart shot, UI widget, logo reveal, miniature scene, looping background, or Blender/Three.js/Remotion-style motion graphic.

Core method: agree on a picture first, build to that picture, prove it with one frame, then render.

## Capability check

Before promising a build, verify what is actually available:

- Blender executable or Blender MCP connector.
- Image generation for a reference frame.
- User-supplied models, textures, fonts, footage, and exact on-screen text.
- Render hardware, output format, duration, aspect ratio, and deadline.

Do not claim Blender, Higgsfield, or another connector is available from memory. Check the current tools, connector catalog, and local executable. If Blender is unavailable, still complete the reference frame and shot brief, then offer a Blender Python build script for the user to run in Blender's Scripting workspace. State which visual requirements that fallback cannot verify.

## Workflow

### 1. Reference first

Use the user's reference image when supplied. Otherwise generate or describe one hero frame: the moment where the idea reads at a glance and most elements are visible.

Specify composition, subject, palette, lighting, depth of field, materials, finish, camera angle, and every on-screen word exactly. Show the frame or written frame plan and get approval before building.

### 2. Shot brief

Write a compact brief before scene work:

```text
Shot: name, duration, frames, resolution, fps, renderer
Design: elements, positions, exact text
Animation: timed beats and camera move
Lighting: key, rim, fill, practicals, atmosphere
Finish: grade, bloom, grain, vignette
Assets: supplied models/images and their roles
Output: project folder, stills, frames, final video
```

Route the shot using `references/shot-routing.md`.

### 3. Build

Build in this order: assets and layout, materials, lighting, camera, element animation, finish. Put moves on the timeline with keyframes so the user can scrub them. Save the project early and before every render.

Use supplied models for hero people, animals, hands, and complex organic forms. Do not model those from scratch unless the user accepts a stylized or silhouette treatment. Hard-surface props, rooms, paper, charts, maps, and interface panels are suitable to build procedurally.

### 4. Test-frame gate

Render one still at the hero moment. For shots with major state changes, render the first, middle, and last states. Compare against the approved reference:

- Layout and scale.
- Exact text, spelling, readability, and frame margins.
- Light direction, contrast, and subject readability.
- Material quality, bloom, grain, vignette, and artifacts.
- Labels and cards inside frame throughout the camera move.

Fix and re-render before showing the user. Do not start the full render until the user approves the test frame.

### 5. Render and deliver

Time one frame at final settings and estimate total render time before starting. Prefer an image sequence over direct movie output so interrupted renders keep finished frames. Check the first few frames, then let the sequence continue.

Deliver the final video, frame folder, project file, render settings, actual render time, and any difference from the approved frame. Verify the final video opens and has the requested duration, resolution, and frame rate.

## House rules

- Default cinematic shot: 4–6 seconds, 30 fps. UI widget: about 3 seconds. Slow reveal: up to 8 seconds.
- Use 3840×2160 only when the user needs 4K and render budget allows it; otherwise agree on 1920×1080 or the platform format.
- One idea per shot. Reveal elements sequentially.
- Camera moves slowly with parallax: push-in, drift, or modest orbit.
- Give the subject a lit backdrop and clear light direction. Avoid a flat object floating on pure black unless requested.
- Use key, rim, and fill light. Keep dark scenes readable.
- Prefer soft bloom, very light grain, and gentle vignette. Avoid heavy specks and uniform outer glow.
- Add material detail: roughness variation, bump, wear, dust, smudges, or paper fiber where appropriate.
- Interface panels should sit at different depths when parallax matters, not as a flat overlay.
- Labels must remain readable and inside frame at start, middle, and end.
- Design both sides of anything that turns.
- Keep logos, names, cards, and titles original unless the user supplies rights-cleared assets.
- Historical or factual shots must not invent dates, positions, documents, or identities for atmosphere.

## Fallback without Blender

When Blender is unavailable:

1. Finish the approved reference frame and shot brief.
2. Write one self-contained Blender Python script with clear asset paths and output settings.
3. Include scene setup, object creation, materials, lights, camera, keyframes, test-frame render, and optional sequence render.
4. Tell the user exactly where to paste or run it and what files to supply.
5. Do not claim the script was render-tested unless it was actually run in Blender.

Read `references/build-and-render-checks.md` before writing scene code or diagnosing a weak test frame.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.
