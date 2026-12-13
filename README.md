# pIES Market (`ThermalEng/pIES-Market`)

Standalone static public market for pIES device models (`ies.device-model@1.0.0`, `.device.zip` distribution) and algorithm plugins (`ies.algorithm-plugin@1.0.0`).

- **Zero backend / database dependency**: uses only `PyYAML` and `jsonschema` against single-source `contracts/schemas/`.
- **Publisher registry (`publishers.yaml`)**: binds community/vendor prefixes to verified public maintainer email addresses; official `ies.*` artifacts live under `artifacts/ies/...` and may optionally register a public `ies` contact entry in `publishers.yaml`.
- **Read-only PR validation (`pies_market.check_pr`)**: validates `publishers.yaml`, PR lane trust boundaries (`gateway_submission` vs `maintainer_direct`), artifact ownership, device YAML/package contracts (aligned with pIES backend), plugin packages (`require_market_fields=True`), and optional `--network=none --read-only` Docker container self-tests against `pies-plugin-base:latest`.
- **Deterministic static release (`pies_market.build_index`)**: builds `dist/index.json` (`ies.market-index@1.0.0` with `device_summary`), deterministic `.device.zip` / `.algorithm.zip` packages under `dist/artifacts/`, and copies the zero-build static browse/download portal `site/` into `dist/`.

## Official catalog for pIES 1.9.0

The [published index](https://thermaleng.github.io/pIES-Market/index.json) publishes the current 25 official releases for pIES 1.9.0 (16 `r3` device packages + 9 algorithm/stage plugins, including `ies.generator.highs_milp@1.3.0`, `ies.evaluator.finance@1.2.0`, `ies.algorithm.economic_dispatch@1.1.0`, `ies.solver.highs@1.16.1`, and `ies.solver.highspy_ref@1.1.0`). The catalog is exported one-way from the [pIES source repository](https://github.com/ThermalEng/pIES).

> Legacy 1.7.0 (`r2`) artifacts are preserved in Git history at commit `9ad26ed`.
