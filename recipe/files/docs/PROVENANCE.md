# Provenance — Argo CD (`v3.6.3-CE-ubuntu24.04-r5`)

Every item below is copied from a record in this archive; the record is named in brackets.

## Source

- Upstream repository: https://github.com/argoproj/argo-cd.git
- Revision built: `v3.6.3` (commit `b4accc482028fd529b3e4508ef9f28977b552b50`)
- Source tree: `0f6ddf89c1c6d56da53ef1d9cd1a2c476647ec1cfc6fa939ab6b25329eb218b6` over 6120 files [`docs/provenance/SOURCE_TREE_HASH.json`]
- Community Edition only: enterprise code is removed or refused before the build (CE audit at acquire).

## Build

- Method: `source-rebuild-go`; base image `ubuntu:24.04@sha256:261d8cb462e9e7dba34577fd5e443220b1d9cc650157958bbab4523a5c5124e2`
- Compiled with `--network=none` from vendored source, dependencies and base images; BuildKit pinned to `moby/buildkit:v0.31.2` (shipped in `toolchain/`).
- SOURCE_DATE_EPOCH: `1796702700` [`SOURCE_DATE_EPOCH.txt`]
- Frozen inputs: [`docs/provenance/FREEZE_MANIFEST.json`], build recipe: [`docs/provenance/BUILD_RECIPE.json`].

## Output

- Published image: `readystack/argocd:v3.6.3-CE-ubuntu24.04-r5` — index digest `sha256:14a013e0b0ebc9515d6d641a4309a15c679458ee943b5459c75b9567eef01058` [`docs/provenance/LOCKED_DIGEST.txt`]
- linux/amd64 image digest `sha256:d583a101fde7eec1961558babfc9a58b5bc3aee20fec9e8bb8b8ea0a3347d402` — reproduced from this archive before publishing [`docs/provenance/REPRO_VERIFICATION.json`].

## Attestations and signature

- SBOM + SLSA provenance attached to the image: attached: an SPDX SBOM and SLSA v1 provenance [`docs/provenance/SCOUT_VERDICT.json`]
- cosign signature by the ReadyStack release key: verified before publishing. Check it: `cosign verify --key https://readystack.dev/keys/cosign.pub readystack/argocd:v3.6.3-CE-ubuntu24.04-r5`

## Pinned inputs, and why

- 60 pinned inputs, each with where it came from, why this one, how it was checked and when it was decided: `docs/PINS.md` [`docs/provenance/PINS.json`] (upstream source 2, base and build images 2, image digests 3, language runtimes and toolchains 1, dependency versions readystack sets 21, pins in the kit's dockerfiles 28, readystack's build engine 1, dependencies upstream chose 2).

## Build trail

- How this release passed through the ReadyStack harness, record by record (every chain, drive, stage, review round, defect and check, each naming the record it is copied from): `ReadyStack-argocd-v3.6.3-CE-ubuntu24.04-r5.trail.json`, published beside this archive and signed with the release key (`ReadyStack-argocd-v3.6.3-CE-ubuntu24.04-r5.trail.json.sigstore`), and readable at https://readystack.dev/products/argocd/trail/v3.6.3-CE-ubuntu24.04-r5.

