[![ReadyStack](https://readystack.dev/logo.svg)](https://readystack.dev)

**Stable, Open-source Releases, Automated** · [readystack.dev](https://readystack.dev)

[![Docker Hub](https://img.shields.io/badge/Docker%20Hub-readystack%2Fzitadel-2496ED?logo=docker&logoColor=white)](https://hub.docker.com/r/readystack/zitadel) [![Docker pulls](https://img.shields.io/docker/pulls/readystack/zitadel)](https://hub.docker.com/r/readystack/zitadel)

# ZITADEL: ReadyStack build kit

The offline build kit for the Docker image `readystack/zitadel:v4.21.0-CE-ubuntu24.04-r2`. It holds what the image is built from (upstream source, base images, toolchain, pinned dependencies) and the documents, so the image can be rebuilt with no network access (`docker build --network=none`).

- Release: [v4.21.0-CE-ubuntu24.04-r2](https://github.com/readystack-dev/zitadel/releases/tag/v4.21.0-CE-ubuntu24.04-r2)
- Image: [`docker.io/readystack/zitadel:v4.21.0-CE-ubuntu24.04-r2`](https://hub.docker.com/r/readystack/zitadel/tags), manifest digest `sha256:4144a6145a0e61099f30f8772bacb50c2416194e7b504bcdaf1090de3fb74c70`
- Product page: https://readystack.dev/products/zitadel
- Defects: this repository's Issues (defects recorded from 25 November 2026 on) and https://readystack.dev/defects.html?product=zitadel

## The image

Single container, single static Go binary (CGO-free), foreground process — a cloud-native Identity & Access Management (IAM) / OIDC + OAuth2 + SAML + OpenID provider. REQUIRES an EXTERNAL PostgreSQL database the customer provisions and points the container at via ZITADEL_DATABASE_POSTGRES_* env vars — there is NO embedded/SQLite database. zitadel creates and migrates its own schema (event-sourced) in that postgres on first start. NOT a docker-compose-only or Kubernetes-only product, but it is NOT self-contained: postgres is a hard external dependency.

## Who uses ZITADEL and why

Developers building SaaS and business-to-business applications who need login, single sign-on and multi-tenancy.

ZITADEL is an open-source identity and access management platform with single sign-on over OpenID Connect and SAML, multi-factor login and passkeys, multi-tenancy, an audit trail of all events, and APIs.

A typical use: A software company sells its application to other businesses, each wanting its own branding and users. In ZITADEL each customer is an organisation with its own branded login and self-service user management, and the application signs everyone in through OpenID Connect.

From the upstream project's own description: https://github.com/zitadel/zitadel, https://zitadel.com/docs.

ZITADEL is distributed under its upstream licence (AGPL-3.0-only); the kit contains upstream's source under that licence, and each vendored component under its own.

## Download

From the [v4.21.0-CE-ubuntu24.04-r2 release](https://github.com/readystack-dev/zitadel/releases/tag/v4.21.0-CE-ubuntu24.04-r2): `ReadyStack-zitadel-v4.21.0-CE-ubuntu24.04-r2.tar.gz` (900.5 MB), SHA-256 `39f7745302c9c3fb285768692570002966816a8f07f4f3c0b5df9cbfbc749a18`.

```sh
sha256sum --check --ignore-missing SHA256SUMS
```

## Verify and rebuild

The rebuild statement is signed with the ReadyStack release key. Check the signature before you rely on it:

```sh
cosign verify-blob --key https://readystack.dev/keys/cosign.pub \
  --bundle ReadyStack-zitadel-v4.21.0-CE-ubuntu24.04-r2.rebuild.json.sigstore ReadyStack-zitadel-v4.21.0-CE-ubuntu24.04-r2.rebuild.json
```

Unpack with `-p` so file modes are kept, then follow the kit's own README.md and docs/REBUILD.md:

```sh
tar -xpzf ReadyStack-zitadel-v4.21.0-CE-ubuntu24.04-r2.tar.gz
cd v4.21.0-CE-ubuntu24.04-r2
less README.md docs/REBUILD.md
```

The build trail (`ReadyStack-zitadel-v4.21.0-CE-ubuntu24.04-r2.trail.json`, signed the same way, and its Markdown copy) records how this release was built and checked.

## This repository

`recipe/` holds the kit's recipe files (Dockerfiles, build scripts, pins) as published at https://readystack.dev/products/zitadel/recipe. The complete kit is the release download. Each release is a tag here. How to report a vulnerability: [SECURITY.md](SECURITY.md).

## About ReadyStack

**Stable, Open-source Releases, Automated.** ReadyStack releases popular open-source apps every week with every available critical and high security fix applied, plus full documentation, reference data, tests and a build recipe that recreates each release bit-for-bit. Each release is rebuilt from its pinned inputs with the network off, checked against its published digest, signed, and scanned and graded again every day. The images and build kits are free, and ReadyStack is soon to be a nonprofit.

[readystack.dev](https://readystack.dev) · [All products](https://readystack.dev/products.html) · [Build kits on GitHub](https://github.com/readystack-dev) · [Defect log](https://readystack.dev/defects.html) · contact@readystack.dev

— ReadyStack · https://readystack.dev
