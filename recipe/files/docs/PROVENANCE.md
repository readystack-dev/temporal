# Provenance — Temporal (`v1.33.0-CE-ubuntu24.04-r2`)

Every item below is copied from a record in this archive; the record is named in brackets.

## Source

- Upstream repository: https://github.com/temporalio/temporal
- Revision built: `v1.33.0` (commit `27a8c6b8ba594e23f2664f08d59dc4c5255c8c5b`)
- Source tree: `854a2f8758edba6cb3e3d79c0cd015a1cc35cc49567dce4bc3fa1d7873c70a57` over 4204 files [`docs/provenance/SOURCE_TREE_HASH.json`]
- Community Edition only: enterprise code is removed or refused before the build (CE audit at acquire).

## Build

- Method: `source-rebuild-go`; base image `scratch + a chiselled Ubuntu 24.04 runtime (vendored/chisel/slices.txt, packages.tsv)`
- Compiled with `--network=none` from vendored source, dependencies and base images; BuildKit pinned to `moby/buildkit:v0.31.2` (shipped in `toolchain/`).
- SOURCE_DATE_EPOCH: `1798596575` [`SOURCE_DATE_EPOCH.txt`]
- Frozen inputs: [`docs/provenance/FREEZE_MANIFEST.json`], build recipe: [`docs/provenance/BUILD_RECIPE.json`].

## Output

- Published image: `readystack/temporal:v1.33.0-CE-ubuntu24.04-r2` — index digest `sha256:6350e8ff10338b11e86ba25e86dc537a81a21f5ee838dfef00bebfe1edfa58d6` [`docs/provenance/LOCKED_DIGEST.txt`]
- linux/amd64 image digest `sha256:add022251ffae3865f083ee44faeb1befc3a9c84334194b750fb20f74a6eab78` — reproduced from this archive before publishing [`docs/provenance/REPRO_VERIFICATION.json`].

## Attestations and signature

- SBOM + SLSA provenance attached to the image: attached: an SPDX SBOM and SLSA v1 provenance [`docs/provenance/SCOUT_VERDICT.json`]
- cosign signature by the ReadyStack release key: verified before publishing. Check it: `cosign verify --key https://readystack.dev/keys/cosign.pub readystack/temporal:v1.33.0-CE-ubuntu24.04-r2`

## Pinned inputs, and why

- 34 pinned inputs, each with where it came from, why this one, how it was checked and when it was decided: `docs/PINS.md` [`docs/provenance/PINS.json`] (upstream source 2, base and build images 3, image digests 2, dependency versions readystack sets 9, pins in the kit's dockerfiles 11, readystack's build engine 5, dependencies upstream chose 2).

## Build trail

- How this release passed through the ReadyStack harness, record by record (every chain, drive, stage, review round, defect and check, each naming the record it is copied from): `ReadyStack-temporal-v1.33.0-CE-ubuntu24.04-r2.trail.json`, published beside this archive and signed with the release key (`ReadyStack-temporal-v1.33.0-CE-ubuntu24.04-r2.trail.json.sigstore`), and readable at https://readystack.dev/products/temporal/trail/v1.33.0-CE-ubuntu24.04-r2.

