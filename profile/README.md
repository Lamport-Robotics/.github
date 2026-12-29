# Lamport Robotics

**Open-source robotics and cryptographic security for on-chain money.**
The hardware keeps the keys, reads every transaction out loud, and signs only when you are physically present.

[Website](https://lamportrobotics.com) · [X / Twitter](https://x.com/LamportRobotics) · [Email](mailto:support@lamportrobotics.com)

---

## Repositories

### Hardware & Custody
| Repository | What it is | Stack | Status |
|---|---|---|---|
| [`pincer1`](https://github.com/Lamport-Robotics/pincer1) | Hexapod cold wallet (NXP SE050, Lidar, depth camera, consent display) | C · JS/TS · Python | Active (first edition) |
| [`lamport-vault`](https://github.com/Lamport-Robotics/lamport-vault) | Post-quantum hash-based custody on Solana (LMS / RFC 8554) | Rust · TypeScript | Devnet |
| [`lamport-heir`](https://github.com/Lamport-Robotics/lamport-heir) | Inheritance layer for Lamport Vault and Pincer1 | TypeScript | Devnet · unaudited |
| [`lamport-warden`](https://github.com/Lamport-Robotics/lamport-warden) | Browser extension explaining Solana transactions before signing | TypeScript · Chrome | Active |

### AI & Embodied Robotics
| Repository | What it is | Stack | Status |
|---|---|---|---|
| [`instar`](https://github.com/Lamport-Robotics/instar) | Autonomous AI agent designing and funding its own humanoid body | Python · Three.js · MuJoCo | Active |
| [`microstar`](https://github.com/Lamport-Robotics/microstar) | Small walking robot with simulator, training, and printable head | Python · Dyno | Simulation |
| [`lamport-os`](https://github.com/Lamport-Robotics/lamport-os) | Embodied learning — a robot learns its own body by moving and watching | Python | Active |
| [`lamport-build`](https://github.com/Lamport-Robotics/lamport-build) | Native macOS coding agent for dApps, Solana programs, and scripts | Swift · SwiftUI | Active |

---

## Get Involved

We welcome builders, security reviewers, embedded engineers, and testers:

- **Security & reviews:** inspect `pincer1` ([`docs/SECURITY.md`](https://github.com/Lamport-Robotics/pincer1/blob/main/docs/SECURITY.md)) and help resolve open design notes like [`pincer1#11`](https://github.com/Lamport-Robotics/pincer1/issues/11).
- **Post-quantum crypto:** review or benchmark RFC 8554/9858 vectors in [`lamport-vault`](https://github.com/Lamport-Robotics/lamport-vault).
- **QA & real-world testing:** test [`lamport-warden`](https://github.com/Lamport-Robotics/lamport-warden) against Phantom, Solflare, and Backpack and report edge cases.
- **Robotics & simulation:** explore [`microstar`](https://github.com/Lamport-Robotics/microstar), [`lamport-os`](https://github.com/Lamport-Robotics/lamport-os), and [`instar`](https://github.com/Lamport-Robotics/instar).

Read [`CONTRIBUTING.md`](https://github.com/Lamport-Robotics/.github/blob/main/CONTRIBUTING.md) before opening a PR. For security vulnerabilities, please follow [`SECURITY.md`](https://github.com/Lamport-Robotics/.github/blob/main/SECURITY.md) — never open a public issue.
