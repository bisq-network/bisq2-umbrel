# Security Policy

This policy covers the **Bisq 2 Node package for Umbrel**, including the
community app store manifest, container images selected by the package,
data mounts, and how the app proxy protects the pairing page.

For vulnerabilities in Bisq 2 itself, follow the
[Bisq 2 security policy](https://github.com/bisq-network/bisq2/security/policy).

## Reporting a vulnerability

[Report an Umbrel package vulnerability privately to the Bisq maintainers](https://github.com/bisq-network/bisq2-umbrel/security/advisories/new).
Keep vulnerability details out of public issues, pull requests, and discussions.

Please include the following details in your report.

- The Bisq 2 Node version shown in Umbrel, your umbrelOS version, and which
  app store you installed the package from.
- What access an attacker needs and what they could do or learn. For pairing
  page issues, mention whether you were signed in to Umbrel.
- Steps to reproduce the issue, ideally from a fresh install. If it only occurs
  after an upgrade or restore, include the previous package version.
- Whether you would like credit in the release notes and which name to use.

A pairing code can grant control of the node. Redact pairing codes, QR images,
private keys, and other credentials from logs and screenshots before sharing them.
Please coordinate public disclosure with the maintainers so users have time to
update.
