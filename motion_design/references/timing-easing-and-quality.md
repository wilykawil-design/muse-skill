# Timing, Easing, and Quality

## Useful curves

| Use | Cubic bezier |
| --- | --- |
| Default on-screen | (0.2, 0, 0, 1) |
| Emphasized entrance | (0.05, 0.7, 0.1, 1) |
| Exit or dismissal | (0.3, 0, 1, 1) |
| Standard smooth | (0.25, 0.1, 0.25, 1) |
| Gentle ambient | (0.4, 0, 0.2, 1) |
| Playful overshoot | (0.175, 0.885, 0.32, 1.275) |

## Weight

| Weight | Examples | Duration | Overshoot |
| --- | --- | --- | --- |
| Heavy | Modal, overlay | 300–500 ms | 0% |
| Medium | Card, panel | 200–350 ms | 3–5% |
| Light | Tooltip, badge, icon | 80–200 ms | 5–15% |

## Troubleshooting

| Problem | Likely cause | Fix |
| --- | --- | --- |
| Robotic | Linear easing or straight paths | Add easing and arcs |
| Too slow | Duration too long for element | Shorten and use ease-out for entrances |
| Cheap or flat | Missing secondary and ambient layers | Add shadow motion and subtle background life |
| Distracting | Too many elements moving | Apply one-third rule and reduce amplitude |
| No personality | Generic easing everywhere | Choose one archetype and apply consistently |
| Janky | Layout properties animated | Prefer transform and opacity |
| Inaccessible | Motion is required to understand state | Add static cues and reduced-motion behavior |

## Review checklist

- Purpose and emotional target are clear.
- Personality is consistent.
- Duration fits element, distance, and weight.
- Easing matches direction and material.
- Hero, secondary, and ambient layers are balanced.
- Stagger total is within budget.
- Important state changes are not opacity-only or color-only.
- Reduced-motion behavior exists.
- Animation performs smoothly at real size and speed.
