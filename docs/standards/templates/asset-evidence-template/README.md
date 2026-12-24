# [ASSET-ID] — Evidence Package

> **Template status:** TEMPLATE ONLY — NOT EVIDENCE, NOT QA APPROVAL, NOT RIGHTS CLEARANCE, AND NOT A LICENSE GRANT.

Copy this directory into the asset's own package and rename it to the asset ID/revision. Replace every `[PLACEHOLDER]`. Remove only sections that are genuinely not applicable and explain why. Never leave a placeholder that could be mistaken for a verified fact.

## Quick identity

- Asset ID: [ASSET-ID]
- Asset name: [NAME]
- Revision: [REVISION]
- Package created: [YYYY-MM-DD / UNKNOWN]
- Package maintainer: [NAME / UNKNOWN]
- Current state: `PRODUCTION CANDIDATE — PENDING QA AND LICENSE APPROVAL`

## Package map

- `ASSET_SPEC.md` — identity and acceptance criteria.
- `CREATIVE_BRIEF.md` — approved creative direction and scope.
- `masters/` — exact master deliverables; do not alter after approval.
- `provenance/` — human, AI, prompt, session, and tool records.
- `source/` — source scripts, generators, dependencies, and input inventory.
- `qa/` — test criteria, scripts, logs, reports, and previews.
- `rights/` — third-party review, rights assessment, and owner authorization.
- `integrity/` — package inventory and SHA-256 checksums.
- `release/` — release decision and attribution. A license file is added only after authorization.

## How to use

1. Copy this template into the asset package; do not edit the template in place.
2. Fill in the asset identity, scope, and acceptance criteria before production.
3. Capture original prompts, responses, session exports, source files, and production records as they are created. Do not reconstruct missing historical evidence.
4. Record unknown facts as `UNKNOWN / NOT VERIFIED`, with reason and follow-up owner.
5. Store the actual master files and relevant evidence inside this package.
6. Run QA and record actual commands, versions, logs, and results.
7. Complete rights review and obtain explicit owner authorization for the exact files/revision/hashes before applying any public license.
8. Recompute checksums after the package is finalized and verify the archive contents against the manifest.

## Evidence status vocabulary

Use only evidence-backed statuses:
- `VERIFIED` — checked against the cited/source evidence.
- `DECLARED` — stated by a person but not independently corroborated.
- `UNKNOWN` — the fact is not known.
- `NOT VERIFIED` — evidence may exist but has not been checked.
- `NOT APPLICABLE` — explain why the item does not apply.

For QA criteria use `PASS`, `FAIL`, `NOT TESTED`, or `BLOCKED`. Never use PASS for a skipped or inferred check.

## Important restrictions

- Do not put passwords, API keys, access tokens, or unrelated personal data in this package.
- Do not claim authorship of code/pixels based only on project direction or supervision.
- Do not assume AI output, clean-room production, or an SPDX identifier proves ownership.
- Do not include a CC BY 4.0 `LICENSE` file until exact-scope rights clearance and owner authorization are documented.
- Do not silently modify masters or historical QA evidence. Make a new revision and preserve the old one.

**Controlling policy:** [VARES](../../VENDRITH_ASSET_RIGHTS_AND_EVIDENCE_STANDARD.md).
