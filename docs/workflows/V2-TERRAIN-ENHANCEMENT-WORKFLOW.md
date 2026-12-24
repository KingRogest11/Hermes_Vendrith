# V2 Terrain Enhancement Production Workflow

**Document ID:** HVP-V2-001  
**Version:** 1.0  
**Status:** Operational workflow aligned to VTS-V2-001

## 1. Purpose and authority

V2 enhances an existing V1 terrain master with material-appropriate lighting, shadows, highlights, surface texture/detail, thickness, depth, and volume. The controlling technical authority is **Vendrith Terrain Technical Standard V2 (VTS-V2-001, version 2.0, owner-approved 2026-12-24)**, together with applicable V1 requirements, VARES, and the asset-specific brief. Resolve conflicts with the owner before production.

V1 remains immutable. V2 is a separately stored derivative and must identify the exact V1 parent revision and SHA-256. V2 does not replace V1.

## 2. Mandatory source and change-boundary gate

Before work, verify the exact V1 asset/revision/variant, source path, SHA-256, source metadata, brief/specification, rights/provenance status, and V2 destination. If parent identity/hash is missing or ambiguous, V2 is BLOCKED.

**Protected unless owner explicitly approves a design change:** V1 base silhouette/shape, material identity, primary structure/defining clusters, boundary placement, directional semantics, topology, and required adjacency/tiling.

**Permitted within the approved brief:** material-specific lighting, highlights, shadows, contrast, texture/detail, perceived thickness, depth, and volume. A protected-feature change is not an ordinary enhancement. Do not substitute a universal pixel-change percentage for comparative review.

## 3. Serial specialist workflow

Run one specialist at a time and capture evidence as work occurs.

1. **Coordinator — scope:** identify exact V1 parent hash, V2 revision, protected features, permitted enhancements, material profile, acceptance criteria, and output paths.
2. **Asset Engineer — initialize:** copy VARES template into the separate V2 package; record parent identity/hash/metadata, V2 brief, enhancement scope, protected characteristics, source inventory, and initial hashes. V1 stays read-only.
3. **Pixel Artist — enhance:** work from a copy/read-only V1 source; preserve protected characteristics; apply only approved material-specific enhancements; keep output 64×64 and meet applicable PNG/pixel-integrity requirements. Capture prompts, available AI responses/session evidence, iterations, and decisions. Return V2 masters, change notes, parent-to-output mapping, and evidence inventory. Do not claim QA or rights clearance.
4. **Programmer — conditional:** implement only necessary reproducible generation/comparison/validation tooling. Preserve source, authorship/origin when known, dependencies, versions, settings, commands, and test evidence. Never modify V1.
5. **Asset Engineer — complete:** store V2 separately; record exact V1 parent hash for each variant; create side-by-side/overlay/difference previews as derived QA evidence; complete VARES provenance, source/input, third-party rights, manifest, and checksums. Do not assume V1 license authorization automatically covers V2.
6. **Independent QA Engineer — mandatory:** reviewer must be a different person/agent from the Pixel Artist. Inspect actual V1 source and V2 output. Verify lineage/hash, V1 immutability, 64×64 output, pixel integrity, structural preservation, visual enhancement, applicable tiling, and package evidence. Inspect at native 64×64, 32×32 logical view, 200%, and 400% nearest-neighbor; use 3×3 and 5×5 tiling previews where applicable. Apply asset-specific topology; visual continuity need not mean identical RGB edge pixels. Mark each criterion PASS, FAIL, NOT TESTED, or BLOCKED with evidence. Preserve failures/re-tests. Independent QA PASS is required before owner artistic approval/release review.
7. **Owner — artistic approval:** review exact V1/V2 comparison and V2 hashes; approve/reject exact revision. This is not rights or license authorization.
8. **Rights/release gates:** review V1 lineage, V2 contributions, AI/tool terms, added inputs, and exact rights scope. Owner license authorization must identify exact V2 files/hashes; do not assume V1 authorization covers derivatives. Release authority checks VARES, VTS-V2, independent QA PASS, owner approval, rights clearance, license authorization, attribution, manifests, and archive integrity. Runtime integration remains separate.

## 4. V2 QA acceptance matrix

Every applicable VTS-V2 and brief criterion must have a row; do not omit missing-evidence criteria. At minimum cover:

- **Lineage:** exact V1 parent asset/revision/variant, source SHA-256, and metadata.
- **V1 preservation:** source hash unchanged and source master byte-for-byte untouched.
- **Output:** V2 PNG is 64×64 with required color/alpha properties.
- **Pixel integrity:** crisp pixels; no unintended anti-aliasing, blur, gradients, or interpolation.
- **Structure:** silhouette, material identity, primary structure, boundaries, and topology retained.
- **Enhancement:** material-appropriate lighting, shadows, highlights, texture, thickness/depth/volume as specified.
- **Comparison:** actual V1/V2 side-by-side and useful overlay/difference evidence.
- **Scale:** native 64×64, 32×32 logical view, 200%, and 400% nearest-neighbor.
- **Tiling:** 3×3 and 5×5 previews where applicable; topology-specific continuity review.
- **Evidence/package:** VARES records, provenance, source inventory, rights records, manifest, and checksums.

Each criterion receives exactly one status: PASS, FAIL, NOT TESTED, or BLOCKED. PASS requires executed evidence. Explain any NOT APPLICABLE criterion.

## 5. Material Visual Profile

Do not apply one universal lighting, shadow, highlight, or texture preset to all terrain families. Before production, record the material-specific appearance goals and constraints (for example light direction, highlight behavior, shadow depth, contrast, texture scale, thickness, and volume). Values not specified remain UNKNOWN / NOT SPECIFIED, not invented. The profile guides both the artist and independent reviewer.

## 6. Revision, outputs, and stop conditions

V1 masters are immutable inputs; V2 outputs live in a separate package. Any V2 change creates a new revision, new hashes, comparisons, and independent QA. Preserve all prompts, outputs, failures, fixes, QA reports, approvals, and rights decisions. No QA, artistic approval, or license authorization transfers automatically between versions/revisions.

The V2 package contains V2 masters, exact V1 parent identity/hash, brief and material profile, protected/permitted change notes, available prompts/session/source/tool evidence, comparative previews, independent QA report/logs/re-tests, SHA-256 and package inventory, and rights/release records only when gates are satisfied.

Stop as OPEN/BLOCKED if parent lineage/hash is unclear, V1 would need modification, a protected feature changes without approval, criteria/profile are ambiguous, independent QA is unavailable, mandatory QA fails, or rights evidence is insufficient.

**V2 completion is not V1 replacement, public release, or runtime integration.**
