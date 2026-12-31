# Sidekick — Decentralized Freelance Payment-Streaming Protocol

A **34-page Blockchain Technology (BCT) project report** for **Sidekick**, a trustless decentralized application (dApp) that replaces 30–90 day freelance invoice cycles with continuous, per-second ERC-20 payment streaming on EVM smart contracts.

- **Live Demo:** https://getsidekick.vercel.app
- **Report Included:** [`Sidekick-BCT-Project-Report.docx`](./Sidekick-BCT-Project-Report.docx)
- **Course:** T.Y.B.Sc. Computer Science — Semester V, Bhavan's College (2026–27)

## How It Works

1. An employer locks an **ERC-20 stablecoin** deposit inside the `StreamManager` smart contract and configures the engagement window.
2. Funds unlock continuously every second: `withdrawable = ratePerSecond × elapsedSeconds`.
3. Freelancers withdraw unlocked earnings anytime without intermediaries; employers can cancel and reclaim only the unstreamed remainder.

## Tech Stack & Concepts

- **Smart Contracts:** Solidity, ERC-20, EVM Layer-2 (Polygon / Arbitrum)
- **Web3 & Backend:** `ethers.js`, Node.js indexing & API layer
- **Frontend:** React + Wallet UX
- **Core Concepts:** Proof-of-Stake consensus, Merkle-tree commitments, trustless non-custodial escrow

## Team (Group 8 — Bhavan's College)

- **Abhishek Singh** (TYCS52)
- Aman Singh
- Aditya Yadav
- Ritesh Yadav
- Darshan Dubey

**Project Guide:** Shamaila Baloch

---
GitHub: [@abhiccb-oss](https://github.com/abhiccb-oss) • Portfolio: https://abhiccb-oss.github.io/abhishek-portfolio/
