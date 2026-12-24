# V1 Base Terrain Production Workflow

**Document ID:** HVP-V1-001  
**Version:** 1.0  
**Status:** Operational workflow aligned to the approved V1 baseline

## 1. Purpose and authority

V1 produces the foundational terrain master: material identity, base silhouette, major pixel clusters, surface structure, and explicitly specified directional or tiling behavior. This workflow operationalizes the approved V1 technical baseline and VARES; it does not replace or relax either. If a conflict appears, stop and obtain owner clarification.

V1 is not a V2 enhancement pass. Do not add V2-only lighting, dimensionality, thickness, or surface-enhancement treatment unless the V1 brief explicitly requires it.

## 2. Pre-production gate

Coordinator records the asset ID, terrain family, revision, variants, intended use, approved brief, exact acceptance criteria, references/inputs, rights status, output paths, and unresolved questions.

Asset Engineer first copies the canonical VARES evidence template into the asset's own package. Record source inventory and pre-production hashes. Keep original inputs read-only. Missing acceptance-critical details are OPEN/BLOCKED; do not invent palette counts, edge directions, reference permissions, or technical constraints.

## 3. Serial specialist workflow

Run one specialist at a time; do not overlap model/specialist work.

1. **Coordinator — scope:** define task, inputs, constraints, outputs, and acceptance criteria in a written handoff.
2. **Asset Engineer — initialize:** copy VARES template; populate identity/specification/brief; inventory sources and hashes; initialize evidence checklist.
3. **Pixel Artist — create V1:** produce only the base terrain described by the brief. Follow required dimensions, PNG mode, alpha, palette, silhouette, crisp-pixel, sampling, and tiling rules. Capture prompts, instructions, available AI responses/session evidence, iterations, and variant decisions as work occurs. Return masters, variant inventory, notes, deviations, and evidence inventory. Do not claim QA, rights clearance, or release.
4. **Programmer — conditional:** participate only if approved generation/validation/packaging tooling is needed. Preserve source, authorship/origin when known, dependencies, versions, settings, commands, and test evidence.
5. **Asset Engineer — complete:** preserve exact master bytes; complete provenance, human/AI contribution, source/input, third-party rights, manifest, and package records; generate final SHA-256. Unknowns remain UNKNOWN / NOT VERIFIED. No license file without exact-scope rights review and owner authorization.
6. **Independent QA Engineer — verify:** reviewer must be a different person/agent from the Pixel Artist. Inspect actual master files and evidence against every applicable V1 baseline/brief criterion. Run applicable automated and visual checks; preserve commands, versions, logs, previews, and revision-specific report. Mark every criterion PASS, FAIL, NOT TESTED, or BLOCKED. PASS requires executed evidence. Preserve failures and re-test history; QA does not silently repair masters.
7. **Owner — artistic approval:** review exact revision and hashes; record approval/rejection/requested revision. Approval does not transfer to other revisions or variants.
8. **Rights and release gates:** rights reviewer assesses provenance, inputs, AI/service terms, third-party material, and scope. Owner explicitly authorizes any license for exact files/revision/hashes. Release authority verifies VARES, QA, owner approval, rights authorization, attribution, manifests, and archive integrity. Runtime integration is a separate authorization.

## 4. V1 acceptance

Use the approved V1 baseline and asset-specific brief as the source of truth. The QA matrix must cover applicable dimensions, PNG/color/alpha properties, pixel integrity, silhouette/material identity, palette constraints, structure/boundaries/orientation, required tiling/adjacency, variant completeness, file integrity, and evidence-package completeness. Do not assume all terrain families share the same palette or edge rules. Explain NOT APPLICABLE items.

## 5. Preservation and revision

Never overwrite an approved or historical V1 master. Any change creates a new revision, new hashes, and new QA. Preserve prompts, outputs, failures, fixes, QA reports, approvals, and rights decisions. A revision does not inherit QA, artistic approval, or license authorization from its parent.

## 6. Required outputs and stop conditions

The asset package contains VARES records, exact master PNGs, brief/specification, available prompts/responses/session evidence, human/AI/tool/source records, third-party input inventory, independent QA report/logs/previews, SHA-256 manifest, package inventory, and rights/authorization/release records only when applicable.

Stop as OPEN/BLOCKED if source rights or identity are unclear, the brief conflicts with the baseline, required evidence is missing, independent QA is unavailable, mandatory QA fails, or proposed license scope lacks supporting rights evidence.

**V1 completion is not public release or runtime integration.**
