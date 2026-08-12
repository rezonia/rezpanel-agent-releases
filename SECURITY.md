# Security Policy

## Reporting a vulnerability

Do not open a public issue for a suspected vulnerability. Use GitHub private vulnerability reporting for this repository.

Include the affected release version, architecture, observed behavior, reproduction details, and impact. Do not include production enrollment tokens, credentials, or host data.

## Release trust boundary

Release archives, the manifest, checksums, and installer share the same GitHub publisher trust root. Their hashes provide transport and integrity checking, not independent authentication against publisher compromise.
