# Provenance — ZITADEL (`v4.21.0-CE-ubuntu24.04-r2`)

Every item below is copied from a record in this archive; the record is named in brackets.

## Source

- Upstream repository: https://github.com/zitadel/zitadel
- Revision built: `v4.21.0` (commit `09bc53d6b7ff8008fa412aa785abde111fe775dd`)
- Source tree: `82772880ab3251c92b3b8b54fbc46080c2b630a7b9e1fd1951bfa08cea962fbd` over 9714 files [`docs/provenance/SOURCE_TREE_HASH.json`]
- Community Edition only: enterprise code is removed or refused before the build (CE audit at acquire).

## Build

- Method: `source-rebuild-go`; base image `scratch + a chiselled Ubuntu 24.04 runtime (vendored/chisel/slices.txt, packages.tsv)`
- Compiled with `--network=none` from vendored source, dependencies and base images; BuildKit pinned to `moby/buildkit:v0.31.2` (shipped in `toolchain/`).
- SOURCE_DATE_EPOCH: `1796790070` [`SOURCE_DATE_EPOCH.txt`]
- Frozen inputs: [`docs/provenance/FREEZE_MANIFEST.json`], build recipe: [`docs/provenance/BUILD_RECIPE.json`].

## Output

- Published image: `readystack/zitadel:v4.21.0-CE-ubuntu24.04-r2` — index digest `sha256:4144a6145a0e61099f30f8772bacb50c2416194e7b504bcdaf1090de3fb74c70` [`docs/provenance/LOCKED_DIGEST.txt`]
- linux/amd64 image digest `sha256:c52a9fb3d57c7c7fa3ae613854034e6db8dde20ce69b09b06fc672000b12beef` — reproduced from this archive before publishing [`docs/provenance/REPRO_VERIFICATION.json`].

## Attestations and signature

- SBOM + SLSA provenance attached to the image: attached: an SPDX SBOM and SLSA v1 provenance [`docs/provenance/SCOUT_VERDICT.json`]
- cosign signature by the ReadyStack release key: verified before publishing. Check it: `cosign verify --key https://readystack.dev/keys/cosign.pub readystack/zitadel:v4.21.0-CE-ubuntu24.04-r2`

## Pinned inputs, and why

- 44 pinned inputs, each with where it came from, why this one, how it was checked and when it was decided: `docs/PINS.md` [`docs/provenance/PINS.json`] (upstream source 2, base and build images 3, image digests 2, language runtimes and toolchains 1, dependency versions readystack sets 12, pins in the kit's dockerfiles 14, readystack's build engine 5, dependencies upstream chose 2, services the release checks run beside 3).

## Build trail

- How this release passed through the ReadyStack harness, record by record (every chain, drive, stage, review round, defect and check, each naming the record it is copied from): `ReadyStack-zitadel-v4.21.0-CE-ubuntu24.04-r2.trail.json`, published beside this archive and signed with the release key (`ReadyStack-zitadel-v4.21.0-CE-ubuntu24.04-r2.trail.json.sigstore`), and readable at https://readystack.dev/products/zitadel/trail/v4.21.0-CE-ubuntu24.04-r2.

