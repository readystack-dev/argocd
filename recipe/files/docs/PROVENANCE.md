# Provenance — Argo CD (`v3.6.3-CE-ubuntu24.04-r4`)

Every item below is copied from a record in this archive; the record is named in brackets.

## Source

- Upstream repository: https://github.com/argoproj/argo-cd.git
- Revision built: `v3.6.3` (commit `b4accc482028fd529b3e4508ef9f28977b552b50`)
- Source tree: `0f6ddf89c1c6d56da53ef1d9cd1a2c476647ec1cfc6fa939ab6b25329eb218b6` over 6120 files [`docs/provenance/SOURCE_TREE_HASH.json`]
- Community Edition only: enterprise code is removed or refused before the build (CE audit at acquire).

## Build

- Method: `source-rebuild-go`; base image `ubuntu:24.04@sha256:261d8cb462e9e7dba34577fd5e443220b1d9cc650157958bbab4523a5c5124e2`
- Compiled with `--network=none` from vendored source, dependencies and base images; BuildKit pinned to `moby/buildkit:v0.31.2` (shipped in `toolchain/`).
- SOURCE_DATE_EPOCH: `1796271756` [`SOURCE_DATE_EPOCH.txt`]
- Frozen inputs: [`docs/provenance/FREEZE_MANIFEST.json`], build recipe: [`docs/provenance/BUILD_RECIPE.json`].

## Output

- Published image: `readystack/argocd:v3.6.3-CE-ubuntu24.04-r4` — index digest `sha256:35bdbe12c7d12cf3f66c6edc4bc6a771f95d645b96221674eb95e9238c6c782d` [`docs/provenance/LOCKED_DIGEST.txt`]
- linux/amd64 image digest `sha256:e7644701d236ab9ffe303924cd1e134ccd226ae80072e09f11373a185993daef` — reproduced from this archive before publishing [`docs/provenance/REPRO_VERIFICATION.json`].

## Attestations and signature

- SBOM + SLSA provenance attached to the image: attached: an SPDX SBOM and SLSA v1 provenance [`docs/provenance/SCOUT_VERDICT.json`]
- cosign signature by the ReadyStack release key: verified before publishing. Check it: `cosign verify --key https://readystack.dev/keys/cosign.pub readystack/argocd:v3.6.3-CE-ubuntu24.04-r4`

## Pinned inputs, and why

- 60 pinned inputs, each with where it came from, why this one, how it was checked and when it was decided: `docs/PINS.md` [`docs/provenance/PINS.json`] (upstream source 2, base and build images 2, image digests 3, language runtimes and toolchains 1, dependency versions readystack sets 21, pins in the kit's dockerfiles 28, readystack's build engine 1, dependencies upstream chose 2).

## Build trail

- How this release passed through the ReadyStack harness, record by record (every chain, drive, stage, review round, defect and check, each naming the record it is copied from): `ReadyStack-argocd-v3.6.3-CE-ubuntu24.04-r4.trail.json`, published beside this archive and signed with the release key (`ReadyStack-argocd-v3.6.3-CE-ubuntu24.04-r4.trail.json.sigstore`), and readable at https://readystack.dev/products/argocd/trail/v3.6.3-CE-ubuntu24.04-r4.

