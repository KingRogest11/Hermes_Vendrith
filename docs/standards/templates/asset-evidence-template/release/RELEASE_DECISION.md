# Release Decision

- Asset ID/revision: [ID / REVISION]
- Decision date: [DATE]
- Decision-maker: [OWNER]
- Release status: [NOT APPROVED / APPROVED FOR EXACT SCOPE]
- Scope (files and hashes): [LIST]

## Gate matrix

| Gate | Status | Evidence/reference | Decision authority |
|---|---|---|---|
| Provenance complete or gaps explicitly accepted | [PENDING/PASS/BLOCKED] | [PATH] | [REVIEWER] |
| Technical QA | [PENDING/PASS/FAIL] | [PATH] | [QA] |
| Artistic approval for exact revision/hash | [PENDING/APPROVED/REJECTED] | [PATH] | [OWNER] |
| Rights review | [OPEN/CLEARED/NOT CLEARED] | [PATH] | [REVIEWER] |
| Owner license authorization for exact scope | [PENDING/AUTHORIZED/NOT AUTHORIZED] | [PATH] | [OWNER] |
| Attribution and notices prepared | [PENDING/COMPLETE] | [PATH] | [REVIEWER] |
| Final package/hash verification | [PENDING/PASS/FAIL] | [PATH] | [ASSET ENGINEER] |

## Final decision
[EXPLICIT DECISION, EXACT RELEASE SCOPE, EXCLUSIONS, AND REASONS.]

Do not treat runtime integration as implied by release approval. Do not release while required gates are open or blocked.
