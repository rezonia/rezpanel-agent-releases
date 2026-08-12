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
