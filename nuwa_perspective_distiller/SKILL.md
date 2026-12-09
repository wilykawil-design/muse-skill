# Nuwa Perspective Distiller

Use when the user wants to distill a public figure's or domain expert's thinking into a reusable perspective skill, or analyze a problem through a documented mental-model lens.

The output is a research-backed perspective model, not the person. Never claim the person said, believes, endorses, or would decide something unless a source supports it. Separate direct evidence, synthesis, and extrapolation.

## Scope and permission

- Prefer public figures and public materials: books, essays, interviews, talks, papers, public posts, documented decisions, and credible criticism.
- For private people, use only material the user owns or has permission to use. Do not collect private messages, credentials, location, health, financial, or other sensitive data.
- Do not create a deceptive impersonation, fake endorsement, fabricated quote, or voice clone.
- If the user asks for roleplay, keep it clearly framed as a perspective exercise grounded in the model.
- Respect copyright: summarize and cite; quote only short excerpts.

## Workflow

### 1. Define the target

Record person or topic, domain, intended use, language, source limits, and date cutoff. Ask only when identity or scope is genuinely ambiguous.

### 2. Prior snapshot

Before research, write what is already believed about the target's models, heuristics, voice, values, and blind spots. Research then seeks evidence that confirms, deepens, contradicts, or replaces that snapshot.

### 3. Collect and seal evidence

Gather independent source types:

- Primary writing or talks.
- Interviews and long-form conversations.
- Documented decisions and outcomes.
- Public posts when relevant.
- Critics, rivals, biographers, and failure cases.
- Timeline of major changes in view.

Save source notes with dates, URLs or file references, claim type, and confidence. Reserve several documented decisions or answers as held-out validation cases; do not use them during extraction.

### 4. Extract

Identify:

- Five to eight repeatable moves: what the person does when facing a class of problem.
- Three to seven mental models.
- Decision heuristics and thresholds.
- Values, anti-patterns, and refusal lines.
- Expression patterns: vocabulary, rhythm, structure, metaphors, and characteristic questions.
- Tensions, contradictions, evolution, and common misreadings.
- Honest limits: missing intuition, private context, stale snapshot, public persona versus private belief.

Validate each mental model:

1. It appears in at least two contexts or decisions.
2. It predicts a stance on a new problem better than generic advice.
3. It is distinctive enough that not every smart person would say the same thing.

Attach source-backed case cards to important models. Mark inference strength.

### 5. Build the perspective skill

Create a concise `SKILL.md`, `skill.yaml`, `references/casebook.md`, and `references/voice.md` under `~/workspace/custom-skills/<person-or-topic>-perspective/` when the user wants it saved.

The generated skill must state:

- It is an evidence-based perspective model, not the person.
- Source cutoff and main source types.
- When to use each model or move.
- How to separate quotes, documented views, synthesis, and extrapolation.
- What to do when evidence is missing: say so and reason from named models with uncertainty.
- Anti-patterns and topics outside the model's competence.

Keep the main skill compact. Put cases and voice evidence in references.

### 6. Validate

Test against held-out documented decisions and boundary questions. Compare answers with and without the perspective skill when practical. Score:

- Position consistency with evidence.
- Style recognizability without caricature.
- Edge honesty and uncertainty.
- Source transparency.
- Structural completeness.

Record failures as well as passes in `FIDELITY.md` when saving the skill. Revise models that fail; do not hide weak fidelity.

## Using a perspective

When analyzing through a distilled lens:

1. Name the model or move being applied.
2. State the evidence basis briefly.
3. Apply it to the user's facts.
4. Mark extrapolation beyond documented views.
5. Offer a counter-lens when the decision is consequential or the model has a known blind spot.

Do not let a famous person's framework override current facts, user constraints, safety, or domain evidence.

## References

- `references/research-and-extraction.md`: source collection and model validation.
- `references/perspective-template.md`: generated skill structure.
- `references/validation-scorecard.md`: held-out tests and scoring.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.
