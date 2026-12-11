# Hegren Pilates — Product Configurator Distributions

Reader-friendly landing for the per-product **Hegren Pilates configurator** packages.

## What lives here

Release **ZIP packages only** — built binaries, checksums, and docs for each product's configurator.
There is **no source code** in this repository; the builds are governed and produced by Hegren's own pipeline.

## Download

Every product ships one version-less asset name, so the latest build is always at:

    https://github.com/u4451314216-prog/hegren-pilates-configurator-distributions/releases/latest/download/<product-package>.zip

A given release `vX.Y.Z` is also under `/releases/download/vX.Y.Z/…` from its release page.
Each release carries `SHA256SUMS.txt` for verification.

## Verify a download

1. `sha256sum -c SHA256SUMS.txt` (or the Windows PowerShell equivalent) against the zip you downloaded.
2. Unzip — the package root opens as a self-contained static site (`index.html` + `assets/`).

## Running it

The package serves from **any static host** (nginx config copy, S3 bucket, cPanel directory, …).
No backend, no database, no build tools required — unzip and point the hosting root.
Runtime options are URL parameters (`?lang=` for interface language, `?mode=standalone` is already baked into the distributor build).

## Freshness

Each package carries a `version.json` (served with `no-store`). The app checks it and shows a
non-blocking update banner when a newer release exists (the update recipe ships inside `UPDATE.md`).

## License

Each zip includes its `LICENSE.txt` (+ the per-client license URL insert for licensed deployments)
and `THIRD-PARTY-NOTICES.txt` for the bundled tooling.
