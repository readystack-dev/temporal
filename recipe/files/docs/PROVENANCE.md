# Provenance — Temporal (`v1.33.0-CE-ubuntu24.04-r1`)

Every item below is copied from a record in this archive; the record is named in brackets.

## Source

- Upstream repository: https://github.com/temporalio/temporal
- Revision built: `v1.33.0` (commit `27a8c6b8ba594e23f2664f08d59dc4c5255c8c5b`)
- Source tree: `854a2f8758edba6cb3e3d79c0cd015a1cc35cc49567dce4bc3fa1d7873c70a57` over 4204 files [`docs/provenance/SOURCE_TREE_HASH.json`]
- Community Edition only: enterprise code is removed or refused before the build (CE audit at acquire).

## Build

- Method: `source-rebuild-go`; base image `scratch + a chiselled Ubuntu 24.04 runtime (vendored/chisel/slices.txt, packages.tsv)`
- Compiled with `--network=none` from vendored source, dependencies and base images; BuildKit pinned to `moby/buildkit:v0.31.2` (shipped in `toolchain/`).
- SOURCE_DATE_EPOCH: `1798253551` [`SOURCE_DATE_EPOCH.txt`]
- Frozen inputs: [`docs/provenance/FREEZE_MANIFEST.json`], build recipe: [`docs/provenance/BUILD_RECIPE.json`].

## Output

- Published image: `readystack/temporal:v1.33.0-CE-ubuntu24.04-r1` — index digest `sha256:65bf31f980f57d0e0e6a87c4f715d0957213b72cd9ef2252bf3b5006261a4df0` [`docs/provenance/LOCKED_DIGEST.txt`]
- linux/amd64 image digest `sha256:2bd1f08cba4a9b21973631af036167c3648b383aad4c07aed9ef270bc40a96c8` — reproduced from this archive before publishing [`docs/provenance/REPRO_VERIFICATION.json`].

## Attestations and signature

- SBOM + SLSA provenance attached to the image: attached: an SPDX SBOM and SLSA v1 provenance [`docs/provenance/SCOUT_VERDICT.json`]
- cosign signature by the ReadyStack release key: verified before publishing. Check it: `cosign verify --key https://readystack.dev/keys/cosign.pub readystack/temporal:v1.33.0-CE-ubuntu24.04-r1`

## Pinned inputs, and why

- 32 pinned inputs, each with where it came from, why this one, how it was checked and when it was decided: `docs/PINS.md` [`docs/provenance/PINS.json`] (upstream source 2, base and build images 3, image digests 2, dependency versions readystack sets 7, pins in the kit's dockerfiles 11, readystack's build engine 5, dependencies upstream chose 2).

## Build trail

- How this release passed through the ReadyStack harness, record by record (every chain, drive, stage, review round, defect and check, each naming the record it is copied from): `ReadyStack-temporal-v1.33.0-CE-ubuntu24.04-r1.trail.json`, published beside this archive and signed with the release key (`ReadyStack-temporal-v1.33.0-CE-ubuntu24.04-r1.trail.json.sigstore`), and readable at https://readystack.dev/products/temporal/trail/v1.33.0-CE-ubuntu24.04-r1.

