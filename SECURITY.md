# Security and Privacy Policy

## Purpose of This Repository

This repository is a public, sanitized hardware and software field report for the Airtel/Nokia AAP321NK. It contains documentation only — no executable exploits, no vendor firmware, and no device-specific secrets.

## Sanitization Standards

All logs, configuration snippets, and test reports published here must be scrubbed of:

- **Credentials:** Root passwords, Wi-Fi PSKs, TR-069/ACS usernames and passwords, and service API tokens.
- **Cryptographic Material:** SSH private/public keys, TLS private keys, and host key fingerprints.
- **Device Identifiers:** Serial numbers, MAC addresses, IPv6 DUIDs, ULA prefixes, and WAN/ISP IP addresses.
- **Proprietary Assets:** Complete firmware dumps, UBI/MTD partition backups (`0:QSEE`, `0:APPSBL`, `0:ART`, `rootfs`), and vendor configuration archives.

## Responsible Use

This repository documents hardware capabilities, resource limits, and software stability for interoperability and educational evaluation only.

## Reporting Sensitive Data Leaks

If you notice any accidentally exposed identifier, credential, or proprietary artifact in this repository, please open an issue or contact the maintainer immediately so it can be removed from both the working tree and Git history.
