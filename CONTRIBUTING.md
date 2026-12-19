# Contributing

Contributions from other Airtel/Nokia AAP321NK owners, OpenWrt developers, and IPQ5018 researchers are welcome. Because this repository is an evidence-based field report, all submissions must follow strict accuracy and sanitization standards.

## What to Contribute

- Independent test reports using [templates/test-report.md](templates/test-report.md)
- Verified hardware details (e.g., board revisions, flash chip IDs, serial console boot logs)
- Memory usage measurements (`free -m`, `/proc/meminfo`, `dmesg` OOM traces)
- Corrections to inaccuracies or outdated build notes

## Technical Accuracy Rules

1. **Report exact versions:** Include the OpenWrt snapshot/release string, kernel version, and date of testing.
2. **Distinguish observation from generalization:** Clearly state whether a finding is from a single unit/configuration or reproducible across multiple builds.
3. **Do not invent benchmarks:** Only submit numbers directly observed in tool output or device logs.
4. **No unverified cross-device instructions:** Do not copy installation or recovery steps from other IPQ5018 boards unless verified on the AAP321NK.

## Sanitization Checklist (Required)

Before opening a pull request or issue, verify that your submission does **not** contain:

- Passwords, PSKs, API tokens, or TR-069/ACS credentials
- SSH private or public keys, host key fingerprints, or certificates
- Personal/WAN IP addresses, MAC addresses, DUIDs, or device serial numbers
- Proprietary firmware dumps, `mtd` partition backups, or vendor binary blobs

See [SECURITY.md](SECURITY.md) for full sanitization rules.
