---
layout: CV
title: Curriculum Vitae
permalink: /CV
---
# Yashwanth Sai Sollu

**[Twitter](https://x.com/Yash_1208)** - **[LinkedIn](https://www.linkedin.com/in/yashwanth-sai-sollu-009a50201/)** -
**[GitHub](https://github.com/yashwanth1208)** - **[Blog](https://yashwanth1208.github.io/)**<br>
**yashwanthsaisollu@gmail.com** - **India**

---

## Work Experience
### Supra
**Blockchain Engineer** *Oct 2024 - Present*

I build [Supranova](https://supranova.ai/), a cross-chain bridge that moves real funds on mainnet.

#### Light clients and on-chain verification

Built light clients for **Ethereum, BSC, Polygon, and Supra EVM**. The destination contracts verify source-chain consensus and transfer inclusion on-chain. The Ethereum and BSC clients run in Move on Supra mainnet, verifying Ethereum sync-committee, block-root, and receipt proofs and BSC Parlia votes and validator rotation. For the Supra-to-Ethereum path, I built the light client and committee manager that verify Supra events and transaction inclusion.

Maintained compatibility through Ethereum Pectra and Fusaka and BSC Fermi, and worked on proof and signing-domain changes for Gloas/Glamsterdam.

#### Token bridge and contracts

- Built the bidirectional token bridge in Move and Solidity, including the token vault, wrapped-token factory and v1 to v2 migration, three verification tiers, rate limits, and pause guards.
- Implemented BLS12-381 committee verification in upgradeable Solidity contracts, dynamic fees using oracles and Uniswap V3 TWAP, and cross-chain decimal normalization.
- Adapted a multisig-attested bridge for Base, Arbitrum, Optimism, and Robinhood Chain. Took the Move and Solidity contracts through audit preparation, remediation, and mainnet release.

#### Distributed systems in Rust

Built a 10-service Rust workspace with Tokio, alloy, RabbitMQ, and SQLite. Permissionless relayers can process the same event independently, and each transfer has to settle exactly once.

- Implemented event ingestion with a persistent cursor and proof submission with bounded parallelism, serialized ACK/NACK handling, and graceful drain.
- Built the Ethereum sync-committee updater and a SQLite-backed HTTP indexer for historical beacon block roots.

#### Hub-and-spoke messaging (in progress)

Building cross-chain message routing through Supra with a payload-agnostic publisher, shared replay protection, and pluggable proof verification.

## Open Source Contributions

- **[Besu (2 merged PRs)](https://github.com/besu-eth/besu/pulls?q=is%3Apr+is%3Amerged+author%3Ayashwanth1208)** separated local blob-building limits from block validation and bounded optimistic gas estimates by the transaction limit.
- **[Zed (2 merged PRs)](https://github.com/zed-industries/zed/pulls?q=is%3Apr+is%3Amerged+author%3Ayashwanth1208)** skipped empty Rust rope pushes (363 ns to 3.9 ns benchmark) and prevented a Tailwind settings panic.
- **[OpenObserve (1 merged PR)](https://github.com/openobserve/openobserve/pulls?q=is%3Apr+is%3Amerged+author%3Ayashwanth1208)** preserved unlimited pagination across streaming search partitions.
- **[LanceDB (15 merged PRs)](https://github.com/lancedb/lancedb/pulls?q=is%3Apr+is%3Amerged+author%3Ayashwanth1208)** fixed data and query correctness across partial updates, scans, projections, scoring, full-text search validation, schemas, and Arrow metadata.
- **[Lance (8 merged PRs)](https://github.com/lance-format/lance/pulls?q=is%3Apr+is%3Amerged+author%3Ayashwanth1208)** fixed vector and full-text search semantics, scan paging and row filters, row-offset handling, and backtick column names in reads and writes.

## Talks and Publications

- **BINUS University, Indonesia.** Web3 security and smart contract auditing workshop, Jul 2026.
- **BITS Pilani, Dubai Campus.** Guest lecture on smart contract vulnerabilities for BITS463 Cryptography, May 2026.
- [A Survey on Cryptography](https://thegrenze.com/index.php?display=page&view=journalabstract&absid=3114&id=8). Published paper.

## Technical Skills

**Languages:** Rust, Move, Solidity, Go, TypeScript, Python, C/C++

**Blockchain:** EVM, Move VM (Supra, Aptos, Sui), Solana, cross-chain interoperability, bridges, light clients, consensus (PoS, BFT, PoSA), L1s and L2s

**DeFi:** AMMs (Uniswap), oracles and TWAP pricing, token bridges, fee and incentive design

**Cryptography:** BLS12-381, ECDSA, Ed25519, Merkle and Merkle-Patricia proofs, ZK fundamentals

**Security:** smart contract auditing and remediation, bridge threat modeling, replay protection, rate limiting

**Backend and infrastructure:** async Rust (tokio, alloy), RabbitMQ, Redis, PostgreSQL, MySQL, SQLite, Docker, Kubernetes, AWS/GCP, Jenkins, Git

**Tools:** Foundry

## Education
VNR Vignana Jyothi Institute of Engineering and Technology, Telangana, India *2020 - 2024*

*Bachelor of Technology, Computer Science and Engineering* **CGPA: 8.13/10**

## Achievements
- Placed 3rd in the IBC Continuum Web3.0 Hackfest after reaching the top 300 of 20,000+ participants
- Ranked 1193 among 35,000+ participants in Google Code Jam 2021
- Selected for Amazon ML Summer School 2023
