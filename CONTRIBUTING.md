# Contributing to Lamport Robotics

Thanks for your interest in contributing to Lamport Robotics! All repositories live under [`github.com/Lamport-Robotics`](https://github.com/Lamport-Robotics).

## Where to Contribute

| Repository | Focus | License |
|---|---|---|
| [`pincer1`](https://github.com/Lamport-Robotics/pincer1) | Hexapod cold wallet (C firmware, daemon, robot software, extension) | MIT |
| [`lamport-vault`](https://github.com/Lamport-Robotics/lamport-vault) | Post-quantum hash-based custody on Solana (devnet) | MIT |
| [`lamport-heir`](https://github.com/Lamport-Robotics/lamport-heir) | Inheritance for Vault and Pincer1 (devnet, unaudited) | MIT |
| [`lamport-warden`](https://github.com/Lamport-Robotics/lamport-warden) | Browser extension that explains Solana transactions before signing | MIT |
| [`lamport-build`](https://github.com/Lamport-Robotics/lamport-build) | Native macOS SwiftUI coding agent | MIT |
| [`lamport-os`](https://github.com/Lamport-Robotics/lamport-os) | Embodied robot learning (Python) | MIT |
| [`microstar`](https://github.com/Lamport-Robotics/microstar) | Walking robot simulation, training, and printable head | Apache-2.0 |
| [`instar`](https://github.com/Lamport-Robotics/instar) | Autonomous AI robot design agent (Python) | *(pending)* |

## How to Submit a Change

1. **Check open issues and PRs first** to avoid duplicating work.
2. **Fork** the target repository and create a focused branch (e.g., `fix/plain-spl-transfer` or `docs/add-security-policy`).
3. **Keep changes small and scoped.** One issue or logical fix per PR makes review much faster.
4. **Run the existing tests** listed in that repository's `README.md` before opening a PR (for example, `python3 -m unittest discover -s tests` for `instar`, or wallet/extension tests for `lamport-warden`).
5. **Never commit secrets**, API keys, private keys, or `.env` files.
6. **Be explicit about what was tested** — especially when a change touches firmware, cryptography, Solana programs, or requires physical hardware.

## Security Issues

For security vulnerabilities, **do not open a public issue**. Please follow [`SECURITY.md`](./SECURITY.md) and contact `support@lamportrobotics.com`.

## Issues & Reviews

Good bug reports include:
- Repo and commit hash
- Steps to reproduce
- Expected vs. actual behavior (with logs/output when possible)

## Licensing

By submitting a pull request to a licensed repository, you agree that your contribution is licensed under that repository's existing license.
