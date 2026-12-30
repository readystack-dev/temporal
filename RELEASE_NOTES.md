# Temporal v1.33.0 — ReadyStack release `v1.33.0-CE-ubuntu24.04-r2`

Generated 2026-12-30 from this release's build records and strategy. Statements that come from a single record name it in brackets; the others come from this release's strategy and build log.

## Release

- **Image:** `readystack/temporal:v1.33.0-CE-ubuntu24.04-r2` (linux/amd64). Index digest `sha256:6350e8ff10338b11e86ba25e86dc537a81a21f5ee838dfef00bebfe1edfa58d6` [`docs/provenance/LOCKED_DIGEST.txt`].
- **Image manifest digest:** `sha256:add022251ffae3865f083ee44faeb1befc3a9c84334194b750fb20f74a6eab78` [`TARGET_DIGEST.txt`].
- **Upstream:** Temporal v1.33.0 built from source at `v1.33.0` of https://github.com/temporalio/temporal — upstream notes: https://github.com/temporalio/temporal/releases/tag/v1.33.0 [`docs/provenance/BUILD_RECIPE.json`].
- **Base image:** none (`FROM scratch`): a chiselled Ubuntu 24.04 runtime, the files Canonical's chisel cut from Ubuntu's own packages (`vendored/chisel/slices.txt`, `vendored/chisel/packages.tsv`); runtime user `temporal`.
- **Build:** `source-rebuild-go`, compiled offline with `--network=none`.
- **Supersedes:** ReadyStack release `v1.33.0-CE-ubuntu24.04-r1`.

## What changed in this release

- Upstream version unchanged (v1.33.0); ReadyStack rebuild.
- Minimum dependency versions ReadyStack enforces on top of upstream (raised only where upstream's own version was lower); shipped versions from the SBOM [`docs/sbom/SBOM.json`]:
  - `golang.org/x/crypto` at least `v0.58.0`: not raised, upstream already pins `v0.60.0` (shipped: `v0.60.0`)
  - `google.golang.org/grpc` at least `v1.83.2`: not raised, upstream already pins `v1.83.2` (shipped: `v1.83.2`)
  - `golang.org/x/net` at least `v0.64.0`: not raised, upstream already pins `v0.64.0` (shipped: `v0.64.0`)
  - `github.com/klauspost/compress` at least `v1.20.2`: not raised, upstream already pins `v1.20.2` (shipped: `v1.20.2`)
  - `github.com/go-jose/go-jose/v4` at least `v4.1.6`: not raised, upstream already pins `v4.1.6` (shipped: `v4.1.6`)
  - `github.com/apache/thrift` at least `v0.25.0`: not raised, upstream already pins `v0.25.0` (shipped: `v0.25.0`)
- Temporal v1.33.0 is unchanged from the release this supersedes (v1.33.0-CE-ubuntu24.04-r1); this release rebuilds it. Changes: libsqlite3-0 moves from 3.45.1-1ubuntu2.12 to 3.45.1-1ubuntu2.15 (USN-9927-1); sqlite3 moves from 3.45.1-1ubuntu2.12 to 3.45.1-1ubuntu2.15 (USN-9927-1). Settings, ports and data volumes are those of v1.33.0-CE-ubuntu24.04-r1: replace the container with this image on the same volumes.

## Security status at release (measured 2026-12-30)

- **Docker Scout:** 0 fixable critical/high vulnerabilities; runs as `temporal` (non-root); SBOM + provenance attestations present (SPDX SBOM + SLSA v1) [`docs/provenance/SCOUT_VERDICT.json`].
- **OSV cross-check:** no fixable critical/high vulnerability beyond Docker Scout's findings.
- **Signature:** cosign signature verified by ReadyStack's release gate before publishing; check it yourself with `cosign verify --key https://readystack.dev/keys/cosign.pub readystack/temporal:v1.33.0-CE-ubuntu24.04-r2` (signatures are recorded in the public Sigstore transparency log).
- **ReadyStack release check at release:** passed (ReadyStack's own test, not a Docker Scout grade). Vulnerabilities are disclosed every day and the image never changes, so it is re-checked daily, beside Docker Scout's own dated grade, at https://readystack.dev/queue.
- **Before exposing this service:** Temporal's authorizer and claim mapper are off by default: any client that can reach the frontend ports (7233 gRPC, 7243 HTTP) has full control of every namespace and workflow. Keep the ports on a private network, or put mTLS or an authorizing proxy in front of them.
- **Before exposing this service:** With the JWT authorizer turned on, the internal service ports 7236 and 7246 still answer without a token to any container that can reach them (for example on the same Docker network); publish only the frontend ports and keep the container on a network with nothing you do not trust.

## Reproducibility

Rebuilds offline from this archive to the identical image digest `sha256:add022251ffae3865f083ee44faeb1befc3a9c84334194b750fb20f74a6eab78`: run `./BUILD_OFFLINE.sh`, then `./VERIFY_OFFLINE.sh` (add `--online` to confirm the Docker Hub tag holds the same digest). Before publishing, ReadyStack rebuilt the kit with `./BUILD_OFFLINE.sh` and compared the result with the published digest [`docs/provenance/REPRO_VERIFICATION.json`], then ran `./BUILD_OFFLINE.sh` and `./VERIFY_OFFLINE.sh` from this archive (without `--online`).

## Validation

- 5 of 5 use cases passed (5 authored) against the running image [`docs/validation/test-results.json`].

## Known issues

- **high** (upstream): With Temporal's JWT authorizer on, the internal service ports 7236/7246 still answer without a token (https://github.com/temporalio/temporal/pull/3706) [`RSD-temporal-25238baae7`] (carried from `v1.32.0-CE-ubuntu24.04-r1`, recorded there as `RSD-temporal-71f1c69845`)

## Defects fixed

- 12 problems found before release and fixed before it shipped (12 by review); each is listed in `docs/defects/defects.json`.

## Verify this archive

```
sha256sum -c CHECKSUMS.sha256
./BUILD_OFFLINE.sh && ./VERIFY_OFFLINE.sh --online
cosign verify --key https://readystack.dev/keys/cosign.pub readystack/temporal:v1.33.0-CE-ubuntu24.04-r2
```

ReadyStack records every signature in the public Sigstore transparency log (Rekor), so the command needs no extra flags.

