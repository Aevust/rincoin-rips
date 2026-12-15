# Rincoin Improvement Proposals (RIPs)

> [!IMPORTANT]
> **Frozen.** Maintenance of Rincoin Classic, the chain that Rincoin Core v1.1.0 follows, ends on 2026-12-24. This registry is frozen and is archived (read-only) on that date: no new RIPs, revisions or status changes.
>
> - The statuses in the index and in each preamble record the state at the freeze. RIP-0009 and RIP-0010 are `Final`: Rincoin Core v1.1.0 deployed them, and they activated at block 840,000 on 2026-11-30. RIP-0011 is `Final`: the mainnet seal it specifies ships in Rincoin Core v1.1.0. RIP-0003 to RIP-0008 remain `Draft`: none of them was activated on mainnet, and none will advance here.
> - Plans in the RIP texts that had not shipped by the freeze will not ship.
> - Several RIPs cite the whitepaper by its concept DOI (`10.5281/zenodo.17141922`), which resolves to the newest edition. The editions that describe Rincoin Classic are v1.6.4 and earlier.
> - Except for the statuses and the points marked here, this README describes the registry as it was before the freeze.

[![Official Website](https://img.shields.io/badge/Official%20Site-rips.rincoin.org-blue)](https://rips.rincoin.org)
[![Whitepaper v1.6.4](https://img.shields.io/badge/Whitepaper%20v1.6.4-10.5281%2Fzenodo.20674990-blue)](https://doi.org/10.5281/zenodo.20674990)
[![License: CC0-1.0](https://img.shields.io/badge/License-CC0--1.0-lightgrey)](https://creativecommons.org/publicdomain/zero/1.0/)

This repository contains the formal Rincoin Improvement Proposals (RIPs). RIPs describe consensus rules, processes, and best practices for the Rincoin protocol.

> **Official web interface**: https://rips.rincoin.org
> The RIP process itself is defined in [RIP-0001](rip-0001/rip-0001.md).

---

## Index

| Number | Title | Layer | Type | Status | Requires |
|--------|-------|-------|------|--------|----------|
| [0001](rip-0001/rip-0001.md) | RIP Process and Specifications | Process | Process | Active | — |
| [0002](rip-0002/rip-0002.md) | Customized Halving Schedule | Consensus (HF) | Standards Track | **Active** | RIP-0001 |
| [0003](rip-0003/rip-0003.md) | Conditional Stability Valve — Scenario III Activation Protocol | Consensus (HF, conditional) | Standards Track | Draft | RIP-0001, RIP-0002 |
| [0004](rip-0004/rip-0004.md) | MWEB Integration with HogEx Consensus Fix | Consensus (SF, mainnet `NEVER_ACTIVE`) | Standards Track | Draft | RIP-0001 |
| [0005](rip-0005/rip-0005.md) | Proof of Rinne — Reincarnation Consensus Mechanism | Consensus (HF) | Standards Track | Draft | RIP-0001, RIP-0002 |
| [0006](rip-0006/rip-0006.md) | Cryptographic Vault and ZKP Owner Recovery | Consensus (HF) | Standards Track | Draft | RIP-0001, RIP-0005 |
| [0007](rip-0007/rip-0007.md) | Sweeper Bounty Mechanism for Forced Extraction | Consensus (HF) | Standards Track | Draft | RIP-0001, RIP-0006 |
| [0008](rip-0008/rip-0008.md) | Phased Legacy Address Migration Protocol | Consensus (HF) | Standards Track | Draft | RIP-0001, RIP-0006, RIP-0007 |
| [0009](rip-0009/rip-0009.md) | RinHash Transaction Version Enforcement (RIN3) | Consensus (SF) | Standards Track | Final | RIP-0002 |
| [0010](rip-0010/rip-0010.md) | Dynamic Subsidy Scaling | Consensus (HF) | Standards Track | Final | RIP-0002 |
| [0011](rip-0011/rip-0011.md) | Taproot Non-Adoption on Mainnet | Consensus (non-adoption, mainnet `NEVER_ACTIVE`) | Standards Track | Final | RIP-0001 |

---

## Activation Timeline

RIPs activate (or are explicitly sealed) at the following block heights (mainnet, 60 s/block):

| Block Height | Approx. Year | RIP(s) Activating | Status | Mechanism |
|--------------|--------------|-------------------|--------|-----------|
| 0 (genesis) | 0 | RIP-0002 | ✅ Active | Embedded in chainparams from genesis (Core v1.0.6) |
| **— (mainnet `NEVER_ACTIVE`)** | — | RIP-0004 (MWEB) | **Suspended** | Sealed via BIP9 NEVER_ACTIVE; reactivation requires successor RIP |
| **— (mainnet `NEVER_ACTIVE`)** | — | RIP-0011 (Taproot) | **Not adopted** | Sealed via BIP9 NEVER_ACTIVE; Testnet/Regtest retain ALWAYS_ACTIVE; reversible by successor RIP |
| 840 (testnet/regtest height — not 840,000)  | — | RIP-0004 (MWEB) | Active on testnet/regtest | Soft-fork activation for validation purposes |
| 840,000 | ~1.6 | RIP-0002 CH activation boundary, RIP-0009 (RIN3), RIP-0010 (Dynamic Subsidy Scaling) | ✅ Activated 2026-11-30 | Single hard-fork flag day |
| 5,250,000–6,260,000 | ~10–12 | RIP-0003 (CSV) — signaling window | Not scheduled (Draft) | BIP9-style with objective gating, bit 1, threshold 90% |
| 6,300,000 | ~12 | RIP-0002 terminal phase entry / RIP-0003 (if activated) | ⏳ Pending | Automatic |
| 15,768,000 | ~30 | RIP-0007, RIP-0008 | Not scheduled (Draft) | Time-deterministic hard fork |
| ~233,280,000 | >400 | RIP-0005, RIP-0006 (full activation) | Not scheduled (Draft) | Time-deterministic hard fork at PoR |

Current chain progress: see the [Rincoin Core](https://git.rincoin.org/rincoin-core/rincoin) repository.

Rincoin Core is released from [`rincoin-core/rincoin`](https://git.rincoin.org/rincoin-core/rincoin), the canonical Core repository listed in [SECURITY.md](SECURITY.md#canonical-sources). Per [GOVERNANCE.md §Change Submission Discipline and Emergency Exception](GOVERNANCE.md#change-submission-discipline-and-emergency-exception), it is a verified record of reviewed changes rather than a direct editing surface.

Statuses are listed in the index above; each RIP's own preamble is authoritative. RIP-0002 is `Active` on the evidence that the schedule has been enforced from genesis on the Rincoin mainchain via Core v1.0.6, with the Phase 0→1, 1→2, and 2→3 boundaries validated in production. RIP-0009 and RIP-0010 are `Final`: their reference implementation is the Rincoin Core v1.1.0 release, and they came into effect with the Block 840,000 hard fork on 2026-11-30 (see the Activation Timeline). RIP-0011 is `Final`: the mainnet seal it specifies ships in Rincoin Core v1.1.0. RIP-0003 to RIP-0008 remain `Draft` (see the notice at the top).

Reference implementations, which RIP-0001 §RIP Status makes part of the criteria for `Proposed`: RIP-0002 and RIP-0004 are implemented in [`rincoin-sim`](https://github.com/Aevust/rincoin-sim) and [Rincoin Core](https://git.rincoin.org/rincoin-core/rincoin); RIP-0009 (§1 to §7), RIP-0010 and the RIP-0011 mainnet seal are implemented in Rincoin Core [`v1.1.0`](https://git.rincoin.org/rincoin-core/rincoin/releases/tag/v1.1.0) (commit `3a2088d1641a9f865242a65e8876c53ff5268b48`); `rincoin-sim` realised the RIP-0011 seal (commit `3f3aa91`) and RIP-0009 §7 (merge `492b8f7fe1b637cda1103c77b1eea7ada9d8d388`) before Core. RIP-0003 and RIP-0005 through RIP-0008 have none.

**Note on the Block 840,000 hard fork**: RIP-0002 (CH dilation), RIP-0009 (RIN3 transaction-version replay protection), and RIP-0010 (Dynamic Subsidy Scaling implementation) are co-activated as a single, well-announced hard-fork event at Block 840,000. Consolidating these consensus changes into one flag day minimizes operational disruption for node operators and mining pools. RIN3 P2P capability signaling (the PROTOCOL_VERSION bump to 70018 and the `NODE_RIN3` service bit) is tracked separately as a v1.1.0 networking change and ships with that release rather than activating at a block height. No minimum-peer-version floor is imposed: RIN3 is a soft fork, and gating peers by a self-reported version would create the very split the flag day is designed to avoid.

---

### Notes on mainnet-sealed RIPs (`NEVER_ACTIVE`)

**Note on RIP-0004 (MWEB)**: While the specification is implemented in Core v1.0.6 and validated in `rincoin-sim`, the mainnet activation has been suspended via BIP9 `NEVER_ACTIVE`. The suspension and the decision behind it are documented in §2.1 of RIP-0004. Testnet and regtest activation at block 840 remains in effect for validation purposes. Any future reactivation requires a successor RIP per the conditions outlined in RIP-0004.

**Note on RIP-0011 (Taproot)**: Taproot (BIPs 340–342) is **not adopted** on Rincoin mainnet. The mainnet `DEPLOYMENT_TAPROOT` is sealed via BIP9 `NEVER_ACTIVE` / `NO_TIMEOUT`; Testnet and Regtest retain `ALWAYS_ACTIVE` to preserve upstream test vectors and keep the codepaths exercised in CI. Unlike RIP-0004 (a time-bound suspension pending wallet migration), RIP-0011 is a non-adoption decision under the current protocol family, reversible only by a successor RIP meeting the conditions in RIP-0011 §4. The mainnet seal is applied in `rincoin-sim` (commit `3f3aa91`) and in Core v1.1.0; a wallet-layer guard rejecting Taproot/future-witness sends on mainnet is implemented on the `rincoin-sim` v1.1.1 branch (commit `4aba34a`); v1.1.1 will not be released.

---

## Status Definitions

RIP statuses and the criteria for advancing between them are defined in [RIP-0001](rip-0001/rip-0001.md) §RIP Status.

---

## Core Role Governance

The Core Strategic Authority ([§Core Roles](GOVERNANCE.md#core-roles)), the version-numbering scheme ([§Version Numbering Scheme](GOVERNANCE.md#version-numbering-scheme)), and the succession procedure ([§Succession](GOVERNANCE.md#succession)) are defined in [GOVERNANCE.md](GOVERNANCE.md), which is incorporated by reference into [RIP-0001](rip-0001/rip-0001.md). Current role assignments are maintained in [`governance/core-role.md`](governance/core-role.md).

Authority over consensus-layer changes is bounded by [GOVERNANCE.md §Version Authority](GOVERNANCE.md#version-authority) and [§Network Ratification of Release Candidates](GOVERNANCE.md#network-ratification-of-release-candidates).

For security policy and Core Team verification, see [SECURITY.md](SECURITY.md) or visit [rips.rincoin.org](https://rips.rincoin.org).

---

## Whitepaper Reference

Standards Track RIPs derived from the protocol design normatively cite the Rincoin Whitepaper:

> Tokino, M. *On the Convergence of Regenerative Thermodynamic Security and Economic Incentives.* Rincoin Whitepaper v1.6.4, 4 June 2026. DOI: [10.5281/zenodo.20674990](https://doi.org/10.5281/zenodo.20674990)

The mapping between whitepaper sections and RIPs:

| Whitepaper Section | RIP |
|--------------------|-----|
| Introduction (Tetra-Lemma) | Motivation contexts in RIP-0002, RIP-0005 |
| Network Specifications | (informational; not RIP'd) |
| Customized Halving Mechanism | RIP-0002 (baseline), RIP-0003 (Scenario III), RIP-0009 (RIN3), RIP-0010 (Dynamic Subsidy Scaling) |
| Proof of Rinne | RIP-0005 |
| Algorithmic Governance of τ | RIP-0005 §6 (Delay Parameter Governance) |
| Adversarial Models & Asset Lifecycle | RIP-0006, RIP-0007, RIP-0008 |
| Type A entropic loss | (mathematical foundation; not RIP'd directly) |
| Type B adversarial extraction | RIP-0006 (Vault as defense), RIP-0007 (Sweeper as preemption) |
| Sweeper Gold Rush | RIP-0007 |
| Cryptographic Vault | RIP-0006 |
| Phased Migration & Temporal Smoothing | RIP-0008 |
| Macroeconomic equilibrium analysis | (referenced from RIP-0005, RIP-0006, RIP-0007) |
| Sensitivity Boundaries | (referenced; future Informational RIP candidate) |

Sections are cited by title: the whitepaper's numbering may change between revisions, its titles are stable.

RIP-0004 (MWEB) and RIP-0011 (Taproot non-adoption) are protocol-integration / Layer-1-conservatism decisions not derived from the whitepaper and are intentionally absent from this mapping.

---

## Reference Implementations and Simulations

- [`rincoin-sim`](https://github.com/Aevust/rincoin-sim): regtest validation harness (1/1000 scale). Archived test evidence, all versions: Zenodo [![DOI](https://img.shields.io/badge/DOI-10.5281%2Fzenodo.20363269-blue)](https://doi.org/10.5281/zenodo.20363269)
- [`rincoin-regenerative-simulations`](https://github.com/Aevust/rincoin-regenerative-simulations): Monte Carlo simulation suite for whitepaper §4–§6

---

## Authenticity

Official RIPs are published at **[rips.rincoin.org](https://rips.rincoin.org)**. This repository is the canonical source and staging area.

Each RIP and [GOVERNANCE.md](GOVERNANCE.md) carries a `Canonical-URL` field in its preamble. A copy whose preamble points elsewhere, or whose preamble has been altered, is not canonical regardless of where it is hosted. Verification keys and procedure for the Core Team are maintained in [SECURITY.md](SECURITY.md).

Forks and other copies of this repository or of its documents carry no authority within the RIP process, and must not be presented as the official RIP repository or as a source of official RIPs. The scope of official support and liability is defined in [GOVERNANCE.md §Boundary of Official Support and Liability](GOVERNANCE.md#boundary-of-official-support-and-liability).

---

## Contributing

This registry is frozen (see the notice at the top). Pull requests are not accepted.

---

## License

All RIPs in this repository are licensed under [CC0-1.0](https://creativecommons.org/publicdomain/zero/1.0/). Linked reference implementations carry their own licenses.

The CC0 dedication covers the content of these documents. Per CC0-1.0 §4(a), trademark and patent rights are not waived. Nothing in the dedication authorizes presenting a copy as official.
