# ComfyUI Workflows

Use when planning, building, reviewing, or running ComfyUI workflows for image, video, audio, 3D, vision, or text generation through a local install, cloud service, API, CLI, or MCP connector.

## Capability check

Verify the actual route before promising generation: local ComfyUI, Comfy Cloud, API endpoint, CLI, or MCP connector. Record GPU/VRAM, RAM, model files, custom nodes, workflow JSON, input media rights, output format, queue access, and cost or credits.

Do not install ComfyUI, custom nodes, models, or Python packages, and do not run workflow code, without inspecting sources and getting any required approval. Custom nodes are executable code.

## Workflow design

Define output first: media type, dimensions, duration, frame rate, style, subject, references, seed policy, batch size, and delivery format.

Build the smallest graph that proves the route:

1. Load checkpoint or separate diffusion model, VAE, text encoders, LoRAs, ControlNets, adapters, and upscalers only as needed.
2. Encode positive and negative prompts with exact text requirements separated from style language.
3. Set latent size, sampler, scheduler, steps, CFG, denoise, and seed explicitly.
4. Add reference conditioning, masks, inpainting, depth, pose, segmentation, or frame interpolation only when they solve a stated problem.
5. Decode, preview, upscale, composite, and save with metadata preserved.

Save workflow JSON with model names, node versions, seeds, prompts, and input references so the result is reproducible.

## QA

Inspect outputs at full size. Check identity, hands, text, geometry, temporal consistency, audio sync, artifacts, rights, and whether the result matches the brief. Change one variable at a time when diagnosing quality.

For video, check first, middle, and last frames plus full playback. For batch work, pilot one item before running the full queue and report completed, failed, and remaining counts.

## Boundaries

- Respect model, LoRA, dataset, voice, face, and input-media licenses.
- Do not create deceptive impersonation, fake evidence, or non-consensual intimate imagery.
- Keep private inputs local or disclose the exact cloud destination before upload.
- State when partner/API nodes send data or spend credits.
- If no ComfyUI route is available, deliver the workflow plan or JSON specification and name the missing runtime, models, or connector.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.
