# Motion Design

Use when creating or reviewing UI animation, micro-interactions, transitions, loading/success/error states, scroll effects, animated illustrations, brand motion, Lottie specifications, or multi-element choreography in CSS, Framer Motion, GSAP, Lottie, springs, Blender, or another animation system.

Think like a motion director before writing animation code: purpose and feeling first, then property, duration, easing, choreography, and quality checks.

## Eight-step checklist

Before creating an animation, decide:

1. Emotional target: joy, calm, urgency, elegance, confidence, or another clear feeling.
2. Motion personality: Playful, Premium, Corporate, or Energetic.
3. Primary property: position, scale, rotation, opacity, color, or path.
4. Duration from element type, distance, and weight.
5. Easing family from direction and material.
6. Hero element and staging.
7. Secondary and ambient layers.
8. One-third rules for travel distance and simultaneous motion.

## Three pillars

- Emotional intent: what should the viewer feel?
- Visual narrative: what is the micro-story from setup to action to resolution?
- Motion craft: what makes it believable through timing, arcs, secondary motion, and follow-through?

Use three layers when the scene needs richness:

- Primary: main action the viewer follows.
- Secondary: supporting detail such as shadow, icon shift, or content settle.
- Ambient: subtle background life such as gradient drift or gentle pulse.

Do not add layers that distract from a functional interaction.

## Motion personality

Choose one archetype per project and apply it consistently.

| Archetype | Duration | Easing | Overshoot | Use |
| --- | --- | --- | --- | --- |
| Playful | 150–300 ms | ease-out-back | 10–20% | Fun, whimsical, cute |
| Premium | 350–600 ms | cubic-bezier(0.4, 0, 0.2, 1) | 0% | Elegant, minimal, luxury |
| Corporate | 200–400 ms | cubic-bezier(0.2, 0, 0, 1) | 0–3% | Clean, professional, dashboard |
| Energetic | 100–250 ms | ease-out-expo | 15–30% | Dynamic, bold, exciting |

Default to Corporate for product UI and Playful for illustration when the user gives no brand direction.

Define brand motion constants when building a system: one signature easing for most animation, three durations (quick, standard, slow), and one consistent entrance pattern.

## Property selection

- Entrance or exit: position, supported by opacity or scale.
- Emphasis: scale, with subtle rotation or opacity pulse.
- State change: opacity and color, with scale for press feedback.
- Direction or flow: position, with rotation following the path.
- Depth: scale and shadow, with parallax position.
- Loading or progress: rotation, scale, or opacity pulse.
- Success: scale pop, color, and checkmark draw.
- Error: horizontal position shake, color, and slight wobble.

Use the minimum properties needed. One property is direct, two is polished, three or more can overwhelm.

## Duration

| Element | Duration |
| --- | --- |
| Tooltip or micro-feedback | 80–120 ms |
| Button press or toggle | 120–180 ms |
| Icon transition | 150–250 ms |
| Card enter or exit | 200–350 ms |
| Modal or dialog | 300–400 ms |
| Page transition | 400–600 ms |
| Dramatic reveal | 600–1,200 ms |

Scale duration with distance and weight. Entrances are usually 30–50% longer than exits. Hover feedback should feel under 100 ms, press under 150 ms, and release or settle around 200–300 ms.

## Easing

- Entrance: decelerate with ease-out.
- Exit: accelerate with ease-in.
- On-screen movement: ease-in-out.
- Looping ambient motion: sine-based ease-in-out.
- Linear only for spinners, progress indicators, or constant mechanical motion.

Adjust for material: rigid objects get little or no overshoot, elastic objects get more, fluid and gas move slower, paper gets slight overshoot, and glass stays crisp.

## Choreography

- Lead with the hero element.
- Keep spatial direction consistent.
- Use counter-motion sparingly: ambient elements move slower or opposite the hero.
- No element travels more than one-third of the screen without an intermediate keyframe or staging change.
- With three or more elements, keep no more than about one-third in active motion at once.
- Stagger list items by 20–40 ms, cards or panels by 50–100 ms, hero elements by 100–200 ms, and data waves by 30–60 ms.
- Keep total stagger under 500 ms for UI sequences.

Read `references/patterns-and-choreography.md` for entrance, feedback, ambient, and multi-element recipes.

## Emotion and path

- Joy and playfulness: curved upward arcs, ease-out-back.
- Calm: gentle curves, sine ease-in-out, longer duration.
- Urgency: straight paths, fast ease-out.
- Sadness: slow downward curves.
- Surprise: sudden radial expansion, ease-out-expo.
- Elegance: long controlled arcs.

Angular paths feel tense, curved paths friendly, diagonal paths purposeful, vertical movement suggests growth or weight, and horizontal movement suggests progress.

## Quality rules

- Never use linear easing for spatial movement.
- Never use opacity alone for an important state change; pair it with position or scale.
- Match duration to element type, distance, and weight.
- Use directional easing.
- Apply anticipation, staging, arcs, follow-through, and secondary action where they clarify the motion.
- Keep one personality across the scene.
- Respect reduced-motion preferences and provide a non-animated or reduced alternative.
- Prefer transform and opacity for web performance; avoid animating layout properties when possible.
- Test at real size and speed, not only in slow motion.

Read `references/timing-easing-and-quality.md` when reviewing animation or diagnosing robotic, slow, flat, or distracting motion.

## Rendered files

This skill specifies motion. It does not by itself render MP4, GIF, WebM, dotLottie, or Lottie JSON. If the user explicitly requests a rendered file, check for an available Lottie or animation connector before promising export. If none is connected, deliver the motion specification or code and state the missing export step plainly.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.
