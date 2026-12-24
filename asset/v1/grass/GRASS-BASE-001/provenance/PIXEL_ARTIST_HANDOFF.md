# Pixel Artist Handoff — GRASS-BASE-001 V1

## Task
Produce the V1 master for GRASS-BASE-001 only. Read and obey `AGENTS.md`, `docs/workflows/V1-BASE-TERRAIN-PRODUCTION-WORKFLOW.md`, `docs/standards/VENDRITH_TERRAIN_TECHNICAL_BASELINE_V1.md`, `docs/standards/VENDRITH_ASSET_RIGHTS_AND_EVIDENCE_STANDARD.md`, the Pixel Artist skill, and the asset files `ASSET_SPEC.md` and `CREATIVE_BRIEF.md`.

## Output
Create exactly one master at:
`asset/v1/grass/GRASS-BASE-001/masters/grass-base-001-v1.png`

## Acceptance criteria
1. 64×64 PNG, RGBA, 8 bits/channel, alpha=255 for every pixel.
2. Exactly six RGB colors, no others: shadow `#356A34`; base `#4F8C3D`; mid `#65A34A`; light `#83B85A`; highlight `#9BCB6C`; sparse dry accent `#B1B85F`.
3. Top-down temperate grass; simple, natural base forms; calm, restrained, readable pixel clusters.
4. Seamless tiling on BOTH axes. Left/right opposite edges and top/bottom opposite edges must match pixel-for-pixel. Avoid a conspicuous repeated grid or single central motif. Inspect a 3×3 nearest-neighbor tiled preview.
5. Crisp hard pixel edges only. No antialiasing, blur, gradients, interpolation, or semitransparency.
6. No V2 lighting/depth/volume/thickness, transition features, flowers, rocks, paths, props, labels, borders, or runtime integration.

## Constraints and evidence
- Prefer reproducible local procedural pixel-art construction (Python/Pillow); do not use paid APIs or external image services.
- Preserve any generation script/source, dependency/tool/version/command details in the asset package `source/` and provenance records where applicable.
- Capture actual instructions, design/iteration notes, source/output relationship, and available tool/session evidence contemporaneously under `provenance/`.
- Record human/AI contribution honestly. Do not claim a Gemini session if none was used. Do not fabricate prompts, model/build IDs, session identifiers, dates, authorship, or rights. Unknown facts remain `UNKNOWN / NOT VERIFIED`.
- Do not modify any other asset, the specification, creative brief, or prior QA history. If an acceptance criterion cannot be met without changing the approved brief, stop and report BLOCKED.
- Before handoff, programmatically inspect the actual PNG for dimensions, mode, alpha, exact palette, and both edge equalities; generate a 3×3 tiled preview. These are production self-checks, NOT independent QA.
- Report exact files changed, methods, checks/results, SHA-256, deviations, and unresolved evidence.
- Do not claim independent QA, owner artistic approval, rights clearance, CC BY 4.0, release, or runtime authorization.
