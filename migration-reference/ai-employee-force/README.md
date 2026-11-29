# AI Employee Force migration reference

Source: AI-employee-force/ai-employee-force.github.io, commit `01ff3fd6848d7b603bc87ea988eff2d3043efcea`. These are historical product-design references, not a second active application. Preserve the original MIT notice in LICENSE. Original file paths are retained. The canonical Agents Foundry website and governed employee-agent-platform remain unchanged.

## Reuse decisions

- Agent catalog and profile presentation: map only to verified, versioned Agents Foundry roles. Do not advertise mock catalog roles as executable.
- Starter prompts and structured output examples: adapt to supported workflows and evaluation fixtures after review.
- Handoff UX: adapt to the control plane; do not port client-side orchestration or treat mock outputs as evidence.
- Pricing and billing presentation: design reference only; no payment integration or credit enforcement is implemented by these files.
- Portrait notes and asset references: review asset provenance and deduplicate against Agents Foundry artwork before publishing. Binary assets are not included in this selective import.
- Do not import localStorage-only authentication, simulated execution fallback, mock billing, or separate scaffolds into production.

## Closure gate

Before deleting AI-employee-force, transfer or mirror all six repositories (including history, branches, tags, assets and relevant issue/release metadata), verify destination refs and asset bytes, inspect any Pages/domain/integration dependencies, and confirm an independent backup. The selective reference folder does not meet that gate. No production changes or acceptance are claimed.
