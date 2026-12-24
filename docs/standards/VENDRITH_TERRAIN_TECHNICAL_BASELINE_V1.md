# Vendrith Terrain Technical Baseline V1

**Document ID:** VTTB-V1-001  
**Version:** 1.0-draft  
**Status:** DRAFT — pending explicit owner approval  
**Prepared:** 2026-12-24  
**Scope:** Foundational V1 terrain master assets in the Vendrith project  
**Related standards:** HVP-V1-001; VARES-001

## 1. Purpose and authority

This document records the project-wide technical and governance requirements for producing V1 terrain masters. It is used together with the asset-specific creative brief and specification. It does not define the visual design of every terrain family and does not replace HVP-V1-001 or VARES-001.

An asset-specific brief must define its material identity, visual structure, palette rules, and required boundary behavior. If this baseline, the asset brief, or available evidence conflict, stop and obtain owner clarification. Do not silently choose a value or infer a missing requirement.

This is a draft prepared from decisions already made by the project owner. It becomes an approved baseline only after explicit owner approval.

## 2. Master image requirements

Every V1 terrain master must meet the following global technical requirements:

| Property | Requirement |
|---|---|
| File format | PNG |
| Dimensions | Exactly 64 × 64 pixels |
| Color mode | RGBA |
| Channel depth | 8 bits per channel |
| Alpha | Every pixel must have alpha = 255 (fully opaque) |
| Pixel rendering | Crisp pixel art |
| Sampling | Nearest-neighbor |
| Anti-aliasing | Prohibited |
| Blur / softening | Prohibited |
| Gradients | Prohibited |
| Interpolation / resampling that creates blended colors | Prohibited |

The master is the authoritative source image for that V1 revision. Do not resize, filter, recolor, optimize destructively, or otherwise alter its pixel data after approval. Any required change must produce a new revision.

## 3. Palette and material-specific design

There is no universal V1 palette size, color count, or palette shared by all terrain families.

Each asset's approved brief must specify, as applicable:
- exact palette colors (preferably explicit hexadecimal values);
- palette count or whether additional colors are permitted;
- the intended role of each color;
- any restrictions on color usage, contrast, or accents.

QA must compare the master against that asset-specific palette specification. A color-count or palette mismatch is a failure when the brief makes the palette/count restrictive. Do not impose a six-color, eight-color, or other global palette rule on unrelated assets.

## 4. Tiling and boundary behavior

Tiling is asset-specific. Seamless tiling must never be assumed merely because an asset is terrain.

For each axis, the asset-specific brief must explicitly declare one of these states:
- **REQUIRED** — the opposite boundaries on that axis must satisfy the specified seamless rule.
- **NOT_REQUIRED** — seamless continuity on that axis is not an acceptance requirement.
- **NOT_APPLICABLE** — that axis does not apply to the asset's intended construction or use; the reason must be recorded.

For each axis marked REQUIRED, the brief must define the boundary condition sufficiently for QA to test it. Where exact edge matching is the declared rule, the first and last pixel columns (horizontal axis) or rows (vertical axis) must match exactly, pixel-for-pixel, including RGBA values.

QA must test every REQUIRED axis. A violation of a required boundary condition is **QA FAIL**. A NOT_REQUIRED axis is not a failure merely because its edges differ. NOT_APPLICABLE must include a reason. No axis may be left implicit.

## 5. Asset-specific acceptance criteria

Before production, each asset package must contain an approved brief/specification that identifies:
- asset ID, terrain family, revision, and intended use;
- material identity and top-down visual direction where applicable;
- base silhouette and major pixel-cluster / surface-structure expectations;
- palette rules and any color-role constraints;
- dimensions, format, color mode, channel depth, and alpha;
- sampling and pixel-integrity requirements;
- horizontal and vertical boundary status, with testable conditions for REQUIRED axes;
- explicit exclusions (for example, props, transition features, borders, or effects) where applicable;
- output variants and their required names, if variants are in scope.

Do not invent visual details or acceptance criteria that the owner has not approved. Missing acceptance-critical details are OPEN/BLOCKED and must be resolved before production.

## 6. QA requirements

Every production-intended V1 revision requires all three QA/approval layers:

1. **Automated technical QA** — execute checks for file validity, dimensions, PNG/RGBA mode, channel depth, alpha, palette constraints, pixel integrity, hashes, and all other objectively testable brief requirements.
2. **Independent visual QA** — a reviewer other than the Pixel Artist inspects the actual master at native scale and relevant enlarged/repeated previews. Review material identity, silhouette, cluster structure, visual defects, and every applicable boundary/tiling requirement. Preserve visual evidence.
3. **Owner review and decision** — the owner makes the final artistic approval decision for the exact revision and SHA-256. Specialist or coordinator opinion is not a substitute for owner approval.

Every QA criterion must be marked **PASS**, **FAIL**, **NOT TESTED**, or **BLOCKED**. PASS requires an executed test or documented inspection and supporting evidence. Do not mark unexecuted checks as PASS. Automated QA and visual QA results must remain distinguishable.

A revision cannot receive final V1 acceptance without all applicable QA layers being documented and the owner's decision being recorded.

## 7. QA failures, corrections, and retesting

Record every QA failure. Preserve the original failed result, diagnostic evidence, analysis, proposed correction, changed revision, and retest result.

A correction must not erase or rewrite historical QA evidence. Corrections to a master create a new revision and new SHA-256 values. Re-run every affected test and any regression checks required by the change. A previous failure remains in the history even when a later revision passes.

A QA Engineer reports findings and does not silently repair or replace the Pixel Artist's master.

## 8. Revision and change control

- V1 master files are immutable after approval.
- Every material change creates a new, explicitly identified revision.
- Each revision has its own master files, SHA-256 manifest, QA report, visual evidence, and owner decision.
- QA results and approvals do not transfer automatically between revisions or variants.
- Preserve superseded revisions and their evidence; do not overwrite or delete historical masters.
- Record the reason, scope, author/contributor, date, and affected files for each change.

Use the established asset ID and revision identity consistently across package paths, documentation, manifests, QA reports, and approval records. Existing historical IDs are not to be renamed merely to conform to a newer naming preference; document any legacy-ID exception.

## 9. Metadata, manifests, previews, and package integrity

Each asset package must identify the asset and revision and provide a manifest that lists the package contents and each file's role/status. Record applicable master metadata, including dimensions, format, color mode, bit depth, alpha characteristics, and SHA-256.

Generate SHA-256 checksums from the exact final files. Verify the checksums after packaging. A checksum establishes file-byte identity only; it does not establish authorship, ownership, artistic approval, or licensing rights.

Retain useful previews as evidence, clearly labelled as previews and never confused with masters. For tiled terrain, include repeated previews sufficient to inspect the declared boundary behavior. Any enlarged preview must use nearest-neighbor scaling so that it does not introduce blended pixels. Preview dimensions, scale, and generation method must be documented.

Do not create empty evidence files merely to imply completion. Mark unavailable or not-applicable categories accurately in the package manifest.

## 10. Provenance, rights, licensing, and owner authorization

VARES-001 is mandatory for every new asset and materially revised asset revision. Evidence must travel with the asset package.

Record human contributions, AI/service usage, prompts and responses where available, model/build details where known, source code/generators/rasterizers, dependencies, source inputs, third-party materials, applicable terms and licenses, QA evidence, and unresolved questions. Unknown facts must be marked **UNKNOWN / NOT VERIFIED**; never guess or reconstruct missing evidence as fact.

Technical QA, artistic approval, rights review, owner license authorization, release approval, and runtime integration are separate decisions.

No rights-cleared status or public license may be applied without an evidence-based rights review and explicit owner authorization for the exact asset revision, files, and SHA-256 hashes. In particular, CC BY 4.0 must not be assumed or applied by default. Different package components may require separate rights and licensing treatment.

## 11. Cross-asset consistency

All V1 terrain masters share the global technical requirements in Section 2 and the evidence/governance requirements in this document and VARES-001.

Visual identity, palette, color count, material texture, silhouette, boundary behavior, and variant structure remain asset-specific unless the owner separately approves a shared family specification. Consistency must not be achieved by forcing unrelated terrain materials into the same palette or visual pattern.

## 12. Lifecycle, archive, backup, and audit

Maintain clear distinctions between candidate, QA-passed, artistically approved, rights-cleared, owner-license-authorized, release-approved, and runtime-integrated states. No state implies a later gate.

Preserve the complete revision and QA history, source/input evidence, approvals, rights records, manifests, and release records. Archive superseded or closed revisions without deleting their evidence. Maintain verified backups of authoritative asset packages and retain enough information to audit which exact bytes were reviewed and approved.

Publication/release requires the full release gate: applicable QA completion, independent visual review, owner artistic approval, provenance and documentation review, rights assessment, explicit license authorization for the exact scope where a license is to be applied, verified hashes/manifests/package integrity, and release authorization. A production or QA pass alone is not permission to publish.

Runtime integration is a separate owner-controlled authorization and is not implied by V1 completion or publication approval.

## 13. Required release gate

A V1 asset may be marked **RELEASE APPROVED** only when all applicable requirements below are satisfied and evidenced:

- [ ] Approved asset-specific brief and specification are present.
- [ ] Master files satisfy the global technical requirements and all applicable asset-specific constraints.
- [ ] Automated technical QA is complete and passing.
- [ ] Independent visual QA is complete and passing, with retained evidence.
- [ ] Owner artistic approval is recorded against the exact revision and SHA-256.
- [ ] VARES provenance, source/input inventory, and documentation are complete or explicitly resolved.
- [ ] Rights review supports the proposed release scope; exclusions and unresolved issues are explicit.
- [ ] Owner license authorization exists for the exact files/revision/hashes before a public license is applied.
- [ ] SHA-256 manifest and package manifest are complete and verified.
- [ ] Required previews, archive records, and backup/integrity checks are retained.
- [ ] Release decision and attribution/notices agree with the authorized scope.

If any required item is missing, failed, or unresolved, the asset remains blocked from release. Do not downgrade or waive a gate without explicit owner decision and a documented scope change.

## 14. Explicit non-goals

This baseline does not:
- define one universal palette or color count;
- require seamless tiling on every asset or both axes by default;
- prescribe a universal visual texture or silhouette for all terrain;
- authorize changes to existing masters or historical QA records;
- authorize Map Editor/renderer/MapCanvas integration or Supabase integration;
- grant copyright ownership, rights clearance, a public license, or runtime permission.

## 15. Approval record

**Owner approval status:** APPROVED.  
**Approved version:** 1.0.  
**Approval date:** 2026-12-24.  
**Approval channel:** Explicit owner confirmation in the project conversation.  
**Approval scope:** All project-wide V1 terrain baseline requirements in this document, subject to any asset-specific brief and documented exceptions. This approval does not approve any individual asset, clear third-party rights, grant a public license, authorize runtime integration, or authorize release.

