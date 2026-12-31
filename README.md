# FORGE Protocol
 
**Federated Offline Resource Governance Engine**
 
> Trustless bilateral resource exchange for disconnected environments. No blockchain. No server. No internet. Just math.
 
[![License: Restrictive](https://img.shields.io/badge/License-Restrictive-red.svg)](#license)
[![Status: Specification](https://img.shields.io/badge/Status-Specification-blue.svg)](#implementation-status)
[![Version: 0.1.0](https://img.shields.io/badge/Version-0.1.0--draft-orange.svg)](#)
 
---
 
## The Problem
 
Every existing system for exchanging resources between parties assumes at least one of:
 
1. **Persistent connectivity** (blockchain, payment networks, cloud ledgers)
2. **Global consensus** (proof-of-work, proof-of-stake, BFT)
3. **Trusted hardware** (secure enclaves, tamper-resistant modules)
4. **Central authority** (banks, clearinghouses, government)
 
When a hurricane kills the cell towers, when a forward unit is behind a communications blackout, when two communities on a mesh network need to coordinate supplies without a server, none of these systems work.
 
Informal trust networks (hawala, handshake agreements, IOUs) work offline but have no cryptographic guarantees. A bad actor can promise the same generator to three different people and there's no mathematical proof of fraud.
 
FORGE solves this: **cryptographically guaranteed bilateral resource exchange that operates fully offline, with no trusted hardware, no global consensus, and automatic fraud detection when connectivity returns.**
 
---
 
## Core Concepts
 
### 1. Chained Bilateral Receipts (CBR)
 
Instead of a global ledger (blockchain), FORGE maintains a **bilateral receipt chain** between every pair of nodes that have ever transacted. Each receipt cryptographically references the previous one, creating a tamper-evident history that belongs to the two parties alone.
 
```
Receipt Chain: Alice <-> Bob
 
R0: [genesis] -> hash_0
R1: [Alice commits 20 gal fuel to Bob] -> hash_1 = H(hash_0 || payload_1 || sig_A || sig_B)
R2: [Bob commits 100 kWh to Alice]     -> hash_2 = H(hash_1 || payload_2 || sig_B || sig_A)
R3: [Alice delivers 20 gal fuel]       -> hash_3 = H(hash_2 || payload_3 || sig_A || sig_B)
...
```
 
Properties:
- **Tamper-evident**: Altering any receipt breaks the hash chain
- **Non-repudiable**: Both parties sign every receipt
- **Portable**: Either party can present the chain to a third party as proof
- **Offline-native**: No network needed to create, sign, or verify receipts
- **Bilateral**: No global state to synchronize
 
### 2. Commitment Bonds
 
Before exchanging, a node issues a **Commitment Bond**: a cryptographic commitment that locks a specific resource quantity for a specific counterparty for a specific duration.
 
```
CommitmentBond {
  bond_id:          UUID v7
  issuer:           NodeID (Ed25519 public key)
  beneficiary:      NodeID
  resource: {
    type:           "fuel:diesel:gallon"
    quantity:       20.0
    quality_hash:   SHA-256 of quality attestation (optional)
  }
  terms: {
    exchange_for:   ResourceDescriptor (what the issuer wants in return)
    expires:        UTC timestamp
    delivery_window: (start, end) UTC timestamps
  }
  collateral: {
    type:           "reputation_stake"
    amount:         Reputation score points at risk
  }
  nonce:            Random 256-bit value (for double-commit detection)
  signature:        Ed25519 signature over all fields
}
```
 
A Commitment Bond is **not** a promise. It is a cryptographic instrument. Once signed and countersigned (accepted), it becomes a receipt in the bilateral chain. Breaking it triggers a verifiable **Breach Proof** that permanently damages the issuer's reputation score across the network.
 
### 3. Double-Commit Prevention
 
The central innovation of FORGE. A node that commits the same resource to two different counterparties is automatically detected through **nonce collision**:
 
**How it works:**
 
Each Commitment Bond includes a `nonce` derived from the resource being committed:
 
```
nonce = HMAC-SHA256(node_secret_key, resource_type || resource_id || quantity || epoch_day)
```
 
Because the nonce is deterministically derived from the resource identity and the calendar day, committing the same resource twice in the same day produces the **same nonce** in two different bonds. When any two counterparties later compare bonds (during reconciliation or through gossip), matching nonces on bonds from the same issuer constitute a **Double-Commit Proof**:
 
```
DoubleCommitProof {
  bond_a:           CommitmentBond (with signature)
  bond_b:           CommitmentBond (with signature)
  proof:            nonce_a == nonce_b AND issuer_a == issuer_b AND beneficiary_a != beneficiary_b
  // Anyone can verify: both bonds are validly signed by the same issuer,
  // both contain the same nonce, but name different beneficiaries.
  // This is irrefutable proof of double-commitment.
}
```
 
**Key property**: The double-commit proof is **publicly verifiable** by any node. It requires no trusted third party, no blockchain, and no connectivity at the time of the fraud. The proof is constructed after the fact and propagates through the mesh via gossip.
 
### 4. Zero-Knowledge Resource Proofs
 
A node can prove resource availability without revealing total reserves:
 
- **Range proof**: "I have at least X units of resource Y" without revealing the actual amount (Bulletproofs over Ristretto)
- **Solvency proof**: "My total commitments do not exceed my available resources" without revealing either number
- **Delivery proof**: "I delivered the committed resource" verified by the beneficiary's countersignature on a Delivery Receipt
 
These proofs prevent a node from over-committing (promising more than it has) without requiring it to broadcast its inventory, which could be a security risk in contested environments.
 
### 5. Reputation Mesh
 
FORGE maintains a decentralized reputation system that replaces the role of credit scores and institutional trust:
 
```
ReputationScore {
  node_id:              NodeID
  commitments_made:     G-Counter CRDT
  commitments_fulfilled: G-Counter CRDT
  commitments_breached:  G-Counter CRDT
  double_commits:        G-Counter CRDT (weighted heavily)
  total_value_exchanged: G-Counter CRDT
  vouches:               OR-Set CRDT (other nodes that vouch for this node)
  
  // Computed locally by each querying node:
  score = (fulfilled / made) * log(total_value) * vouch_weight - (breached * 10) - (double_commits * 100)
}
```
 
Reputation propagates through the mesh via CRDT sync. A node with a history of fulfilled commitments can transact with strangers. A node with a double-commit on record is effectively blacklisted by the math.
 
### 6. Mesh Reconciliation
 
When disconnected nodes reconnect, FORGE runs a reconciliation protocol:
 
1. **Chain sync**: Bilateral receipt chains are exchanged between nodes that share a counterparty
2. **Fraud scan**: All bonds from the same issuer are checked for nonce collisions (double-commits)
3. **Reputation update**: CRDT-based reputation scores are merged
4. **Delivery verification**: Outstanding commitments are checked against delivery receipts
5. **Dispute resolution**: Unresolved commitments past their expiration are marked as breaches
 
Reconciliation is **idempotent** (safe to run multiple times) and **commutative** (order doesn't matter) because all state is CRDT-based.
 
---
 
## Architecture
 
```
+------------------------------------------------------------------+
|                         FORGE NODE                                |
|                                                                   |
|  +------------------+  +------------------+  +-----------------+ |
|  |  Resource        |  |  Commitment      |  |  Reputation     | |
|  |  Registry        |  |  Engine          |  |  Mesh           | |
|  |                  |  |                  |  |                 | |
|  |  Local inventory |  |  Bond creation   |  |  CRDT-based     | |
|  |  ZK range proofs |  |  Receipt chains  |  |  score tracking | |
|  |  Delivery tracking|  |  Nonce generation|  |  Vouch system   | |
|  +--------+---------+  +--------+---------+  +--------+--------+ |
|           |                      |                     |          |
|  +--------v----------------------v---------------------v--------+ |
|  |                    FORGE Core Engine                          | |
|  |                                                               | |
|  |  Bond validation | Chain verification | Fraud detection       | |
|  |  ZKP generation  | ZKP verification   | Reconciliation        | |
|  +---------------------------+-------------------------------+---+ |
|                              |                               |    |
|  +---------------------------v---+  +------------------------v--+ |
|  |       Storage Layer           |  |     Transport Layer       | |
|  |                               |  |                           | |
|  |  Receipt chain DB (SQLite)    |  |  LoRa (Meshtastic)       | |
|  |  Reputation CRDT store       |  |  MANET (802.11s)          | |
|  |  Resource inventory           |  |  Bluetooth (direct)       | |
|  |  Bond index                   |  |  Sneakernet (USB/SD)      | |
|  +-------------------------------+  +---------------------------+ |
+------------------------------------------------------------------+
```
 
---
 
## Comparison
 
| Property | Bitcoin / Ethereum | Lightning Network | CBDC (typical) | Hawala | **FORGE** |
|---|---|---|---|---|---|
| Works fully offline | No | Setup online | Usually no | Yes | **Yes** |
| Global consensus required | Yes (PoW/PoS) | Channels | Varies | No | **No** |
| Trusted hardware required | No | No | Usually | No | **No** |
| Double-spend prevention | Global ledger | Channel state | Central bank | Honor system | **Cryptographic nonce collision** |
| Fraud is publicly provable | On-chain | On-chain (breach) | Audit trail | No | **Yes (offline-constructible)** |
| Latency | Minutes to hours | Seconds | Seconds | Instant | **Instant** |
| Works on mesh networks | No | No | No | Yes | **Yes** |
| Trades physical resources | Via tokenization | Via tokenization | Via tokenization | Yes (informal) | **Yes (native ontology)** |
| Resource-type aware | No (fungible tokens) | No | No | Informal | **Yes (typed commitments)** |
 
---
 
## Resource Ontology
 
FORGE defines a hierarchical resource type system for standardized commitments:
 
```
energy:
  energy:electric:kwh
  energy:diesel:gallon
  energy:gasoline:gallon
  energy:propane:gallon
  energy:solar:kwh           (committed generation capacity)
  energy:battery:kwh          (stored energy)
 
water:
  water:potable:gallon
  water:nonpotable:gallon
 
bandwidth:
  bandwidth:data:megabyte
  bandwidth:mesh:slot         (time-slot on a shared mesh channel)
  bandwidth:satellite:minute
 
compute:
  compute:cpu:hour
  compute:gpu:hour
  compute:storage:gigabyte
 
supplies:
  supplies:medical:unit       (standardized medical kit units)
  supplies:food:ration        (person-day rations)
  supplies:shelter:unit       (shelter capacity units)
  supplies:tools:item         (specific tool by description)
 
transport:
  transport:cargo:ton_mile
  transport:passenger:seat_mile
  transport:drone:sortie
 
labor:
  labor:general:hour
  labor:skilled:hour          (with skill type qualifier)
  labor:security:hour
 
custom:
  custom:<namespace>:<unit>   (extensible for domain-specific resources)
```
 
Conversion rates between resource types are **locally negotiated** per transaction, not centrally set. FORGE records the agreed rate in the receipt so that reconciliation can track terms of trade across the network.
 
---
 
## Relationship to VEIL and SPECTER
 
FORGE is designed as a standalone protocol but integrates with the BLACKLINK OS ecosystem:
 
| Integration Point | Description |
|---|---|
| **VEIL Node Identity** | FORGE nodes use the same Ed25519 identity and trust hierarchy as VEIL nodes |
| **VEIL Federation Membrane** | Resource availability projections can be shared across alliance boundaries using VEIL's privacy-preserving federation |
| **VEIL Mesh Sync** | Reputation CRDTs synchronize through VEIL's existing mesh sync protocol |
| **SPECTER** | FORGE can commit bandwidth and compute resources for SPECTER observation tasks (e.g., "I'll run RF monitoring on this frequency band for 4 hours in exchange for 10 gallons of fuel") |
| **Standalone** | FORGE operates independently on any mesh network, with or without VEIL/SPECTER |
 
---
 
## Implementation Status
 
> This is a protocol specification, not a working implementation. The following tracks planned development.
 
- [ ] Core data structures (Commitment Bond, Receipt, Reputation Score)
- [ ] Bilateral receipt chain (creation, signing, verification)
- [ ] Nonce-based double-commit detection
- [ ] Zero-knowledge range proofs (Bulletproofs)
- [ ] Solvency proof circuit
- [ ] Reputation CRDT mesh
- [ ] Reconciliation protocol
- [ ] Transport adapters (LoRa, MANET, Bluetooth, Sneakernet)
- [ ] Resource ontology parser
- [ ] CLI reference implementation
- [ ] Mobile SDK (iOS/Android)
- [ ] Integration with VEIL identity layer
 
---
 
## Repository Structure
 
```
forge-protocol/
  README.md           <- You are here
  SPEC.md             <- Full technical specification
  LICENSE             <- Restrictive license (read and cite only)
```
 
---
 
## Legal Notice
 
This specification describes a protocol for resource coordination. Any deployment must comply with applicable laws regarding barter, trade, resource allocation, and emergency management in the relevant jurisdiction. FORGE does not facilitate monetary transactions, currency exchange, or securities trading. It is a coordination protocol for physical resource commitments.
 
---
 
## Prior Art Disclosure
 
This specification is published as of December 2026 to establish prior art. The concepts, algorithms, data structures, and protocol flows described herein are original work by Kuester-Kamara Investment LLC.
 
**Key novel claims:**
- Nonce-based offline double-commit detection without trusted hardware or global consensus
- Chained bilateral receipts as a replacement for distributed ledgers in disconnected environments
- Zero-knowledge resource availability proofs for contested-environment operational security
- CRDT-based reputation mesh for decentralized trust without connectivity
- Typed resource ontology with locally negotiated conversion rates
 
---
 
## License
 
Copyright (c) 2026 Kuester-Kamara Investment LLC. All rights reserved.
 
This specification is provided under a restrictive license. See [LICENSE](LICENSE) for details. Implementation requires written permission from the copyright holder.
 
