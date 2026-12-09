# Build and Render Checks

## Scene setup

- Check Blender version before relying on Python API details.
- Set resolution, frame rate, frame range, renderer, color management, output path, and image sequence format explicitly.
- Save the `.blend` file before test and final renders.
- Keep assets in one project folder with stills and frames separated.

## Common visual fixes

- Subject lost on black: add a lit backdrop, rim light, and slight atmosphere.
- Flat glow: replace uniform halo with a thin bright edge, real rim light, and soft bloom.
- Heavy grain or fireflies: increase samples, use denoising, clamp indirect light, and keep compositor grain very light.
- Glass hides interior: adjust shadow behavior and transmission or transparent bounce limits; verify readability in the test frame.
- Haze washes out the scene: lower volume density until light cones just read.
- Labels leave frame: test first, middle, and last frames; move labels or tighten the camera move.
- Turning object has a blank back: design both sides.
- Missing textures: relink supplied textures or replace with a fitting plain material; never leave magenta missing-texture surfaces.
- Stiff figures: use simple standing, looking, drifting, or light-led motion when rig quality is limited.

## Animation checks

- Every beat has a frame number.
- Reveals are staggered.
- Camera move is slow and eased.
- Attached lines, cables, and labels stay attached at several frames.
- Text remains readable throughout.
- Loop shots match first and last frame when a seamless loop is requested.

## Render budget

Time one final-quality frame, multiply by frame count, and report the estimate before rendering. If over budget, reduce samples with denoising, simplify volumes, reduce bounces, and hide unseen geometry before reducing resolution.

Render an image sequence, inspect early frames, then encode. Verify final duration, resolution, frame rate, file size, and playback.
