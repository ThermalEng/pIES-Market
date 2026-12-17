# pIES Market (`ThermalEng/pIES-Market`)

Standalone static public market for [pIES](https://pies.maopao.fun/) device models (`ies.device-model@1.0.0`, `.device.zip` distribution) and algorithm plugins (`ies.algorithm-plugin@1.0.0`).

- **Zero backend / database dependency**: uses only `PyYAML` and `jsonschema` against single-source `contracts/schemas/`.
- **Publisher registry (`publishers.yaml`)**: binds community/vendor prefixes to verified public maintainer email addresses; official `ies.*` artifacts live under `artifacts/ies/...` and may optionally register a public `ies` contact entry in `publishers.yaml`.
- **Read-only PR validation (`pies_market.check_pr`)**: validates `publishers.yaml`, PR lane trust boundaries (`gateway_submission` vs `maintainer_direct`), artifact ownership, device YAML/package contracts (aligned with pIES backend), plugin packages (`require_market_fields=True`), and optional `--network=none --read-only` Docker container self-tests against `pies-plugin-base:latest`.
- **Deterministic static release (`pies_market.build_index`)**: builds `dist/index.json` (`ies.market-index@1.0.0` with `device_summary`), deterministic `.device.zip` / `.algorithm.zip` packages under `dist/artifacts/`, and copies the zero-build static browse/download portal `site/` into `dist/`.

## Public contracts

[contracts.ref](contracts.ref) pins a full commit of [ThermalEng/pIES](https://github.com/ThermalEng/pIES).
PR validation and Pages builds check out only its `contracts/` package, which
contains the schemas and public format rules. To adopt a contract change, update
the pin to the reviewed pIES commit. The published site is self-contained.

To build locally, use a clean sibling pIES checkout at the pinned revision.
From the Market root, mount its contracts read-only just as CI does.

```sh
git -C ../pIES diff --quiet "$(cat contracts.ref)" -- contracts/ &&
docker run --rm \
  --mount "type=bind,src=$PWD/../pIES/contracts,dst=/opt/pies/contracts,readonly" \
  -e PYTHONPATH=/opt/pies \
  -v "$PWD:/src/market:ro" -v "$PWD/dist:/dist" python:3.12-slim \
  sh -ec 'cp -a /src/market /tmp/market && cd /tmp/market && pip install --no-cache-dir . && python -m pies_market.build_index --market-root . --out-dir /dist --json'
```

## Official catalog for pIES 1.9.0

This checkout includes 16 `r3` device packages and 10 plugin releases, including
both `ies.generator.highs_milp@1.3.0` and `1.3.1`. See the
[published index](https://market.pies.maopao.fun/index.json) (portal: [market.pies.maopao.fun](https://market.pies.maopao.fun/), fallback mirror: [GitHub Pages](https://thermaleng.github.io/pIES-Market/index.json)) for live
availability. The catalog is exported one-way from pIES.

> Legacy 1.7.0 (`r2`) artifacts are preserved in Git history at commit `9ad26ed`.
