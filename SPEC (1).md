# FORGE Protocol Technical Specification

**Version**: 0.1.0-draft
**Date**: December 2026
**Author**: Cullen Kuester, Kuester-Kamara Investment LLC
**Status**: Initial specification

---

## 1. Introduction

### 1.1 Purpose

FORGE (Federated Offline Resource Governance Engine) is a protocol for cryptographically guaranteed bilateral resource exchange in disconnected environments. It enables two or more parties to commit, exchange, and verify delivery of physical and digital resources without internet connectivity, centralized authority, global consensus, or trusted hardware.

### 1.2 Scope

This specification defines:

- The Commitment Bond format and lifecycle
- The Chained Bilateral Receipt (CBR) structure and verification
- The nonce-based double-commit prevention mechanism
- Zero-knowledge proof circuits for resource availability and solvency
- The Reputation Mesh (CRDT-based decentralized trust)
- The Reconciliation Protocol for post-reconnection fraud detection
- The Resource Ontology type system
- Transport layer adapters for mesh and sneakernet environments
- Security considerations and threat model

### 1.3 Terminology

| Term | Definition |
|---|---|
| **Node** | Any FORGE participant: a person, device, organization, or autonomous agent identified by an Ed25519 key pair. |
| **Resource** | Any exchangeable asset: physical (fuel, water, supplies), digital (bandwidth, compute, storage), or labor (hours of work). |
| **Commitment Bond** | A signed cryptographic instrument where a node locks a specific resource quantity for a specific counterparty. |
| **Receipt** | A bilateral record of a commitment, delivery, or other state change, signed by both parties. |
| **Receipt Chain** | A hash-linked sequence of receipts between two specific nodes, forming a tamper-evident bilateral history. |
| **Double-Commit** | The fraudulent act of committing the same resource to two different counterparties. |
| **Double-Commit Proof** | A publicly verifiable cryptographic proof that a node has double-committed, constructed from two bonds with matching nonces. |
| **Breach** | Failure to deliver a committed resource within the agreed delivery window. |
| **Reconciliation** | The process of syncing bilateral receipt chains and detecting fraud when disconnected nodes reconnect. |
| **Reputation Score** | A CRDT-based metric computed from a node's history of commitments, deliveries, and breaches. |

### 1.4 Design Principles

1. **Offline-first.** Every operation (commit, accept, deliver, verify, detect fraud) works with zero connectivity. Network is used only for reconciliation and reputation propagation.
2. **Bilateral, not global.** State lives between pairs of nodes, not on a global ledger. No transaction requires consensus from anyone other than the two parties involved.
3. **Fraud is provable, not preventable.** FORGE cannot stop a bad actor from double-committing in real-time (no system can without connectivity). Instead, it guarantees that fraud produces irrefutable cryptographic evidence that propagates automatically.
4. **Resource-native.** FORGE deals in typed physical and digital resources, not abstract tokens. The protocol understands that 20 gallons of diesel is not the same as 20 gallons of water.
5. **Sovereignty-preserving.** No node is required to reveal its total inventory, its other commitments, or its strategic reserves. All disclosures are voluntary and can be done in zero knowledge.

---

## 2. Cryptographic Primitives

### 2.1 Algorithms

| Function | Algorithm | Notes |
|---|---|---|
| Node identity | Ed25519 | Same as VEIL; 256-bit keys |
| Signatures | Ed25519 | Over receipt and bond payloads |
| Key agreement | X25519 | For encrypted bilateral channels |
| Symmetric encryption | XChaCha20-Poly1305 | Receipt chain encryption at rest |
| Hashing | BLAKE3 | Receipt chain hashing, nonce derivation |
| HMAC | HMAC-BLAKE3 | Nonce generation from resource identity |
| Zero-knowledge proofs | Bulletproofs (Ristretto) | Range proofs, solvency proofs |
| Key derivation | Argon2id | From passphrases for local storage encryption |

### 2.2 Node Identity

A FORGE node is identified by an Ed25519 key pair:

```
KeyPair {
  secret_key:    bytes[32]  (Ed25519 secret key, never transmitted)
  public_key:    bytes[32]  (Ed25519 public key = NodeID)
}
```

When operating within the BLACKLINK OS ecosystem, FORGE reuses the VEIL node identity. In standalone mode, FORGE generates its own key pair.

### 2.3 Nonce Derivation Key

Each node derives a persistent **nonce key** from its secret key:

```
nonce_key = BLAKE3(secret_key || "FORGE-NONCE-DERIVATION-v1")
```

This key is used to deterministically generate commitment nonces. It is never transmitted. If the secret key is compromised, the nonce key is also compromised, but this only allows detection of the compromise (by constructing nonce predictions), not exploitation.

---

## 3. Resource Ontology

### 3.1 Resource Type Identifier

Resources are identified by a hierarchical type string:

```
resource_type = category ":" subcategory ":" unit

Examples:
  "energy:diesel:gallon"
  "water:potable:gallon"
  "bandwidth:data:megabyte"
  "compute:cpu:hour"
  "supplies:medical:unit"
  "labor:skilled:hour"
  "custom:ammo:round_556"
```

### 3.2 Resource Descriptor

A complete description of a resource commitment:

```
ResourceDescriptor {
  type:            string        (resource type identifier)
  quantity:        float64       (amount in the type's unit)
  quality:         string        (optional free-text quality descriptor)
  quality_hash:    bytes[32]     (BLAKE3 hash of quality attestation document, optional)
  location: {                    (optional: where the resource is or will be delivered)
    description:   string        (human-readable location)
    coordinates:   (float64, float64)  (lat, lon, optional)
  }
  perishable:      bool          (does this resource degrade over time?)
  expiration:      uint64        (if perishable: UTC timestamp when resource expires)
}
```

### 3.3 Resource Identity

For double-commit detection, each resource unit needs a stable identity. FORGE uses a **Resource Identity** derived from observable properties:

```
resource_id = BLAKE3(
  resource_type ||
  location_description ||
  serial_number_or_description ||    (e.g., "the red 55-gallon drum in building C")
  node_id                            (the owner)
)
```

The `resource_id` does not need to be globally unique. It needs to be **locally consistent**: the same physical resource must produce the same `resource_id` when committed by the same node. This is achieved by including enough descriptive information to uniquely identify the resource within the node's inventory.

### 3.4 Conversion Rates

FORGE does not set prices or exchange rates. When two nodes agree to a bilateral exchange (e.g., 20 gallons of diesel for 100 kWh of electricity), the agreed rate is recorded in the receipt:

```
ConversionRate {
  offered:         ResourceDescriptor
  requested:       ResourceDescriptor
  rate:            float64       (units of requested per unit of offered)
  negotiated_at:   uint64        (UTC timestamp)
}
```

Over time, the network of recorded conversion rates across many bilateral transactions creates an emergent price discovery mechanism, without any central price-setting authority.

---

## 4. Commitment Bonds

### 4.1 Bond Structure

```
CommitmentBond {
  // Identity
  bond_id:            UUID v7 (time-ordered)
  version:            uint8 (protocol version, currently 1)

  // Parties
  issuer:             NodeID (Ed25519 public key of the committing party)
  beneficiary:        NodeID (Ed25519 public key of the receiving party)

  // Resource committed
  resource:           ResourceDescriptor

  // Terms
  terms: {
    exchange_for:     ResourceDescriptor (what the issuer wants in return, optional for gifts/grants)
    conversion_rate:  ConversionRate (if exchange, the agreed rate)
    delivery_window: {
      start:          uint64 (UTC timestamp, earliest delivery)
      end:            uint64 (UTC timestamp, latest delivery before breach)
    }
    conditions:       [string] (optional human-readable conditions)
  }

  // Double-commit prevention
  nonce:              bytes[32] (deterministically derived, see Section 5)
  epoch_day:          uint32 (days since Unix epoch, used in nonce derivation)

  // Reputation stake
  reputation_stake:   float32 (reputation points the issuer risks on this commitment)

  // Signatures
  issuer_signature:   bytes[64] (Ed25519 signature by issuer over all above fields)
  
  // Acceptance (filled by beneficiary)
  accepted:           bool
  beneficiary_signature: bytes[64] (Ed25519 signature by beneficiary, confirming acceptance)
  accepted_at:        uint64 (UTC timestamp of acceptance)
}
```

### 4.2 Bond Lifecycle

```
State Machine:

  [DRAFT] -> [ISSUED] -> [ACCEPTED] -> [DELIVERING] -> [FULFILLED]
                |             |              |
                v             v              v
           [WITHDRAWN]   [REJECTED]      [BREACHED]
                                             |
                                             v
                                        [DISPUTED]

Transitions:
  DRAFT -> ISSUED:       Issuer signs the bond
  ISSUED -> ACCEPTED:    Beneficiary countersigns
  ISSUED -> WITHDRAWN:   Issuer withdraws before acceptance (no penalty)
  ISSUED -> REJECTED:    Beneficiary explicitly rejects
  ACCEPTED -> DELIVERING: Delivery window opens
  DELIVERING -> FULFILLED: Beneficiary signs a Delivery Receipt
  DELIVERING -> BREACHED:  Delivery window expires without Delivery Receipt
  BREACHED -> DISPUTED:   Issuer contests the breach (requires evidence)
```

### 4.3 Bond Serialization

Bonds are serialized using CBOR (Concise Binary Object Representation, RFC 8949) for compact representation over constrained links:

```
Wire format:
  Magic bytes:    0x464F5247 ("FORG")
  Version:        uint8
  Message type:   uint8 (0x01 = Bond, 0x02 = Receipt, 0x03 = Proof, ...)
  Payload length: uint32
  CBOR payload:   bytes[payload_length]
  CRC32:          uint32
```

Typical bond size: 256-512 bytes (CBOR-encoded, unencrypted).

---

## 5. Double-Commit Prevention

### 5.1 Nonce Generation

The nonce is the core mechanism for detecting double-commits. It is derived deterministically from the resource being committed:

```
nonce = HMAC-BLAKE3(
  key:  nonce_key,                    (derived from node's secret key, see Section 2.3)
  data: resource_id ||               (identity of the specific resource)
         resource_type ||             (type string)
         quantity_bytes ||            (float64 as big-endian bytes)
         epoch_day_bytes              (uint32 as big-endian bytes)
)

Output: bytes[32]
```

### 5.2 Why This Works

**Key insight**: The nonce is a deterministic function of (node identity, resource identity, quantity, day). If the same node commits the same resource on the same day to two different beneficiaries, both bonds will contain the **identical nonce** because all inputs to the HMAC are the same.

**What the nonce does NOT reveal**: Because HMAC-BLAKE3 is a pseudorandom function, the nonce reveals nothing about the node's secret key, the resource identity, or the quantity. An observer who sees the nonce cannot determine what resource it corresponds to.

**What the nonce DOES reveal**: When two bonds from the same issuer share the same nonce but name different beneficiaries, it is proof that the issuer committed the same resource twice.

### 5.3 Double-Commit Proof Construction

```
DoubleCommitProof {
  // The two conflicting bonds
  bond_a:           CommitmentBond (complete, with both signatures)
  bond_b:           CommitmentBond (complete, with both signatures)

  // Verification steps (any verifier can check):
  // 1. bond_a.issuer == bond_b.issuer                    (same issuer)
  // 2. bond_a.nonce == bond_b.nonce                      (same nonce)
  // 3. bond_a.beneficiary != bond_b.beneficiary           (different beneficiaries)
  // 4. bond_a.issuer_signature is valid                   (issuer really signed bond_a)
  // 5. bond_b.issuer_signature is valid                   (issuer really signed bond_b)
  // 6. bond_a.beneficiary_signature is valid              (beneficiary really accepted)
  // 7. bond_b.beneficiary_signature is valid              (beneficiary really accepted)

  // If all 7 checks pass, the proof is irrefutable.

  constructed_by:   NodeID (who found and assembled the proof)
  constructed_at:   uint64 (UTC timestamp)
  proof_signature:  bytes[64] (signature of constructor over the proof)
}
```

### 5.4 Proof Propagation

Double-Commit Proofs propagate through the mesh via gossip:

1. Constructor broadcasts the proof to all connected nodes
2. Each receiving node verifies the proof independently (all 7 checks)
3. Verified proofs are stored and re-broadcast to peers
4. Each node updates the issuer's reputation score locally (double_commits counter incremented)
5. Propagation uses the same CRDT sync mechanism as reputation (see Section 7)

**Proof size**: Two complete bonds (~512 bytes each) plus metadata = approximately 1.1 KB. Small enough for a single LoRa transmission.

### 5.5 Limitations and Mitigations

**Partial-quantity commits**: A node with 50 gallons could commit 30 to Alice and 30 to Bob (total 60, exceeding supply). The nonces would differ because the quantities differ. FORGE mitigates this through **solvency proofs** (Section 6.2): a node can optionally prove that its total commitments do not exceed its total inventory, in zero knowledge.

**Cross-day commits**: The nonce includes `epoch_day`, so committing the same resource on Monday and Tuesday produces different nonces. This is by design: the resource might have been replenished. For multi-day commitments, the bond's delivery window spans the full period, and the nonce uses the bond creation day.

**Nonce key compromise**: If a node's secret key is compromised, an attacker can predict future nonces. However, this does not help the attacker: they still cannot forge the node's Ed25519 signature on a bond. The compromised nonce key only allows the attacker to link future bonds to their resource identities, which is an intelligence risk but not a fraud vector.

---

## 6. Zero-Knowledge Proofs

### 6.1 Range Proof (Resource Availability)

A node proves it has at least Q units of resource R without revealing the actual amount.

**Circuit**: `forge:circuit:range:v1`

```
Public Inputs:
  resource_type:     string (the resource type being claimed)
  minimum_quantity:  float64 (Q: the claimed minimum)
  node_id:           NodeID
  timestamp:         uint64

Private Inputs:
  actual_quantity:   float64 (the node's true inventory of this resource)
  inventory_nonce:   bytes[32] (randomness for hiding)

Constraints:
  C1: actual_quantity >= minimum_quantity
  C2: actual_quantity >= 0 (sanity: no negative inventory)
  C3: Hash commitment to actual_quantity matches a previously published commitment
      (prevents the node from claiming different quantities to different verifiers)
```

**Implementation**: Bulletproofs over Ristretto (no trusted setup, logarithmic proof size).

**Proof size**: ~700 bytes for a single range proof.

**Use case**: Before accepting a large commitment, a beneficiary may request a range proof that the issuer actually has the resources.

### 6.2 Solvency Proof

A node proves that its total outstanding commitments do not exceed its total inventory for a given resource type. This is the defense against partial-quantity double-commits (Section 5.5).

**Circuit**: `forge:circuit:solvency:v1`

```
Public Inputs:
  resource_type:       string
  node_id:             NodeID
  num_active_bonds:    uint32 (number of outstanding commitment bonds)
  timestamp:           uint64

Private Inputs:
  total_inventory:     float64
  active_commitments:  [float64] (quantities from each active bond)
  bond_hashes:         [bytes[32]] (hashes of each active bond, for linkage)

Constraints:
  C1: sum(active_commitments) <= total_inventory
  C2: len(active_commitments) == num_active_bonds
  C3: each bond_hash corresponds to a valid, active CommitmentBond signed by this node
  C4: total_inventory >= 0
```

**Proof size**: ~1.2 KB (scales logarithmically with number of active bonds).

**Voluntary**: Solvency proofs are optional. A node that refuses to provide one may still transact, but counterparties may demand higher reputation stakes or refuse the transaction.

### 6.3 Delivery Proof

When a resource is physically delivered, the beneficiary signs a **Delivery Receipt**:

```
DeliveryReceipt {
  bond_id:           UUID (the bond being fulfilled)
  delivered_quantity: float64
  delivered_quality:  string (optional quality assessment)
  partial:           bool (true if this is a partial delivery)
  
  // Verification
  beneficiary_id:    NodeID
  beneficiary_sig:   bytes[64] (Ed25519 signature confirming delivery)
  delivered_at:      uint64 (UTC timestamp)
  
  // Location proof (optional)
  delivery_location: (float64, float64) (GPS coordinates)
  location_proof:    ZKProof (optional: proves delivery occurred within
                     a specified radius of the agreed location without
                     revealing exact coordinates)
}
```

The Delivery Receipt becomes the next entry in the bilateral receipt chain, cryptographically linking it to the original bond.

---

## 7. Reputation Mesh

### 7.1 Reputation Data Structure

Each node maintains a local reputation database tracking every node it has interacted with or received reputation data about:

```
ReputationRecord {
  node_id:                NodeID
  
  // Counters (G-Counter CRDTs - monotonically increasing)
  bonds_issued:           G-Counter
  bonds_fulfilled:        G-Counter
  bonds_breached:         G-Counter
  bonds_rejected:         G-Counter (bonds this node rejected from others)
  double_commits:         G-Counter
  total_value_offered:    G-Counter (sum of committed resource values, normalized)
  total_value_delivered:  G-Counter
  
  // Vouches (OR-Set CRDT)
  vouched_by:             OR-Set<NodeID> (nodes that vouch for this node)
  vouches_for:            OR-Set<NodeID> (nodes this node vouches for)
  
  // Timestamps (LWW-Register)
  first_seen:             LWW-Register<uint64>
  last_active:            LWW-Register<uint64>
  
  // Breach evidence (OR-Set CRDT)
  breach_proofs:          OR-Set<ProofHash>
  double_commit_proofs:   OR-Set<ProofHash>
}
```

### 7.2 Score Computation

Reputation scores are **computed locally** by each querying node, not stored as a single number. This prevents score manipulation:

```
function compute_reputation(record: ReputationRecord, perspective: NodeID) -> float64 {
  // Base reliability score (0.0 to 1.0)
  if record.bonds_issued.value() == 0:
    base = 0.5  // Unknown node: neutral
  else:
    base = record.bonds_fulfilled.value() / record.bonds_issued.value()
  
  // Volume weight (logarithmic: a node that has traded 1000 units is more
  // trusted than one that traded 10, but not 100x more)
  volume = log2(1 + record.total_value_delivered.value())
  
  // Vouch weight (how many trusted nodes vouch for this node)
  // "Trusted" = nodes the querying node has successfully transacted with
  direct_vouches = count(record.vouched_by intersect my_trusted_nodes)
  vouch_weight = 1.0 + (0.1 * direct_vouches)  // Each trusted vouch adds 10%
  
  // Penalties
  breach_penalty = record.bonds_breached.value() * 10.0
  double_commit_penalty = record.double_commits.value() * 100.0
  
  // Final score
  score = (base * volume * vouch_weight) - breach_penalty - double_commit_penalty
  
  return max(score, -1000.0)  // Floor at -1000
}
```

### 7.3 Reputation Synchronization

Reputation records synchronize through CRDT merge operations:

- **G-Counters**: Merged by taking the maximum of each node's contribution
- **OR-Sets**: Merged by set union (adds propagate, removes propagate)
- **LWW-Registers**: Merged by taking the value with the latest timestamp

Synchronization happens during:
1. **Mesh sync**: When two nodes communicate, they exchange reputation CRDTs for all known nodes
2. **Reconciliation**: Full reputation database merge during the reconciliation protocol
3. **Gossip**: Reputation updates piggyback on other mesh traffic

### 7.4 Vouch System

A node can **vouch** for another node, staking a portion of its own reputation:

```
Vouch {
  voucher:          NodeID
  subject:          NodeID
  stake:            float32 (percentage of voucher's reputation at risk)
  scope:            string (optional: resource type this vouch covers)
  expires:          uint64 (UTC timestamp)
  voucher_sig:      bytes[64]
}
```

If the vouched-for node commits fraud (double-commit or breach), the voucher's reputation is also penalized by the staked percentage. This creates skin-in-the-game for the vouch system: nodes only vouch for entities they genuinely trust.

---

## 8. Chained Bilateral Receipts

### 8.1 Receipt Structure

```
Receipt {
  receipt_id:         UUID v7
  chain_id:           bytes[32] (BLAKE3 hash of sorted(node_a_id, node_b_id))
  sequence:           uint64 (position in this bilateral chain, starting at 0)
  previous_hash:      bytes[32] (BLAKE3 hash of the previous receipt, or zeros for genesis)
  
  // Content (one of):
  content: {
    type:             enum { bond_issued, bond_accepted, bond_withdrawn, bond_rejected,
                             delivery, partial_delivery, breach_declared, dispute_opened,
                             dispute_resolved, vouch, vouch_revoked, conversion_rate_agreed }
    payload:          CBOR-encoded content (the bond, delivery receipt, etc.)
  }
  
  // Signatures (both parties sign every receipt)
  party_a: {
    node_id:          NodeID
    signature:        bytes[64]
    signed_at:        uint64
  }
  party_b: {
    node_id:          NodeID
    signature:        bytes[64]
    signed_at:        uint64
  }
  
  // Chain integrity
  receipt_hash:       bytes[32] (BLAKE3 hash of all above fields)
}
```

### 8.2 Chain Initialization

When two nodes transact for the first time, they create a **genesis receipt**:

```
Genesis Receipt:
  sequence:        0
  previous_hash:   bytes[32] of zeros
  content.type:    "chain_genesis"
  content.payload: {
    party_a:       NodeID
    party_b:       NodeID
    created_at:    uint64
    protocol_version: "FORGE-0.1.0"
  }
```

Both parties sign the genesis receipt. All subsequent receipts in this bilateral chain reference the genesis through the hash chain.

### 8.3 Chain Verification

Any party (including third parties) can verify a bilateral receipt chain:

```
function verify_chain(receipts: [Receipt]) -> bool {
  // Check sequence continuity
  for i in 0..receipts.len():
    assert receipts[i].sequence == i
  
  // Check hash chain integrity
  assert receipts[0].previous_hash == bytes[32](0)
  for i in 1..receipts.len():
    assert receipts[i].previous_hash == receipts[i-1].receipt_hash
  
  // Check signatures
  for receipt in receipts:
    assert verify_ed25519(receipt.party_a.signature, receipt, receipt.party_a.node_id)
    assert verify_ed25519(receipt.party_b.signature, receipt, receipt.party_b.node_id)
  
  // Check chain_id consistency
  expected_chain_id = BLAKE3(sorted(receipts[0].party_a.node_id, receipts[0].party_b.node_id))
  for receipt in receipts:
    assert receipt.chain_id == expected_chain_id
  
  return true
}
```

### 8.4 Chain Forking Prevention

A malicious node might attempt to present different versions of its receipt chain to different parties (a chain fork). FORGE prevents this:

1. **Both parties hold the full chain**: Either party can present their copy to a third party
2. **Receipts are dual-signed**: A node cannot create a valid receipt without its counterparty's signature
3. **Fork detection during reconciliation**: If two versions of the same chain (same chain_id, diverging at some sequence number) are discovered, this constitutes fraud equivalent to a double-commit, with both chain versions serving as the proof

---

## 9. Reconciliation Protocol

### 9.1 Overview

When disconnected nodes reconnect (directly or through intermediaries), the reconciliation protocol synchronizes state and detects fraud. Reconciliation is designed to be:

- **Idempotent**: Running it twice produces the same result
- **Commutative**: Order of reconciliation between nodes doesn't matter
- **Partition-tolerant**: Partial reconciliation (only some nodes available) is still useful

### 9.2 Protocol Flow

```
Phase 1: CHAIN_MANIFEST
  Each node broadcasts a manifest of its bilateral receipt chains:
  {
    chain_id:        bytes[32]
    latest_sequence: uint64
    latest_hash:     bytes[32]
    counterparty:    NodeID
  }
  Purpose: Identify which chains need synchronization.

Phase 2: CHAIN_SYNC
  For each chain where two nodes disagree on latest_sequence or latest_hash:
  - The node with fewer receipts requests the missing ones
  - The node with more receipts sends them
  - Both nodes verify the extended chain
  - If hash chains diverge (fork detected): construct a ChainForkProof

Phase 3: BOND_SCAN
  Each node examines all bonds it has received from all counterparties:
  - Group bonds by issuer
  - Within each issuer group, check for nonce collisions
  - If collision found: construct a DoubleCommitProof

Phase 4: REPUTATION_MERGE
  Exchange and merge reputation CRDTs:
  - G-Counters: max merge
  - OR-Sets: union merge
  - LWW-Registers: latest-timestamp-wins
  Incorporate any new DoubleCommitProofs or BreachProofs into reputation.

Phase 5: DELIVERY_AUDIT
  For each accepted bond past its delivery window:
  - If a matching DeliveryReceipt exists in the chain: bond is FULFILLED
  - If no DeliveryReceipt and window has expired: bond is BREACHED
  - Construct BreachProof for breached bonds
  - Update reputation counters

Phase 6: ACK
  Both nodes confirm reconciliation complete.
  Exchange reconciliation receipts (a special receipt type in both bilateral chains).
```

### 9.3 Bandwidth Budget

| Phase | Message Size | Notes |
|---|---|---|
| CHAIN_MANIFEST | ~64 bytes per chain | Typically 5-50 chains per node |
| CHAIN_SYNC | ~256-512 bytes per missing receipt | Variable |
| BOND_SCAN | No transmission | Local computation |
| REPUTATION_MERGE | ~128 bytes per known node | Compressed CRDTs |
| DELIVERY_AUDIT | No transmission | Local computation |
| ACK | ~128 bytes | Fixed |

Total reconciliation between two nodes with 10 chains and 50 known nodes: approximately 10-20 KB. Feasible over LoRa in under a minute.

### 9.4 Partial Reconciliation

If reconciliation is interrupted (connectivity lost mid-protocol), the state is consistent because:

- Chain sync is append-only: partially synced chains are valid prefixes
- CRDT merges are idempotent: re-merging already-merged data has no effect
- Proofs are self-contained: a partially propagated proof is still valid

The protocol resumes from where it left off on the next connection.

---

## 10. Transport Layer

### 10.1 Transport Adapters

FORGE communicates through pluggable transport adapters:

| Transport | Throughput | Range | Use Case |
|---|---|---|---|
| LoRa (Meshtastic) | ~5 KB/s | 1-15 km | Primary mesh transport for rural/disaster scenarios |
| MANET (802.11s) | ~1 MB/s | 50-200m | High-bandwidth local mesh |
| Bluetooth LE | ~125 KB/s | 10-30m | Direct bilateral exchange (face-to-face) |
| NFC | ~424 KB/s | <10cm | Tap-to-trade (phone-to-phone) |
| Sneakernet (USB/SD) | N/A | N/A | Physical media transport for air-gapped environments |
| Starlink | ~25 MB/s | Satellite | Long-haul reconciliation when available |

### 10.2 Sneakernet Protocol

For fully air-gapped environments, FORGE supports physical media transport:

```
Sneakernet Package (written to USB drive or SD card):

Directory structure:
  /FORGE/
    manifest.cbor          (package metadata: source node, timestamp, contents)
    chains/
      {chain_id}.cbor      (bilateral receipt chain segments)
    bonds/
      {bond_id}.cbor       (commitment bonds for delivery)
    proofs/
      {proof_id}.cbor      (double-commit proofs, breach proofs)
    reputation/
      crdt_snapshot.cbor   (full CRDT state for merge)
    signature.ed25519       (Ed25519 signature over manifest hash)
```

The receiving node verifies the package signature, merges the contents, and optionally writes a response package to the same media.

### 10.3 Message Prioritization

When bandwidth is constrained, FORGE prioritizes messages:

| Priority | Message Type | Rationale |
|---|---|---|
| 1 (highest) | DoubleCommitProof | Fraud alerts must propagate immediately |
| 2 | BreachProof | Breach evidence is time-sensitive |
| 3 | CommitmentBond (active) | Active commitments are operationally urgent |
| 4 | DeliveryReceipt | Fulfillment confirmation |
| 5 | Reputation CRDT sync | Important but not urgent |
| 6 | Chain sync (historical) | Catch-up can wait |

---

## 11. Security Considerations

### 11.1 Threat Model

FORGE is designed to be secure against:

| Threat | Mitigation |
|---|---|
| **Double-commit** | Deterministic nonces produce collision on duplicate commits; DoubleCommitProof is irrefutable |
| **Bond forgery** | Ed25519 signatures; forging requires the issuer's private key |
| **Receipt chain tampering** | BLAKE3 hash chain; altering any receipt breaks all subsequent hashes |
| **Chain forking** | Dual-signed receipts; forks detectable during reconciliation |
| **Reputation manipulation** | G-Counter CRDTs are monotonically increasing; reputation can only go down from fraud, never be reset |
| **Sybil attack** | Vouch system with reputation staking; creating many identities doesn't create reputation |
| **Inventory lying** | Optional ZK range and solvency proofs; refusing to prove may reduce willingness to transact |
| **Replay attack** | UUID v7 bond IDs are time-ordered; each receipt has a unique sequence number in its chain |
| **Man-in-the-middle** | X25519 key agreement for encrypted bilateral channels; node identities verified by Ed25519 public keys |

### 11.2 What FORGE Cannot Prevent

- **Physical non-delivery**: FORGE provides cryptographic proof of commitments and digital delivery receipts, but cannot verify that physical goods actually changed hands. It relies on the beneficiary honestly signing (or not signing) the Delivery Receipt. A colluding pair could fake a delivery.
- **Real-time fraud prevention**: In a fully disconnected environment, a node can double-commit to two different counterparties before either can check with the other. FORGE guarantees detection, not prevention.
- **Key compromise**: If a node's secret key is stolen, the attacker can issue bonds and sign receipts as that node. Standard key management practices (hardware security modules, key rotation) mitigate this.
- **Coercion**: A node can be physically forced to sign bonds or delivery receipts. FORGE does not address coercion resistance (a problem shared with all bilateral systems).

### 11.3 Privacy Considerations

| Data | Visible to Counterparty | Visible to Network |
|---|---|---|
| Resource committed | Yes (in the bond) | Only if chain is shared |
| Total inventory | No (unless ZK proof requested) | No |
| Other commitments | No (unless solvency proof requested) | No |
| Node identity | Yes | Yes (public key) |
| Transaction history | Between the two parties only | Only during reconciliation |
| Reputation score | Computed locally by each querying node | CRDT counters propagate |
| Geographic location | Optional (in ResourceDescriptor) | Optional |

### 11.4 Data Retention

| Data Type | Default Retention | Notes |
|---|---|---|
| Active bonds | Until fulfilled or breached + 90 days | Needed for dispute resolution |
| Fulfilled receipt chains | 1 year | Historical record |
| Reputation CRDTs | Indefinite | Counters only grow; no raw data |
| Double-commit proofs | Indefinite | Permanent fraud record |
| Breach proofs | 2 years | Statute of limitations analog |
| Conversion rates | 1 year | Economic history |

---

## 12. Integration Points

### 12.1 VEIL Protocol Integration

When running within the BLACKLINK OS ecosystem:

| FORGE Component | VEIL Equivalent | Integration |
|---|---|---|
| Node identity (Ed25519) | VEIL NodeID | Shared key pair; single identity across both protocols |
| Bilateral channels (X25519) | VEIL encrypted links | Shared key agreement; FORGE messages ride VEIL transport |
| Reputation CRDTs | VEIL CRDT sync | FORGE reputation merges during VEIL mesh sync passes |
| Resource ontology | VEIL Sovereign Ontology Engine | Resource types registered as VEIL entity classes |
| Commitment bonds | VEIL entities | Bonds are VEIL entities with federation policies controlling cross-alliance visibility |

### 12.2 SPECTER Integration

| Use Case | Description |
|---|---|
| **Bandwidth trading** | Nodes commit mesh bandwidth slots for SPECTER observation data relay via FORGE bonds |
| **Sensor tasking** | A node commits compute resources for RF monitoring on a specific frequency band for a specified duration |
| **Data exchange** | Located emitter records and PoL data can be exchanged as FORGE resources between allied nodes |

### 12.3 Standalone Operation

FORGE operates without VEIL or SPECTER by:
- Generating its own Ed25519 key pairs
- Running its own CRDT sync over direct transport adapters
- Using its own resource ontology without VEIL entity class registration

---

## 13. Reference Implementation Notes

### 13.1 Target Platforms

| Platform | Runtime | Storage |
|---|---|---|
| Raspberry Pi 5 | Rust (native) | SQLite |
| Android | Rust (via JNI) + Kotlin UI | SQLite |
| iOS | Rust (via FFI) + Swift UI | SQLite |
| Desktop (Linux/macOS/Windows) | Rust (native) | SQLite |
| Embedded (ESP32) | Rust (no_std) | Flash |

### 13.2 Rust Dependencies

| Crate | Purpose |
|---|---|
| `ed25519-dalek` | Ed25519 signatures |
| `x25519-dalek` | X25519 key agreement |
| `chacha20poly1305` | XChaCha20-Poly1305 encryption |
| `blake3` | Hashing and HMAC |
| `bulletproofs` | Zero-knowledge range and solvency proofs |
| `curve25519-dalek` | Ristretto group for Bulletproofs |
| `ciborium` | CBOR serialization |
| `rusqlite` | SQLite storage |
| `uuid` | UUID v7 generation |
| `argon2` | Key derivation for local storage encryption |

### 13.3 Storage Schema

```sql
CREATE TABLE receipt_chains (
  chain_id BLOB PRIMARY KEY,
  party_a BLOB NOT NULL,
  party_b BLOB NOT NULL,
  created_at INTEGER NOT NULL
);

CREATE TABLE receipts (
  receipt_id BLOB PRIMARY KEY,
  chain_id BLOB NOT NULL REFERENCES receipt_chains(chain_id),
  sequence INTEGER NOT NULL,
  previous_hash BLOB NOT NULL,
  content_type TEXT NOT NULL,
  content_payload BLOB NOT NULL,
  party_a_sig BLOB NOT NULL,
  party_b_sig BLOB NOT NULL,
  receipt_hash BLOB NOT NULL,
  created_at INTEGER NOT NULL,
  UNIQUE(chain_id, sequence)
);

CREATE TABLE bonds (
  bond_id BLOB PRIMARY KEY,
  chain_id BLOB NOT NULL,
  receipt_id BLOB REFERENCES receipts(receipt_id),
  issuer BLOB NOT NULL,
  beneficiary BLOB NOT NULL,
  resource_type TEXT NOT NULL,
  quantity REAL NOT NULL,
  nonce BLOB NOT NULL,
  epoch_day INTEGER NOT NULL,
  status TEXT NOT NULL DEFAULT 'issued',
  delivery_window_start INTEGER,
  delivery_window_end INTEGER,
  created_at INTEGER NOT NULL
);

CREATE INDEX idx_bonds_nonce ON bonds(issuer, nonce);
CREATE INDEX idx_bonds_status ON bonds(status);

CREATE TABLE reputation (
  node_id BLOB PRIMARY KEY,
  bonds_issued_crdt BLOB NOT NULL,
  bonds_fulfilled_crdt BLOB NOT NULL,
  bonds_breached_crdt BLOB NOT NULL,
  double_commits_crdt BLOB NOT NULL,
  total_value_crdt BLOB NOT NULL,
  vouched_by_crdt BLOB NOT NULL,
  first_seen INTEGER,
  last_active INTEGER,
  updated_at INTEGER NOT NULL
);

CREATE TABLE proofs (
  proof_id BLOB PRIMARY KEY,
  proof_type TEXT NOT NULL,
  subject_node BLOB NOT NULL,
  proof_data BLOB NOT NULL,
  constructed_by BLOB NOT NULL,
  constructed_at INTEGER NOT NULL
);
```

---

**End of Specification**

Copyright (c) 2026 Kuester-Kamara Investment LLC. All rights reserved.
