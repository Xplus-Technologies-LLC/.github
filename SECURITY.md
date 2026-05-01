# Security Policy

XPlus Technologies LLC takes security seriously. This document describes how to report vulnerabilities in our open-source projects and how we respond.

## Reporting a vulnerability

If you discover a security vulnerability in any of our public repositories or services, please **do not open a public issue**. Instead, email:

**security@xplustechnologies.com**

Include in your report:

- A clear description of the vulnerability
- Steps to reproduce (proof of concept if possible)
- Affected versions, components, or repositories
- Your assessment of impact and severity
- Whether you have already reported it to a third party

If you would like to encrypt your report, use our PGP key on request. We will acknowledge receipt within 24 hours and provide a substantive response within 72 hours.

## Scope

This policy covers:

- All public repositories under [github.com/Xplus-Technologies-LLC](https://github.com/Xplus-Technologies-LLC)
- The `xplustechnologies.com` website and its API endpoints
- The `xplusfinance.org` product and its API endpoints
- Open-source projects: Stackweld, Cybersecurity Toolkit, Claude Code Agents

## What we ask

- **Responsible disclosure.** Do not exploit, modify or destroy data. Do not disclose publicly until we have had a reasonable opportunity to remediate (typically 90 days, sooner if the issue is being actively exploited).
- **Stay within scope.** No DDoS, social engineering of our staff, or testing on systems that are not ours.
- **Be patient.** We are a small team. We commit to clear communication and reasonable timelines.

## What you get

- **Public acknowledgment** in the project's release notes (with your permission).
- **Priority response** for severe issues — we may pause feature work until a fix is shipped.
- **Coordination** with you on disclosure timing.

We do not currently offer cash bounties, but we are happy to recommend you to peers and provide a written reference.

## Out of scope

- Issues that require physical access to a user's device
- Vulnerabilities in third-party dependencies that are not directly exploitable through our products (please report those upstream)
- Self-XSS that requires the victim to paste attacker-controlled content into the developer console
- Missing security headers without a demonstrated impact

## Hall of fame

Researchers who have responsibly disclosed valid vulnerabilities will be listed here, with their consent.

_Currently empty — be the first._
