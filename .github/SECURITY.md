# Security Policy

## Supported Versions

We release security fixes for the versions listed below. Versions not listed here no longer receive security updates — please upgrade to a supported version.

| Version  | Supported                      |
| -------- | ------------------------------ |
| `v2.x`   | Yes (current)                  |
| `v1.x`   | Yes (LTS, critical fixes only) |
| `< v1.0` | No                             |

We strongly recommend pinning to the latest patch release of a supported major version in your workflows:

```yaml
# Recommended: pin to a specific release tag
uses: owner/repo@v2.3.1

# Also acceptable: pin to a commit SHA for maximum supply chain integrity
uses: owner/repo@abc123def456
```

---

## Reporting a Vulnerability

**Do NOT report security vulnerabilities via public GitHub Issues, Discussions, or Pull Requests.**

Disclosing a vulnerability publicly before a fix is available puts all users at risk.

### Preferred Reporting Channels

1. **GitHub Private Security Advisory (preferred)**
   Navigate to the repository's **Security** tab → **Advisories** → **Report a vulnerability**.
   This opens a private, encrypted thread between you and the maintainers.

2. **Email**
   Send a report to: `security@example.com`
   Encrypt your message with our PGP key if the report is sensitive (see below).

### What to Include in Your Report

Please provide as much of the following as possible:

- A clear description of the vulnerability and its impact
- The affected versions
- Steps to reproduce the issue (a minimal proof-of-concept is extremely helpful)
- Any suggested mitigations or patches
- Whether you intend to publish details and, if so, your preferred timeline

---

## Response Timeline

| Milestone                              | Target SLA                            |
| -------------------------------------- | ------------------------------------- |
| Acknowledgment of your report          | Within **48 hours**                   |
| Initial assessment and severity triage | Within **5 business days**            |
| Fix developed and tested               | Within **30 days** (critical: 7 days) |
| Coordinated public disclosure          | After fix is released, jointly agreed |
| CVE assignment (if applicable)         | Upon or before public disclosure      |

We follow **coordinated disclosure**: we will work with you to agree on a disclosure timeline that allows us to protect users while giving you credit for your discovery.

---

## Severity Classification

We use [CVSS v3.1](https://www.first.org/cvss/specification-document) to score vulnerabilities:

| CVSS Score | Severity | Response Target    |
| ---------- | -------- | ------------------ |
| 9.0–10.0   | Critical | 7 days             |
| 7.0–8.9    | High     | 14 days            |
| 4.0–6.9    | Medium   | 30 days            |
| 0.1–3.9    | Low      | Next release cycle |

---

## PGP Public Key

Use this key to encrypt sensitive vulnerability reports sent via email.

```
-----BEGIN PGP PUBLIC KEY BLOCK-----
[Replace this block with the project's actual PGP public key.
 Generate with: gpg --gen-key && gpg --armor --export <key-id>]
-----END PGP PUBLIC KEY BLOCK-----
```

Key fingerprint: `[Replace with actual fingerprint, e.g.: ABCD 1234 EF56 7890 ABCD  1234 EF56 7890 ABCD 1234]`

To import and use:

```bash
gpg --import pubkey.asc
gpg --encrypt --recipient security@example.com report.txt
```

---

## Security Best Practices for Users

When using this action in your workflows, we recommend:

1. **Pin to a specific version** (tag or SHA) to prevent unexpected changes from affecting your pipeline.
2. **Review permissions** granted to the action — use the minimum `permissions` scope required.
3. **Do not pass secrets as plain inputs** if the action logs them; use environment variables instead.
4. **Enable Dependabot** for automated version update notifications.
5. **Review the action's source code** before use, especially for self-hosted runners with access to sensitive environments.

---

## Acknowledgments

We are grateful to all security researchers who responsibly disclose vulnerabilities. Confirmed reporters will be acknowledged in our release notes and, with their consent, in a public Hall of Fame.
