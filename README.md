1# Hermes Vendrith

Local-first asset-production workspace for Vendrith. Hermes Agent is the coordinator and uses four repository-local specialist skills.

## Specialists

- `pixel-artist` — pixel-art design and production.
- `programmer` — focused scripts and tooling.
- `asset-engineer` — asset organization, provenance, license records, checksums, and packaging.
- `qa-engineer` — independent technical and visual verification.

Coordinator routing and project boundaries are defined in [`AGENTS.md`](AGENTS.md). Specialist procedures are in [`.agents/skills/`](.agents/skills/).

## Terrain production workflows

- [V1 Base Terrain Production Workflow](docs/workflows/V1-BASE-TERRAIN-PRODUCTION-WORKFLOW.md)
- [V2 Terrain Enhancement Production Workflow](docs/workflows/V2-TERRAIN-ENHANCEMENT-WORKFLOW.md)

V1 and V2 have defined operational workflows. V3, V4, and V5 do not yet have approved production workflows; do not treat their directory scaffolding or research notes as authorization to produce assets.

## Mandatory asset evidence and licensing standard

Every new asset and materially revised asset must follow [VARES — Vendrith Asset Rights & Evidence Standard](docs/standards/VENDRITH_ASSET_RIGHTS_AND_EVIDENCE_STANDARD.md) and start from the [Asset Evidence Package Template](docs/standards/templates/asset-evidence-template/README.md). Copy the template into the corresponding asset package; production evidence must travel with the asset. CC BY 4.0 must not be applied until rights are reviewed and the owner explicitly authorizes the exact files/revision/hash scope.

## Current local runtime

- Hermes Agent: v1.0.8
- Model: `qwen3:4b-instruct` via local Ollama
- Endpoint: `http://127.0.0.1:11434/v1`
- Context: 65,536 tokens
- CPU-only inference; no paid API key is required.

The Hermes user config points `skills.external_dirs` to this repository's `.agents/skills` folder and trusts this workspace. Do not remove that entry: it is what makes the four project skills discoverable to Hermes.

## Asset tooling

A local Python environment is kept in `.venv/` and its direct dependencies are pinned in [`requirements-assets.txt`](requirements-assets.txt).

```bash
python3 -m venv .venv
.venv/bin/python -m pip install -r requirements-assets.txt
```

- Pillow and NumPy: pixel/image generation, inspection, palette and alpha checks, and previews.
- pytest: repeatable regression tests for asset validators and packaging scripts.
- jsonschema: validate structured asset/provenance/license metadata.
- REUSE: check SPDX license and copyright metadata consistency.

ZIP packaging and SHA-256 checksums use Python's standard library and `sha256sum`; no extra package is needed. REUSE checks metadata consistency only: it does not establish copyright ownership, permission, provenance, or legal clearance. Those still require evidence and explicit owner authorization. Artistic approval and a software license label alone are not sufficient.

## Start / verify

From this repository root:

```bash
export PATH="$HOME/.local/bin:$PATH"
hermes skills list --source local
hermes chat
```

Ollama must be running in the Codespace. If it is not running:

```bash
OLLAMA_CONTEXT_LENGTH=65536 \
OLLAMA_KEEP_ALIVE=30m \
OLLAMA_KV_CACHE_TYPE=q8_0 \
OLLAMA_FLASH_ATTENTION=1 \
OLLAMA_NUM_PARALLEL=1 \
OLLAMA_MAX_LOADED_MODELS=1 \
OLLAMA_LOAD_TIMEOUT=15m \
ollama serve
```

To launch a focused specialist session with a smaller tool surface:

```bash
hermes chat --toolsets terminal --skills pixel-artist --reasoning minimal
hermes chat --toolsets terminal,file --skills programmer --reasoning none
hermes chat --toolsets terminal,file --skills asset-engineer --reasoning none
hermes chat --toolsets terminal,file,vision --skills qa-engineer --reasoning minimal
```

Hermes requires at least 64,000 context tokens; keep both configured context values at 65,536. A 32K context is rejected by the agent. Run one specialist at a time and keep Ollama warm (`OLLAMA_KEEP_ALIVE=30m`) so repeated work can reuse its prompt cache. Use the smallest toolset needed; add `file` to Pixel Artist only when it must inspect existing files. Use `--reasoning none` for deterministic execution and `minimal` for design or evaluative work.

## Project boundaries

- Work in this repository unless the owner explicitly authorizes another location.
- No Map Editor runtime, renderer, MapCanvas, or Supabase integration at this stage.
- Do not modify terrain master assets or prior QA history unless explicitly requested.
- Keep artistic approval, license clearance, and runtime integration as separate states.
- Do not commit or push unless explicitly requested.
