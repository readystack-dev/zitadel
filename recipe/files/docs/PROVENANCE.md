# Provenance — ZITADEL (`v4.23.2-CE-ubuntu24.04-r1`)

Every item below is copied from a record in this archive; the record is named in brackets.

## Source

- Upstream repository: https://github.com/zitadel/zitadel
- Revision built: `v4.23.2` (commit `b1aad4be89f27701400946460578f998db486d6e`)
- Source tree: `820c850a9a854a3893f5e566f16ee0b8c55c458bb289b6e10c99bf53c5228d00` over 9712 files [`docs/provenance/SOURCE_TREE_HASH.json`]
- Community Edition only: enterprise code is removed or refused before the build (CE audit at acquire).

## Build

- Method: `source-rebuild-go`; base image `scratch + a chiselled Ubuntu 24.04 runtime (vendored/chisel/slices.txt, packages.tsv)`
- Compiled with `--network=none` from vendored source, dependencies and base images; BuildKit pinned to `moby/buildkit:v0.31.2` (shipped in `toolchain/`).
- SOURCE_DATE_EPOCH: `1798253579` [`SOURCE_DATE_EPOCH.txt`]
- Frozen inputs: [`docs/provenance/FREEZE_MANIFEST.json`], build recipe: [`docs/provenance/BUILD_RECIPE.json`].

## Output

- Published image: `readystack/zitadel:v4.23.2-CE-ubuntu24.04-r1` — index digest `sha256:875678a3440879e9360ca46d1522ec3380db832352c165d6ca923b9f22a78e3a` [`docs/provenance/LOCKED_DIGEST.txt`]
- linux/amd64 image digest `sha256:35e5ed5d96e338c80fc36638e8c52603de95c9a0b39d5dd0944a6bd11ff2a42f` — reproduced from this archive before publishing [`docs/provenance/REPRO_VERIFICATION.json`].

## Attestations and signature

- SBOM + SLSA provenance attached to the image: attached: an SPDX SBOM and SLSA v1 provenance [`docs/provenance/SCOUT_VERDICT.json`]
- cosign signature by the ReadyStack release key: verified before publishing. Check it: `cosign verify --key https://readystack.dev/keys/cosign.pub readystack/zitadel:v4.23.2-CE-ubuntu24.04-r1`

## Pinned inputs, and why

- 45 pinned inputs, each with where it came from, why this one, how it was checked and when it was decided: `docs/PINS.md` [`docs/provenance/PINS.json`] (upstream source 2, base and build images 3, image digests 3, language runtimes and toolchains 1, dependency versions readystack sets 12, pins in the kit's dockerfiles 14, readystack's build engine 5, dependencies upstream chose 2, services the release checks run beside 3).

## Build trail

- How this release passed through the ReadyStack harness, record by record (every chain, drive, stage, review round, defect and check, each naming the record it is copied from): `ReadyStack-zitadel-v4.23.2-CE-ubuntu24.04-r1.trail.json`, published beside this archive and signed with the release key (`ReadyStack-zitadel-v4.23.2-CE-ubuntu24.04-r1.trail.json.sigstore`), and readable at https://readystack.dev/products/zitadel/trail/v4.23.2-CE-ubuntu24.04-r1.

