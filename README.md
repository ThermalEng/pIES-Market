# pIES Market (`ThermalEng/pIES-Market`)

Standalone static public market for pIES device models (`ies.device-model@1.0.0`) and algorithm plugins (`ies.algorithm-plugin@1.0.0`).

- **Zero backend / database dependency**: uses only `pies-sdk` and `PyYAML`.
- **Publisher registry (`publishers.yaml`)**: binds community/vendor prefixes to HMAC-SHA256 email digests (zero plaintext emails); official `ies.*` artifacts live under `artifacts/ies/...` without registering `ies`.
- **Read-only PR validation (`pies_market.check_pr`)**: validates `publishers.yaml`, artifact ownership, device YAML schemas, plugin packages (`require_market_fields=True`), and optional `--network=none --read-only` Docker container self-tests against `pies-plugin-base:latest`.
- **Deterministic static release (`pies_market.build_index`)**: builds `dist/index.json` (`ies.market-index@1.0.0`), deterministic packages under `dist/artifacts/`, and copies the zero-build static browse/download portal `site/` into `dist/`.

## Deployment

The initial source is exported from [pIES PR #89](https://github.com/ThermalEng/pIES/pull/89), reviewed through commit `aa991651e2597c7ed33069a7bf2d57d147f95d94` and merged as `7cf703b7d40210b0ef72afe493724f98d9d43854`.

The workflows check out only the standalone `sdk/` source from that fixed public pIES commit. They install it in Docker before installing this package, and PR validation builds the SDK's plugin base image locally on the runner. No pre-published PyPI SDK or GHCR runtime image is required.

A push to `main` builds the static distribution, checks the real output in Chromium, and deploys it to [GitHub Pages](https://thermaleng.github.io/pIES-Market/). The public catalog is [index.json](https://thermaleng.github.io/pIES-Market/index.json).
