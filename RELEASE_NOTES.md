# ZITADEL v4.21.0 — ReadyStack release `v4.21.0-CE-ubuntu24.04-r3`

Generated 2026-12-16 from this release's build records and strategy. Statements that come from a single record name it in brackets; the others come from this release's strategy and build log.

## Release

- **Image:** `readystack/zitadel:v4.21.0-CE-ubuntu24.04-r3` (linux/amd64). Index digest `sha256:fdbeffcad170ecd1e1aa6a383ac9e5f65df285386866cf8dd7706662e35803e5` [`docs/provenance/LOCKED_DIGEST.txt`].
- **Image manifest digest:** `sha256:aafc1b1db436a4a35f9c1ce90072dfd606b094896ee55e22099252748122bb94` [`TARGET_DIGEST.txt`].
- **Upstream:** ZITADEL v4.21.0 built from source at `v4.21.0` of https://github.com/zitadel/zitadel — upstream notes: https://github.com/zitadel/zitadel/releases/tag/v4.21.0 [`docs/provenance/BUILD_RECIPE.json`].
- **Base image:** none (`FROM scratch`): a chiselled Ubuntu 24.04 runtime, the files Canonical's chisel cut from Ubuntu's own packages (`vendored/chisel/slices.txt`, `vendored/chisel/packages.tsv`); runtime user `zitadel`.
- **Build:** `source-rebuild-go`, compiled offline with `--network=none`.
- **Supersedes:** ReadyStack release `v4.21.0-CE-ubuntu24.04-r2`.

## What changed in this release

- Upstream version unchanged (v4.21.0); ReadyStack rebuild.
- Minimum dependency versions ReadyStack enforces on top of upstream (raised only where upstream's own version was lower); shipped versions from the SBOM [`docs/sbom/SBOM.json`]:
  - `golang.org/x/crypto` at least `v0.56.0`: not raised, upstream already pins `v0.58.0` (shipped: `v0.60.0`)
  - `golang.org/x/net` raised from upstream's `v0.61.0` to at least `v0.64.0` (shipped: `v0.64.0`)
  - `golang.org/x/text` at least `v0.38.0`: not raised, upstream already pins `v0.43.0` (shipped: `v0.44.0`)
  - `golang.org/x/sys` at least `v0.46.0`: not raised, upstream already pins `v0.49.0` (shipped: `v0.50.0`)
  - `google.golang.org/grpc` at least `v1.83.2`: not raised, upstream already pins `v1.84.0` (shipped: `v1.84.0`)
  - `github.com/go-chi/chi/v5` at least `v5.3.2`: not raised, upstream already pins `v5.5.0` (shipped: `v5.5.0`)
  - `github.com/klauspost/compress` raised from upstream's `v1.19.1` to at least `v1.20.2` (shipped: `v1.20.2`)
  - `github.com/go-jose/go-jose/v4` at least `v4.1.6`: not raised, upstream already pins `v4.1.7` (shipped: `v4.1.7`)
- ZITADEL v4.21.0 is unchanged from the release this supersedes (v4.21.0-CE-ubuntu24.04-r2); this release rebuilds it. Changes: golang.org/x/net moves from v0.62.0 to 0.64.0 (GO-2026-7051, GO-2026-7052); stdlib moves from 1.26.12 to 1.27.5 (CVE-2026-97050). Settings, ports and data volumes are those of v4.21.0-CE-ubuntu24.04-r2: replace the container with this image on the same volumes.

## Security status at release (measured 2026-12-16)

- **Docker Scout:** 0 fixable critical/high vulnerabilities; runs as `zitadel` (non-root); SBOM + provenance attestations present (SPDX SBOM + SLSA v1) [`docs/provenance/SCOUT_VERDICT.json`].
- **OSV cross-check:** no fixable critical/high vulnerability beyond Docker Scout's findings.
- **Signature:** cosign signature verified by ReadyStack's release gate before publishing; check it yourself with `cosign verify --key https://readystack.dev/keys/cosign.pub readystack/zitadel:v4.21.0-CE-ubuntu24.04-r3` (signatures are recorded in the public Sigstore transparency log).
- **ReadyStack release check at release:** passed (ReadyStack's own test, not a Docker Scout grade). Vulnerabilities are disclosed every day and the image never changes, so it is re-checked daily, beside Docker Scout's own dated grade, at https://readystack.dev/queue.
- **Before exposing this service:** The first administrator's password is yours to choose (ZITADEL_FIRSTINSTANCE_ORG_HUMAN_PASSWORD); the image refuses to create an instance without it.
- **Before exposing this service:** The masterkey encrypts secrets in the database: store it outside the container (--masterkeyFile) and never commit it.
- **Before exposing this service:** With --tlsMode disabled the container serves plain HTTP; in production terminate TLS in front of it (--tlsMode external) or give it certificates (--tlsMode enabled).
- **Before exposing this service:** ZITADEL writes a warning to its log for every notification it renders. Upstream includes the one-time code (password reset, email verification, initial password) in that warning; this image removes the code from the message, so reset codes are not written to the container log.

## Reproducibility

Rebuilds offline from this archive to the identical image digest `sha256:aafc1b1db436a4a35f9c1ce90072dfd606b094896ee55e22099252748122bb94`: run `./BUILD_OFFLINE.sh`, then `./VERIFY_OFFLINE.sh` (add `--online` to confirm the Docker Hub tag holds the same digest). Before publishing, ReadyStack rebuilt the kit with `./BUILD_OFFLINE.sh` and compared the result with the published digest [`docs/provenance/REPRO_VERIFICATION.json`], then ran `./BUILD_OFFLINE.sh` and `./VERIFY_OFFLINE.sh` from this archive (without `--online`).

## Validation

- 3 of 3 use cases passed (4 authored, 3 kept in the suite; 1 not exercised, see below) against a container of this image started with `start-from-init --masterkey MasterkeyNeedsToHave32Characters --tlsMode disabled --externalDomain localhost --externalPort 8080` after the image name (the image has no default command) [`docs/validation/test-results.json`]. A container started the default way can answer differently.
- The cases are `GET /debug/ready` (200), `GET /debug/healthz` (200), `GET /debug/validate` (200); the suite checks nothing else.
- 1 further authored check was not exercised and is not counted above: it named a path that is not part of this product's API (listed under Not exercised in `docs/validation/FAILED_TESTS.md`).

## Known issues

- **low** (ReadyStack package): The image refuses to start without ZITADEL_FIRSTINSTANCE_ORG_HUMAN_PASSWORD, although ZITADEL uses it only to create the first instance [`RSD-zitadel-c62e941bd5`] (carried from `v4.19.5-CE-ubuntu24.04-r1`, recorded there as `RSD-zitadel-5f600f13d4`)

## Defects fixed

- 9 problems found before release and fixed before it shipped (9 by review); each is listed in `docs/defects/defects.json`.

## Verify this archive

```
sha256sum -c CHECKSUMS.sha256
./BUILD_OFFLINE.sh && ./VERIFY_OFFLINE.sh --online
cosign verify --key https://readystack.dev/keys/cosign.pub readystack/zitadel:v4.21.0-CE-ubuntu24.04-r3
```

ReadyStack records every signature in the public Sigstore transparency log (Rekor), so the command needs no extra flags.

