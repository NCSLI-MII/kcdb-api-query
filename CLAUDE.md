# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.
Cross-repo decisions, the dependency map and status live in the prismet-meta hub (`../docs/`); its CLAUDE.md also loads when Claude starts here from the hub checkout.

## What this is

Extraction of BIPM KCDB data (reference data and CMCs) through the public KCDB API
(`https://www.bipm.org/api/kcdb`, Swagger at `/api/kcdb/swagger-ui/index.html`). Today the repo is a single 2022
script; issue #3 turns it into a versioned **dataset source** like the sister repo `m-layer` (`../m-layer`):
reproducible CLI, tagged releases with a `manifest.json` and sha256 per file, and a SIM-only extraction (all physics
areas to start) for NCSLI/SIM WG14. Consumer: measurand-flask-app, which still commits `resources/kcdb/*.json`
and will pin a dataset tag in `resources.lock.json` instead (flask-app #183, roadmap U1 → A1). The repo may be
spun off under a more fitting name; record that in the hub (`docs/status.md`, `docs/dependency-map.md`).

## Commands (current state)

No `pyproject.toml`, lock, tests or CI yet. Runtime dependencies: `requests`, `xmltodict` (only used by the
example function).

```bash
python kcdbquery.py --refonly 1                         # reference data only
python kcdbquery.py --physics 1 -a EM T --country CA    # physics CMCs for some areas, one country
python kcdbquery.py --ir 1 --path out/                  # ionizing radiation CMCs
sh combine.sh                                           # concat kcdb_cmc_*.csv (expects kcdb_cmc_AUV.csv)
```

Caveats: the boolean flags use `type=bool`, so any non-empty value (even `False`) enables them; the reference
outputs (`kcdb_reference_data.json`, `kcdb_service_classifications.csv`, `kcdb_quantities.csv`) are written to the
current directory, not `--path`; only the summary and CMC CSVs honour `--path`.

## Architecture (current state)

`kcdbquery.py`: module-level URL constants and plain functions, no session/retry.
- `getReferenceData()` walks `referenceData/metrologyArea?domainCode=PHYSICS` → `branch?areaId` → `service?branchId`
  → `subService?serviceId` → `individualService?subServiceId` to build service classifications
  (id `area.branch.service.subservice.individual`), then `quantity` and `nuclide`.
- `getPhysicsCMCData()` / `getIonizingRadiationCMCData()` POST JSON to `cmc/searchData/physics|radiation` with
  `pageSize` 20, paging until an empty `data` page; one CSV per area and country.
- `getRequestExamples()` is scratch code (XML and JSON search examples), not used by the CLI.
- Chemistry and biology (`cmc/searchData/chemistryAndBiology`, area QM) is not extracted.

## Direction (issue #3)

Align with `m-layer` so help, structure and functions are reusable across the NCSLI-MII dataset repos:
uv-managed `pyproject.toml` (Python 3.12+, `package = false`), thin root CLIs over classes in `tools/`
(config dataclass → API client with a retrying `requests` session → diff-stable writer: sorted rows, deterministic
JSON, sha256 per file, unchanged files not rewritten), `source/json/` plus `manifest.json` recording endpoint,
parameters, row count, sha256 and `changed` per collection, pytest including manifest consistency tests, ruff
error-only lint, and GitHub Actions `ci.yml` and `release.yml` (reproducible tarball, `gh release create`) on
`vMAJOR.MINOR.PATCH` tags. Read `../m-layer/CLAUDE.md` and its `tools/` before adding a tool; reuse its shapes
rather than inventing new ones.

The dataset must carry what flask-app's `KcdbMapper` (`miiflask/mappers/`) and `dbinit.py --kcdb` load: areas,
branches, services, subservices, individual services, instruments and instrument methods, quantities, service
classifications and CMCs. Open question (decide before flask-app A1): where CMC → taxon links live (dataset repo,
measurand-taxonomy, or the app); today the workshop demo file carries taxon names inside CMC records.

## Workflow

Issue → branch → PR → merge on GitHub (`NCSLI-MII/kcdb-api-query`, default branch `main`). Once releases exist:
semver tags, MAJOR when a collection or file is removed or reshaped. New Python files carry the header used in
`../m-layer` (copyright line plus the NRC AI Zone assistance disclosure).
