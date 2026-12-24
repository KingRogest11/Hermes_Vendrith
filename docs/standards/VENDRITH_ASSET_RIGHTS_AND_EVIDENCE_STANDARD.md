# Vendrith Asset Rights & Evidence Standard (VARES)

**Document ID:** VARES-001  
**Version:** 1.0  
**Status:** Mandatory project standard  
**Applies to:** Every new Vendrith asset and every materially revised asset revision  
**Owner authority:** Project owner retains all artistic, rights, licensing, and release decisions

## 1. Purpose

Every asset package must contain the evidence needed to understand how the asset was specified, created, processed, tested, attributed, and cleared for release. Evidence must be stored inside that asset's own package so that a future reviewer does not need to reconstruct the history from scattered chats, drives, or unrelated folders.

This standard establishes an evidence and release process. It does not itself establish copyright ownership, guarantee that an AI output is copyrightable, or grant a license.

## 2. Non-negotiable rules

1. **Evidence travels with the asset.** Store the records and available supporting files inside the asset package under `evidence/`, `provenance/`, `qa/`, and `rights/` as applicable. Do not rely only on external chat history or a separate project-wide folder.
2. **Never fabricate evidence.** Record unavailable facts as `UNKNOWN` or `NOT VERIFIED`, with a short explanation and the person/system expected to resolve them.
3. **Preserve originals.** Master files, original prompts/exports, source inputs, and historical QA records must not be silently edited, normalized, replaced, or deleted. Create a new revision when a change is required.
4. **Separate decisions.** Technical QA, artistic approval, rights clearance, owner license authorization, and runtime integration are distinct gates.
5. **Scope every decision.** Bind approvals and license authorizations to the exact asset ID, revision, files, and SHA-256 hashes covered.
6. **No automatic CC BY label.** A clean-room claim, AI-generated label, artistic approval, successful QA, SPDX identifier, or possession of a file does not by itself establish the right to license it.
7. **No hidden third-party grant.** Do not claim rights over third-party material beyond the rights and permissions actually held.
8. **No credentials or private secrets.** Never put API keys, passwords, access tokens, private account recovery data, or unrelated personal data in an evidence package. Redact them from exports without altering the evidentiary facts.

## 3. Required package layout

Adapt filenames to the asset type, but retain the evidence categories. Do not create empty files merely to simulate completion; mark a category not applicable or unavailable in the manifest.

```text
ASSET-ID/
├── README.md
├── ASSET_SPEC.md
├── CREATIVE_BRIEF.md
├── masters/
│   └── *.png
├── provenance/
│   ├── PROVENANCE.md
│   ├── HUMAN_CONTRIBUTIONS.md
│   ├── AI_USAGE.md
│   ├── PROMPTS/
│   ├── SESSION_RECORDS/
│   ├── TOOL_VERSIONS.md
│   └── SOURCE_INVENTORY.md
├── source/
│   ├── scripts/
│   ├── generators/
│   └── dependencies/
├── qa/
│   ├── QA_REPORT.md
│   ├── QA_LOGS/
│   ├── SCRIPTS/
│   └── PREVIEWS/
├── rights/
│   ├── RIGHTS_REVIEW.md
│   ├── THIRD_PARTY_MATERIALS.md
│   ├── LICENSE_EVIDENCE/
│   └── OWNER_AUTHORIZATION.md
├── integrity/
│   ├── SHA256SUMS.txt
│   └── PACKAGE_MANIFEST.md
└── release/
    ├── RELEASE_DECISION.md
    ├── ATTRIBUTION.md
    ├── LICENSE
    └── RELEASE_MANIFEST.md
```

The `release/LICENSE` file is included only after the owner has authorized that exact license and scope. Before then, state clearly that no public license has been authorized; do not place a draft CC BY license where it could be mistaken for an effective grant.

## 4. Evidence required for every asset

### 4.1 Identity and specification
- Asset ID, title, type, revision, variant names, intended use, and package date.
- Exact technical and creative acceptance criteria, including dimensions, format, color mode, alpha, palette constraints, sampling, tiling, and exclusions when relevant.
- Identify the authoritative brief and record any approved changes to it.

### 4.2 Human contributions
Record the actual human contributions, such as:
- authored brief, prompts, constraints, and production instructions;
- creative direction, iteration choices, edits, and selection among variants;
- code or script authorship, manual pixel edits, compositing, cleanup, and review;
- decisions and approvals, with date and exact revision/hash.

Do not infer that a person wrote code or created individual pixels merely because they directed the workflow. Distinguish direction, supervision, implementation, and review.

### 4.3 AI and tool provenance
Record, when available:
- service/product and interface used;
- model name and model/build/version;
- date or date range and timezone, if known;
- task performed by the AI system;
- exact prompts/instructions and relevant responses or output records;
- session/export identifiers or contemporaneous session records;
- tools, scripts, libraries, generator, rasterizer, and relevant versions.

For the user's ordinary Gemini-app workflow, record only facts actually supplied or evidenced. If the exact model/build, session export, or date is unavailable, state `UNKNOWN / NOT VERIFIED`; never guess a model identifier or reconstruct a prompt as if it were original.

### 4.4 Source code and production inputs
- Preserve the actual generator, scripts, notebooks, configuration, dependencies, and rasterizer where available.
- Identify authorship and origin of each source component where known.
- Record all supplied source images, references, textures, fonts, palettes, code, libraries, and other inputs.
- Include relevant license texts, permissions, attribution obligations, and source links or evidence copies when lawful and practical.
- If a component is unavailable, describe what is missing and whether the output can be reproduced.

### 4.5 Master files and integrity
- Store the exact delivered master files under `masters/`.
- Record filename, dimensions, format, color mode, bit depth, alpha characteristics, and other applicable metadata.
- Generate SHA-256 checksums from the final files and include them in `integrity/SHA256SUMS.txt`.
- Include a package manifest that lists every file and its role/status.
- Recompute and verify hashes after packaging. A hash identifies bytes; it does not prove authorship, ownership, or license rights.

### 4.6 QA evidence
- Preserve acceptance criteria, test scripts, tool/library versions, exact commands, logs, reports, and relevant previews.
- Record each criterion as `PASS`, `FAIL`, `NOT TESTED`, or `BLOCKED`, with evidence or the exact reason it could not be tested.
- Keep automated checks separate from visual review.
- A test is `PASS` only when actually executed and supported by evidence.
- Do not overwrite historical QA reports. Add a dated/revision-specific report for each new QA run.

### 4.7 Rights and license evidence
Record:
- proposed licensor and the basis on which that party claims authority to license;
- relevant human contributions and AI/tool involvement;
- third-party material and its license/permission status;
- applicable service/provider terms or other restrictions reviewed;
- rights questions, exclusions, limitations, and unresolved facts;
- exact scope proposed for licensing (files, revisions, hashes, and any exclusions).

A rights review is an evidence-based assessment, not a guarantee of legal outcome. Where ownership, AI-generated copyright status, employment/commission rights, third-party rights, or jurisdiction-specific law is uncertain, leave the issue open and obtain qualified legal advice before release.

## 5. CC BY 4.0 release requirements

CC BY 4.0 may be applied only after all of the following are documented:

1. The proposed licensor is identified.
2. There is a documented and reasonable basis that the licensor owns or controls the copyright and other rights necessary to grant the proposed permissions, or has obtained the required permissions.
3. The status of all third-party inputs and incorporated material has been reviewed. Material not covered by the license is clearly identified and excluded.
4. Relevant AI/service terms, source licenses, and other contractual restrictions have been reviewed where applicable.
5. The exact licensed scope is stated by asset ID, revision, filenames, and SHA-256 hashes.
6. The owner has explicitly authorized CC BY 4.0 for that exact scope in a dated authorization record.
7. Required attribution and notices are prepared, and the package includes the correct CC BY 4.0 legal-code link and license text after authorization.

CC BY 4.0 requires appropriate credit, a link to the license, and an indication of changes where applicable. It does not let a licensor grant rights they do not hold, and it does not remove rights or legal obligations outside the licensor's authority. CC public licenses are generally irrevocable for recipients who receive the licensed material under the terms; therefore, authorization must be deliberate.

**Do not assume the same license applies to every component.** Artwork/PNG files, source code, scripts, generators, dependencies, documentation, previews, and third-party inputs may require separate treatment. CC licenses are generally not recommended for software; use an appropriate software license for code only after its own rights review and authorization.

## 6. Status model and release gates

Use the following states in records and asset registers:

1. `PRODUCTION CANDIDATE — PENDING QA AND LICENSE APPROVAL`
2. `PROVENANCE COMPLETE` (all required evidence is present, or unavailable facts are explicitly recorded and accepted as unresolved)
3. `TECHNICAL QA PASS`
4. `ARTISTIC APPROVED` (owner decision for the exact revision/hash)
5. `RIGHTS CLEARED` (rights assessment supports the stated scope; unresolved blockers are absent)
6. `OWNER LICENSE AUTHORIZED` (explicit authorization for the exact license and scope)
7. `RELEASE APPROVED`

These are not automatic transitions. A status may be withheld, reverted, or scoped to only part of a package. If a required rights fact remains unresolved, do not mark the affected material `RIGHTS CLEARED` or apply CC BY 4.0. Runtime integration is a separate approval and is not implied by release approval.

## 7. Owner authorization record

The authorization record must identify:
- asset ID and revision;
- exact filenames and SHA-256 hashes;
- license name and version (for example, Creative Commons Attribution 4.0 International);
- what is included and explicitly excluded;
- attribution/notice text or where it is located;
- owner decision, date, and any conditions.

An approval of one revision or hash does not automatically authorize another revision, derivative, source script, preview, or document.

## 8. Roles and enforcement

- **Pixel Artist:** preserves the brief, prompts, design iterations, variant decisions, and source/output relationships; does not make rights or release decisions.
- **Programmer:** preserves source code, generator/rasterizer details, dependency versions, authorship information when known, and reproducible commands/tests.
- **Asset Engineer:** assembles the complete per-asset evidence package, rights records, checksums, manifests, and release documents; never invents missing facts or grants owner authorization.
- **QA Engineer:** independently checks package completeness and technical/visual criteria; preserves reports/logs and never grants artistic approval or license authorization.
- **Hermes coordinator:** ensures the required specialists follow this standard, routes work serially, and reports every unresolved gate. It cannot substitute for owner decisions.

No asset-production task is complete for release packaging until its evidence package has been checked against this standard. If evidence is missing, the asset may remain a candidate, but the missing items and blockers must be explicit.

## 9. Minimum completion checklist

- [ ] Asset identity, revision, specification, and brief are present.
- [ ] Human contributions are recorded without overstating authorship.
- [ ] AI/tool provenance, prompts, and session evidence are included where available; unknowns are explicit.
- [ ] Source scripts, generators, dependencies, and inputs are inventoried.
- [ ] Third-party materials and permissions are reviewed or marked open.
- [ ] Exact master files and SHA-256 checksums are included.
- [ ] QA criteria, logs, scripts, reports, and previews are included as applicable.
- [ ] Rights review states the licensor, scope, exclusions, evidence, and open questions.
- [ ] Owner authorization exists for the exact license/scope before any public license is applied.
- [ ] Attribution, license, package manifest, and release decision agree with one another.
- [ ] Final archive inventory and hashes have been verified.

## 10. Standard template and required workflow

The canonical starter package is [`docs/standards/templates/asset-evidence-template/`](templates/asset-evidence-template/README.md). For every new asset or materially revised revision, Asset Engineer must copy this template into the asset's own package before production evidence is collected. The copy is the working package; the repository template must remain unchanged.

Pixel Artist and Programmer contribute their role-specific records as work occurs. Asset Engineer maintains the package inventory and ensures original evidence is copied into the package. QA Engineer audits the package against this standard and records actual results. Hermes coordinator must not treat a template copy or filled-in form as proof that a claim is true.

The template intentionally contains no ready-to-use public license file and no pre-filled PASS/approval state. Generate the real `SHA256SUMS.txt` from final files; do not rename the example `.template` file and treat it as a valid checksum manifest.

## 11. References

- Creative Commons Attribution 4.0 International: https://creativecommons.org/licenses/by/4.0/
- CC BY 4.0 Legal Code: https://creativecommons.org/licenses/by/4.0/legalcode
- Creative Commons guidance on licensing your work and third-party material: https://creativecommons.org/share-your-work/
- Indonesian Copyright Act, Law No. 28 of 2014: https://peraturan.bpk.go.id/Details/38690/uu-no-28-tahun-2014

These references are starting points for review, not a legal opinion. Check current terms and applicable law at the time of each release.
