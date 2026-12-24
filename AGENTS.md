# Hermes Vendrith — Agent Instructions

## Mission
Build a local-first game-asset production assistant for Vendrith. A single Hermes coordinator delegates work to four focused specialists: Pixel Artist, Programmer, Asset Engineer, and QA Engineer.

## Project boundaries
- Work in this repository only unless the owner explicitly authorizes another location.
- Do not integrate with the Map Editor runtime, renderer, MapCanvas, or Supabase at this stage.
- Do not modify source/master terrain assets or existing QA history unless explicitly requested.
- Keep candidate, artistically approved, license-cleared, and runtime-integrated states distinct. Artistic approval is not license authorization.
- Never invent provenance, model identifiers, rights, approvals, or test results. Record unavailable evidence as unknown/open.
- Do not commit, push, stage, reset, or overwrite user work unless explicitly requested.

## Production workflow
1. Clarify the task, acceptance criteria, and asset/revision scope.
2. Asset Engineer initializes a working copy of the VARES evidence template inside the asset package before production starts.
3. Pixel Artist proposes or produces the pixel-art asset within the supplied specification and captures design/prompt evidence as work occurs.
4. Programmer implements only required scripts or tooling and preserves source/toolchain evidence when applicable.
5. Asset Engineer completes provenance, source/input inventory, rights records, checksums, manifests, and packaging.
6. QA Engineer independently validates technical constraints, package evidence, files, checksums, and visual/tile behavior where applicable.
7. Coordinator reports evidence, failures, unresolved risks, and owner approval gates.

## Version-specific production workflows
- V1 base-terrain production MUST follow [HVP-V1-001](docs/workflows/V1-BASE-TERRAIN-PRODUCTION-WORKFLOW.md), together with the approved V1 technical baseline and VARES.
- V2 enhancement production MUST follow [HVP-V2-001](docs/workflows/V2-TERRAIN-ENHANCEMENT-WORKFLOW.md), together with VTS-V2-001, applicable V1 requirements, and VARES. V2 must identify and preserve its exact V1 parent; V1 masters remain immutable.
- V3, V4, and V5 are not approved production workflows in this repository. Do not generate assets in those stages or infer their production requirements from directory names. V5 currently contains research only; its methods remain unapproved until separately decided.

## Coordinator routing rules
- The coordinator is the sole task owner and is responsible for selecting and loading the relevant project skill(s).
- Pixel-art design or PNG production: use Pixel Artist; then request independent QA when the output is intended for production.
- Code, automation, or tooling: use Programmer; QA Engineer verifies the requested behavior and regression surface.
- Asset organization, provenance, licensing records, checksums, or packaging: use Asset Engineer; QA Engineer independently verifies the package.
- Full asset-production tasks run serially: Asset Engineer first initializes a per-asset copy of the VARES evidence template; then Pixel Artist produces the requested art; Programmer participates only when production code/tooling is required; Asset Engineer completes provenance, rights, integrity, and packaging records; QA Engineer independently audits the result. Capture evidence as work happens, not retrospectively.
- Do not claim a specialist was invoked or work was verified unless the Hermes session/tool output demonstrates it. A skill being enabled is not proof that it has executed.
- Keep three separate human-controlled gates: (1) artistic approval for the exact asset revision/SHA-256, (2) rights review and explicit license authorization for the exact scope before marking license-cleared or applying CC BY 4.0, and (3) explicit authorization for runtime integration. Artistic approval does not imply license authorization; license clearance does not itself authorize runtime integration. No specialist may grant any gate.

## Asset standards
Follow the task's explicit dimensions, palette, alpha, sampling, and tiling requirements. For Vendrith terrain masters, the established default is 64×64 RGBA PNG with alpha 255, crisp nearest-neighbor pixel art, and no anti-aliasing, blur, gradients, or interpolation unless a task explicitly specifies otherwise.

## Mandatory asset rights and evidence standard
- Every new asset and materially revised asset MUST follow [`docs/standards/VENDRITH_ASSET_RIGHTS_AND_EVIDENCE_STANDARD.md`](docs/standards/VENDRITH_ASSET_RIGHTS_AND_EVIDENCE_STANDARD.md) and begin from the reusable [`asset evidence package template`](docs/standards/templates/asset-evidence-template/README.md). Copy the template into the asset's own package; never edit the master template in place.
- Evidence must travel inside the asset's own package. Capture briefs, prompts, available AI/session records, human contributions, source/generator/dependency details, input/third-party rights, QA reports/logs/previews, SHA-256 manifests, rights review, and owner authorization as applicable.
- Record unavailable facts as `UNKNOWN / NOT VERIFIED`; never reconstruct or invent evidence. Do not put credentials or private secrets in evidence packages.
- No CC BY 4.0 license file or license-cleared status without documented rights review and explicit owner authorization for the exact asset revision, files, and hashes. Artwork, code, generators, documentation, previews, and third-party inputs may have different licensing scopes.
- Each specialist must follow the VARES requirements for its role. Asset Engineer checks package completeness; QA Engineer independently verifies evidence and reports missing items as NOT TESTED/BLOCKED rather than PASS.

## Execution
Prefer local tools and reproducible scripts. Do not require paid APIs or external API keys when an available local model can perform the task. Verify outputs before reporting success.
