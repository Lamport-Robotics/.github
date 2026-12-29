# Security Policy

Security is central to Lamport Robotics. Thank you for helping keep our hardware, firmware, browser extensions, and Solana programs safe.

## Reporting a Vulnerability

**Please do not open a public GitHub issue for security vulnerabilities.**

Instead, report suspected vulnerabilities privately using one of these channels:

1. **Email:** `support@lamportrobotics.com` (subject prefix: `[SECURITY] <repo-name>`)
2. **GitHub Private Vulnerability Reporting:** use the **Security → Report a vulnerability** tab on the affected repository if enabled.

### What to include
- Repository name and commit hash or version
- Component affected (e.g., SE050/RP2350 firmware, daemon, Solana program, browser extension)
- Clear reproduction steps or proof-of-concept
- Potential impact and suggested fix (if available)

## Scope

In scope:
- [`pincer1`](https://github.com/Lamport-Robotics/pincer1) — firmware, consent controller, daemon, and browser extension *(see its threat model in [`docs/SECURITY.md`](https://github.com/Lamport-Robotics/pincer1/blob/main/docs/SECURITY.md))*
- [`lamport-vault`](https://github.com/Lamport-Robotics/lamport-vault) — post-quantum LMS vault/registry programs and SDK
- [`lamport-heir`](https://github.com/Lamport-Robotics/lamport-heir) — inheritance modules *(currently devnet only, not audited)*
- [`lamport-warden`](https://github.com/Lamport-Robotics/lamport-warden) — Solana transaction-inspection browser extension
- [`lamport-build`](https://github.com/Lamport-Robotics/lamport-build) — macOS coding agent

> **Note:** Several repositories (`lamport-vault`, `lamport-heir`, and experimental branches) are explicitly marked **devnet only / unaudited**. Please treat findings accordingly and test strictly on localnet/devnet or your own hardware — never against third-party wallets or funds.

## Response & Disclosure
- We aim to acknowledge receipt promptly and coordinate a fix before public disclosure.
- Please avoid sharing exploit details publicly until a patch or mitigation is available.
- We currently do not advertise a formal bug bounty program, but valid disclosures will be credited upon request.
