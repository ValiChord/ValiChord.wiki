# Architecture

ValiChord is implemented as **four separate Holochain DNAs** — four distinct peer-to-peer networks running simultaneously on each participant's conductor. This separation is not a design preference: it is the privacy and security model.

> Sensitive data is confined to single-agent private DNAs by **structural impossibility** of DHT propagation, not by policy.

---

## Why Holochain?

| Requirement | Blockchain | Holochain |
|---|---|---|
| Sensitive data stays local | ❌ Everything on ledger | ✅ Private DNAs never share data |
| No mining or fees | ❌ Prohibitive cost | ✅ No global consensus |
| GDPR compatible | ❌ Immutable ledger | ✅ Data sovereignty, local storage |
| Public read without running a node | ❌ Requires node | ✅ HTTP Gateway for governance DNA |
| Audit trail of validator behaviour | ❌ Pseudonymous | ✅ Source chains with institutional attribution |

**Core Holochain insight:** Holochain is *agent-centric*, not data-centric. Each participant maintains their own cryptographically signed source chain. Only data explicitly shared enters the distributed hash table (DHT).

---

## The Four DNAs

```
DNA 1: Researcher Repository   → Private. Single-agent. No DHT.
DNA 2: Validator Workspace     → Private. Single-agent. No DHT.
DNA 3: Attestation             → Shared DHT. Credentialed membrane.
DNA 4: Governance & Harmony    → Public DHT. HTTP Gateway.
```

Communication between DNAs happens via `call(OtherRole(...))` — same-agent cross-DNA calls that carry the author grant automatically. **Cross-network remote calls are structurally impossible**: Alice's Attestation DNA cannot call Bob's Researcher Repository DNA. This is enforced by Holochain at the network level, not by code.

---

## DNA 1 — Researcher Repository

**Membrane:** Private. Single-agent. No DHT participation.

**Purpose:** Secure local storage of all research artefacts. Nothing exits this DNA except a SHA-256 `ExternalHash` passed manually by the researcher when submitting a validation request.

### Entry Types

| Entry | Purpose | Mutable? |
|---|---|---|
| `ResearchStudy` | Metadata (title, discipline, institution, abstract) | Yes |
| `PreRegisteredProtocol` | Analysis plan + hypotheses — **immutable after registration** | No (enforced in `validate()`) |
| `VerifiedDataSnapshot` | SHA-256 fingerprint of dataset at submission time | No |
| `DeclaredDeviation` | Researcher-declared deviations from protocol | Yes |
| `LockedResult` | Researcher's private metrics + nonce (never leaves device) | No |

### Key Functions

- `register_study()` — create study entry
- `register_protocol()` — lock protocol immutably
- `take_data_snapshot()` — compute SHA-256 fingerprint
- `lock_researcher_result()` — generate nonce, compute `SHA-256(msgpack(metrics) ‖ nonce)`, store private metrics + nonce, publish hash only to DNA 3

### Engineering Notes

- All entry types declared `visibility = "private"` — never enter DHT
- No `init()` capability grants needed: single-agent DNA, author grant handles everything
- `ExternalHash` is a 32-byte type (`[u8; 32]`) — the SHA-256 of the dataset

---

## DNA 2 — Validator Workspace

**Membrane:** Private. Single-agent. No DHT participation.

**Purpose:** The commit phase of the blind commit-reveal protocol. Each validator runs one instance. The private assessment is sealed here and never leaves — the only outward communication is a cross-DNA call to DNA 3 fired from `post_commit`.

### Entry Types

| Entry | Purpose | Mutable? |
|---|---|---|
| `ValidationTask` | Assignment details (discipline, deadline, focus, time cap) | No |
| `ValidatorPrivateAttestation` | Sealed assessment: outcome, metrics comparison, time invested, deviations, confidence | No |

### The post_commit Pattern

```rust
#[hdk_extern(infallible)]
pub fn post_commit(committed_actions: Vec<SignedActionHashed>) {
    // Detects ValidatorPrivateAttestation creation
    // Automatically calls DNA 3's notify_commitment_sealed()
    // DNA 3 writes CommitmentAnchor to shared DHT
}
```

`post_commit` fires **after** the source chain write is confirmed — the commitment anchor on the shared DHT always points to data that genuinely exists.

---

## DNA 3 — Attestation

**Membrane:** Shared DHT. **Credentialed joining** — membrane proof required. Only institutionally verified validators can participate.

### DNA Properties (immutable per deployment)

| Property | Type | Purpose |
|---|---|---|
| `authorized_joining_certificate_issuer` | `String` (base58 Ed25519 key) | Who may issue joining credentials |
| `discipline` | `String` | Computational domain this network covers |
| `minimum_validators` | `u32` | Threshold to open reveal phase |
| `min_claim_timeout_secs` | `u64` | Minimum seconds before an abandoned claim can be reclaimed |

### Two-Stage Membrane Proof

1. **`genesis_self_check`** — runs before network join, no DHT access. Rejects proofs < 64 bytes. Format validation only.
2. **`coordinator init()`** — real Ed25519 signature verification. Queries source chain for `AgentValidationPkg`, extracts signature, calls `verify_signature(issuer_key, sig, joining_agent_pubkey)`.

Empty `authorized_joining_certificate_issuer` bypasses verification for dev/test.

### Key Entry Types

| Entry | Purpose | Mutable? |
|---|---|---|
| `ValidationRequest` | Study submission | Yes |
| `CommitmentAnchor` | Proof a validator committed (hash only) | **No** |
| `PhaseMarker` | `RevealOpen` or `Complete` — state transition record | **No** |
| `ValidationAttestation` | Public validator assessment after reveal | **No** |
| `ValidatorProfile` | Validator credentials and institution | Yes |
| `StudyClaim` | Validator self-assignment to a study | Yes |
| `ResearcherResultCommitment` | Researcher's commitment hash (published at submission) | Yes |
| `ResearcherReveal` | Researcher's revealed metrics — on-chain verified against commitment | **No** |

### Phase Transition Logic

Phase transitions are **DHT-poll-driven, not signal-driven**. Signals give no network-timing advantage; all validators discover `RevealOpen` by polling `get_current_phase(request_ref)`.

```
CommitmentAnchor count >= minimum_validators
    → write PhaseMarker(RevealOpen)
    → all validators discover by polling
```

### Conflict-of-Interest Detection

`validate()` for `StudyClaim` checks institutional affiliation: same institution as the researcher → claim rejected. Validator institution recorded in `ValidatorProfile`; indexed by `InstitutionPath`.

---

## DNA 4 — Governance & Harmony Records

**Membrane:** Public DHT. No membrane proof. HTTP Gateway target.

**Purpose:** Permanent, tamper-evident validation outcomes — publicly queryable by anyone, including journals and funders who are not running a Holochain node.

### Entry Types

| Entry | Purpose | Mutable? |
|---|---|---|
| `HarmonyRecord` | Final validation outcome | **No** |
| `ReproducibilityBadge` | Automated certification (Gold/Silver/Bronze/Failed) | **No** |
| `ValidatorReputation` | Validator track record — updatable by system coordinator | Yes |
| `GovernanceDecision` | Policy changes — permanent log | **No** |

### Immutability Enforcement

Not just policy — enforced in Rust `validate()` callbacks:
- Updates to `HarmonyRecord` → `Invalid("Harmony Records are immutable")`
- Deletes to `HarmonyRecord` → `Invalid("Harmony Records cannot be deleted")`
- Same for `ReproducibilityBadge` and `GovernanceDecision`

**HarmonyRecord creation is participatory** — any validator who appears in `participating_validators` for the round may author the record. The integrity zome enforces `action.author ∈ participating_validators`; there is no fixed creator key. This removes a single point of failure from round finalisation.

Only `system_coordinator_key` (baked into DNA properties) may write `ValidatorReputation` entries. `HarmonyRecord`, `ReproducibilityBadge`, and `GovernanceDecision` are participatory-authored but fully immutable once written.

> **Phase 0 note:** Badge tiers reflect participant count and agreement level only — validator experience tracking is not yet operational. See the Phase 0 caveat below.

### Force Finalize

If a validation round stalls (validator dropout), `force_finalize_round(request_ref)` can close the round after `ROUND_TIMEOUT_SECS` (7 days). Requirements:

- `attestation_count >= min_attestations_for_finalization` (DNA property)
- No existing `HarmonyRecord` for this request
- Callable by any participant

Produces a normal `HarmonyRecord`; reduced-quorum is identifiable by the validator count.

---

## Phase 0 Known Limitations

These are deliberate Phase 0 boundaries, not bugs.

| Limitation | Detail |
|---|---|
| Validator experience not tracked | `_update_reputation_internal` is a no-op in production — reputation writes fail the `system_coordinator_key` guard. Every validator stays `CertificationTier::Provisional`. Badge tiers reflect participant count and agreement level only. Phase 1 wires in a trusted reputation caller. |
| Device key continuity unresolved | Reputation and profile are keyed by device `AgentPubKey`. A validator who rotates their key (new device, compromise) starts with a clean record. `person_key: Option<AgentPubKey>` exists in both structs for a future stable identity; it is `None` for all current records. |
| Validator assignment is a stub | `select_validators()` returns empty. Validators self-assign by claiming studies. Conflict-of-interest detection, institutional balance, and randomisation are Phase 1 work. |

---

## Shared Types

Cross-DNA type definitions live in `valichord/shared_types/src/lib.rs`:

```rust
// Serde encoding matters — see memory notes
Discipline             // adjacent tag: {type: "ComputationalBiology"}
AttestationOutcome     // adjacent tag: {type: "Reproduced"}
ValidationTier         // plain string: "Basic"
AttestationConfidence  // plain string: "High"
AgreementLevel         // plain string: "ExactMatch"
```

---

## File Locations

```
valichord/
├── shared_types/src/lib.rs         # Cross-DNA types
├── dnas/
│   ├── attestation/                # DNA 3
│   ├── researcher_repository/      # DNA 1
│   ├── validator_workspace/        # DNA 2
│   └── governance/                 # DNA 4
├── happ.yaml                       # Bundle (4 roles)
└── Cargo.toml                      # Workspace
```
