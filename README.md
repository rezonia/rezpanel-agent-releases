# RezPanel Agent Releases

Verified production binaries for the RezPanel agent. This repository contains release authority documents only; agent source remains private and binaries are published only as GitHub Release assets.

## Supported hosts

- Ubuntu 20.04 or newer with systemd
- Linux AMD64 (`amd64`) and ARM64 (`arm64`)
- Docker installed and operational before agent installation

## Installation

Production installation assets will be published with exact SemVer releases. There is no `latest` installation contract. Do not use GitHub-generated source archives: they contain only this repository’s authority documents, not the agent source or production binary.

Each release contains:

- `rezpanel-agent_<version>_linux_amd64.tar.gz`
- `rezpanel-agent_<version>_linux_arm64.tar.gz`
- `install-agent.sh`
- `manifest.json`
- `SHA256SUMS`

Same-release SHA-256 checksums detect corruption but do not protect against compromise of this repository or its publisher. Control of the publisher is equivalent to root on hosts using the one-paste installer.

## Provenance

Public artifacts identify an exact version, opaque public build ID, and UTC build timestamp. Private RezPanel CI retains the mapping from build ID to private source commit. Private-source builds are not independently reproducible from this repository.


## Release contract

Release assets are append-only by policy and monitoring. GitHub does not make release assets cryptographically immutable. A publisher must fail if a tag, release, or asset name already contains different bytes; identical verified bytes may be accepted only as an idempotent retry. A correction requires a new version.

A release is installable only when all five assets named above exist, every recorded size and SHA-256 matches the published bytes, and `manifest.json` declares `release_complete: true`. The completeness marker is written only after the matching immutable ctl, worker, and frontend coordinates and both agent archives verify. Partial releases must not be recommended or installed.

### Manifest schema v1

`manifest.json` is a UTF-8 JSON object with these required fields:

- `schema_version`: integer `1`;
- `agent_version`: exact `vMAJOR.MINOR.PATCH` SemVer tag;
- `build_id`: opaque public build identifier;
- `built_at`: UTC RFC 3339 timestamp;
- `state_schema`: object containing inclusive `min` and `max` compatible local-state schema integers;
- `transport`: object containing `wss_capable` and `legacy_only` booleans;
- `platforms`: object with exactly `linux-amd64` and `linux-arm64`; each record contains `filename`, byte `size`, and lowercase hexadecimal `sha256`;
- `platform_coordinates`: immutable ctl, worker, and frontend image digests for the same version;
- `release_complete`: boolean, false or absent until all release channels verify.

`SHA256SUMS` covers both archives, `install-agent.sh`, and `manifest.json`. The manifest does not contain its own checksum, avoiding a circular hash. Installer and manifest hashes share the release publisher trust root and therefore provide integrity, not publisher-independent authenticity.

The first production release must be WSS-capable and must set `legacy_only` to false. An older binary may be installed as a downgrade only when its declared state-schema range includes the host's current schema.

## Publisher policy

Only protected private RezPanel tag CI may mint the repository-restricted publisher token. Pull requests and manual workflow dispatches build and validate bundles without that token. Publication stages and verifies every asset before exposing a complete release. Repository release deletion or asset mutation is a security event and must be investigated; monitoring and private build-ID-to-source evidence are retained in the private repository.
