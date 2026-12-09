# Web Design Taste

Use when building, redesigning, or auditing a website, landing page, product page, portfolio, dashboard marketing page, or web artifact that must not look generic or AI-generated.

## Start from the job

Identify visitor, primary action, content, real product evidence, brand assets, framework, and constraints. A booking page books, a shop sells, a newsletter subscribes, a product page proves the product. Put the action where the category and user journey require it.

Do not invent facts, numbers, testimonials, addresses, logos, screenshots, or product capabilities. Ask once for missing material that changes the design; otherwise make a stated, reversible choice.

## Direction

Choose one coherent material system: paper or surface, typography, color logic, texture, components, imagery, and motion personality. A theme is a material, not a page plan; content order comes from the job.

For open briefs, offer up to three distinct directions and recommend one. For custom work, find one idea specific to the client and let it run the page.

Classify the page kind before layout: software, gaming, tech, product, service, or place. Use real product UI for software/tech, real photographs for places/services, and restrained effects outside tech/gaming contexts.

## Build rules

- One design system, consistent edges, spacing, type scale, and component behavior.
- Plain, specific copy. Avoid generic claims and decorative labels above every heading.
- Hero shows the actual product, place, work, or offer, not an empty frame or abstract filler.
- Use licensed photographs and credit them when required. Never pass stand-ins off as the client's own people, room, or product.
- Use real brand/interface icons when available and rights permit.
- Keep forms functional; never fake a submission or success state.
- Motion is quiet and purposeful. Use `motion_design` for timing and choreography.
- Shader, scroll scenes, and heavy WebGL only when the category earns them, with phone and reduced-motion fallbacks.

## Quality gates

Floor gates never ship broken:

- Contrast and focus visibility.
- Keyboard and reduced-motion behavior.
- Mobile layout without overlap or horizontal scroll.
- Real links, fields, handlers, and headings preserved in redesigns.
- No invented facts or placeholder text.
- Hero fits the intended screen and primary action is findable.

Review in a real browser at desktop, tablet, and phone widths. Check empty visuals, broken effects, contrast, alignment, section drift, image weight, and slow-network gaps. Use a fresh-context review when practical.

## Redesign and audit

Audit first when asked only to report. For redesign, preserve content and wiring unless the user asks to change them. Record links, fields, handlers, and headings before editing, then verify none disappeared. Distinguish full redesign, restyle keeping layout, and polish of design tells.

Read `references/anti-slop-checklist.md` before delivery.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.
