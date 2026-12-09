---
layout: CV
title: Curriculum Vitae
permalink: /CV
---
# Yashwanth Sai Sollu

**[Twitter](https://x.com/Yash_1208)** - **[LinkedIn](https://www.linkedin.com/in/yashwanth-sai-sollu-009a50201/)** -
**[GitHub](https://github.com/yashwanth-supra)** - **[Blog](https://yashwanth1208.github.io/)**<br>
**yashwanthsaisollu@gmail.com** - **India**

---

## Work Experience
### Supra
**Blockchain Engineer** *Oct 2024 - Present*

I build [Supranova](https://supranova.ai/), a cross-chain bridge that moves real funds on mainnet. In the light-client paths, the destination contracts verify both what the source chain finalized and whether the transfer event happened there.

#### Light clients and on-chain verification

- **Ethereum and BSC.** Shipped both light clients in Move on Supra mainnet. The Ethereum client verifies BLS sync-committee updates, SSZ block-root proofs, and Merkle-Patricia receipt proofs. The BSC client parses Parlia header extra-data, verifies BLS fast-finality votes and ECDSA seals, and tracks validator rotation across epochs with pruning and turn-length checkpoints.
- **Polygon.** Built a light client for Polygon.
- **Supra to Ethereum.** Built the Supra EVM light client and committee manager for verifying Supra events and transaction inclusion.
- **Protocol upgrades.** Maintained Ethereum compatibility across Pectra, including EIP-7702 transaction receipts, and Fusaka. Worked on generalized indices, proofs through the execution block hash, and fork-aware signing domains for Gloas/Glamsterdam. Upgraded the BSC light client for Fermi.

#### Token bridge and contracts

- Built the bidirectional token bridge (Ethereum/BSC to Supra and Supra to Ethereum) supporting native SUPRA, fungible assets and wrapped tokens
- Built the lock-and-release vault and wrapped-token factory, including an on-chain v1 to v2 migration. Added finality, safe, and optimistic verification tiers for different latency and security needs.
- Per-token release and lock limits, minimum bridge amounts and pause guards on every permissionless entry point
- Developed the EVM-side Solidity contracts: upgradeable HypernovaCore with on-chain BLS12-381 committee verification, FeeOperator, TokenVault and WrappedTokenFactory, keeping message formats, fees and limits in parity with the Move implementation
- Built dynamic fees using oracles and Uniswap V3 TWAP, with stale-price checks. Normalized amounts across different token decimals with overflow and precision-loss handling. Implemented tiered relayer and committee-updater rewards and a protocol treasury.
- Adapted a multisig-attested bridge for Base, Arbitrum, Optimism, and Robinhood Chain, where proof-based verification was not feasible for the integration.

#### Distributed systems in Rust

Built a 10-service Rust workspace with Tokio, alloy, RabbitMQ, and SQLite. Permissionless relayers can process the same event independently, and each transfer has to settle exactly once.

- **Event ingestion.** The listener tracks source-chain bridge events, persists its cursor so it can resume after a restart, and publishes events to RabbitMQ.
- **Proof submission.** Permissionless relayers generate and submit proofs in concurrent batches with bounded parallelism, serialized ACK/NACK handling, and graceful drain on shutdown.
- **Light-client support.** A sync-committee updater keeps the on-chain Ethereum client current. A separate indexer backfills beacon block roots into SQLite and serves them over HTTP for historical proofs.
- **Operations.** Built per-service configuration, encrypted secrets, shared logging, task orchestration, and Docker/Jenkins deployment for the workspace.

#### Hub-and-spoke messaging (in progress)

- Building a hub-and-spoke architecture with Supra as the hub and Ethereum, BSC, and Supra EVM as spokes. A payload-agnostic publisher with sequential message IDs and per-destination enablement lets services beyond token bridging use the same transport.
- Building a shared inbound verifier with replay protection across terminal delivery and relaying, plus pluggable per-chain proof verifiers. A spoke-to-spoke relayer routes messages through Supra, with the first hop proven by the source-chain light client.

#### Security and research

- Took all Move and Solidity contracts through the full audit lifecycle, from audit prep through remediation to mainnet release
- Remediated findings including fund-release and decimal-precision issues, replay protection and proof-input validation
- Designed and ran testing pipelines with unit, mutation and end-to-end tests, and raised coverage across all core Move modules
- Reviewed PRs for protocol design and implementation across Rust, Move and Solidity
- Researched consensus and finality in Avalanche, Sonic, BSC, Arc, Tempo, and Plasma to assess light-client feasibility

## Open Source Contributions

- **[Besu #12158](https://github.com/besu-eth/besu/pull/12158)** kept a local block-building blob limit out of Ethereum block validation. The change prevents a node's configuration from altering which imported blocks it accepts. Added regression tests for configured limits above and below the protocol limit.
- **[Zed #68016](https://github.com/zed-industries/zed/pull/68016)** made empty pushes to the Rust rope return before updating its tree. This avoids unnecessary node copies when the tree is shared. In the PR benchmark, the 64 KiB shared-rope case dropped from 363 ns to 3.9 ns per iteration.
- **[Zed #68028](https://github.com/zed-industries/zed/pull/68028)** prevented a panic in the Tailwind language server adapter when settings were supplied as non-object JSON. Non-object values now fall back to the defaults, while valid object settings are preserved.

## Talks
### BINUS University, Indonesia
**Workshop** *Jul 2026*

Invited to deliver a Web3 security workshop for undergraduate students, covering blockchain security fundamentals, smart contract auditing concepts, common attack patterns, and industry best practices.

### BITS Pilani, Dubai Campus
**Guest Lecture** *May 2026*

Delivered an industry session on smart contract vulnerabilities for undergraduate students as part of the Industry Connect initiative for BITS463 Cryptography, integrating practical security insights with academic instruction.

## Writing and Publications
- [OZ's Move-over CTF](/blog/move-over-ctf-writeup) - write-up of OpenZeppelin's Sui Move security CTF, including how Sui Move differs from Aptos Move
- [The 13 Seconds Ethereum Bridge](/blog/the-13-seconds-ethereum-bridge) - what Ethereum's Fast Confirmation Rule means for bridges that wait ~13 minutes for finality
- [A Survey on Cryptography](https://thegrenze.com/index.php?display=page&view=journalabstract&absid=3114&id=8) - published paper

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
- Selected for Amazon ML Summer School 2023, a 4-week program covering supervised and unsupervised learning, deep learning, sequential models and generative AI

## Domains of interest
- Blockchain Interoperability
- Light Clients and Consensus
- Security Research
- Smart Contract Auditing
- DeFi
- Zero Knowledge Proofs
