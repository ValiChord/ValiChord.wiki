# Harmony Records and Badges

The **Harmony Record** is ValiChord's core output — a permanent, tamper-proof account of what independent validators found when they tried to reproduce a computational study.

---

## What is a Harmony Record?

A Harmony Record answers: *"Did independent validators agree on whether this computational study reproduces?"* — while preserving the full texture of what actually happened, including disagreement.

```rust
HarmonyRecord {
    request_ref:              ExternalHash,       // study identifier
    outcome:                  AttestationOutcome, // consensus outcome
    agreement_level:          AgreementLevel,     // how much validators agreed
    participating_validators: Vec<AgentPubKey>,   // who validated
    validation_duration_secs: u64,                // collective time invested
    discipline:               Discipline,         // scientific domain
    // Note: no created_at_secs — Holochain Action timestamps are authoritative
}
```

### Outcome values

| Outcome | Meaning |
|---|---|
| `Reproduced` | Validators successfully reproduced the findings |
| `PartiallyReproduced` | Some but not all findings reproduced |
| `NotReproduced` | Findings could not be reproduced |
| `FailedToReproduce` | Validators were unable to run the code at all |
| `UnableToAssess` | Insufficient information to make a determination |

### Agreement level values

| Level | Meaning |
|---|---|
| `ExactMatch` | All validators reported identical numeric results |
| `WithinTolerance` | Results within acceptable numerical tolerance |
| `DirectionalMatch` | Validators agreed on direction but not magnitude |
| `Divergent` | Material disagreement between validators |
| `UnableToAssess` | Agreement could not be determined |

---

## Why "Harmony"?

Not unanimity — **harmony**: the relationship between voices. Where validators diverge, the divergence is recorded in full and cannot be hidden, averaged, or footnoted.

From the governance commitments:
> *Material disagreement appears prominently for ≥24 months — it cannot be suppressed.*

The name reflects the design philosophy: some studies will produce genuinely divergent findings, and that information is scientifically valuable. A system that forces a binary pass/fail loses important signal.

---

## Immutability: Three Mechanisms

1. **Rust `validate()` callbacks** — any update or delete returns `Invalid("Harmony Records are immutable")`. This runs on every peer that validates the DHT operation, not just a central server.

2. **Participatory authorship** — only a validator who appears in `participating_validators` for the round may author the record. Enforced by `validate()` on every peer: `action.author ∈ record.participating_validators`. There is no fixed creator key; an outsider cannot forge a record and win the first-write idempotency race.

3. **Distributed storage** — the record exists on every peer simultaneously. There is no server to compromise.

---

## Reproducibility Badges

Badges are issued automatically by `check_and_create_harmony_record()` when thresholds are met.

| Badge | Validator count | Agreement requirement |
|---|---|---|
| 🥇 **Gold Reproducible** | ≥ 7 validators | `ExactMatch` or `WithinTolerance` |
| 🥈 **Silver Reproducible** | ≥ 5 validators | `ExactMatch` or `WithinTolerance` |
| 🥉 **Bronze Reproducible** | ≥ 3 validators | `ExactMatch` or `WithinTolerance` |
| ❌ **Failed Reproduction** | ≥ 3 validators | Majority `Divergent` or `NotReproduced` |

> **Phase 0 caveat — badges reflect participation, not track record.** In Phase 0, validator reputation writes are inactive in production — every validator's certification tier stays `Provisional` regardless of how many rounds they have completed. A Gold badge currently means seven validators independently agreed; it does not yet mean seven validators with a verified track record agreed. This is the intended Phase 0/Phase 1 boundary. Phase 1 will activate reputation tracking, at which point badge tiers will also reflect validator experience.

```rust
ReproducibilityBadge {
    study_ref:        ExternalHash,   // data_hash of the study
    issued_to:        AgentPubKey,    // researcher
    badge_type:       BadgeType,      // Gold | Silver | Bronze | Failed
    issued_at_secs:   u64,
    harmony_record_ref: ActionHash,   // link back to full record
}
```

Badges are as immutable as the Harmony Record they reference.

---

## Public Access

Harmony Records and Badges live in **DNA 4 (Governance & Harmony Records)** — a public DHT with no membrane proof required. Anyone can read them:

- **Via HTTP Gateway** — journals, funders, and the public can query without running a Holochain node. This is the primary access method for non-participants.
- **Via the DHT** — participants in the network can query directly using standard Holochain `get()` calls.

Queries:
- `get_harmony_records_by_discipline(discipline)` — browse by field
- `get_badge_for_study(data_hash)` — look up a specific study's badge
- `list_all_harmony_records()` — full list

---

## Governance Decisions

`GovernanceDecision` entries in DNA 4 form a permanent public log of policy changes:

```rust
GovernanceDecision {
    proposal:        String,
    decision:        String,
    decided_at_secs: u64,
    votes_for:       u32,
    votes_against:   u32,
}
```

Immutable, creator-key gated, publicly queryable. The governance principle: *no behind-closed-doors decisions*.

---

## Validator Reputation

`ValidatorReputation` tracks each validator's track record:

```rust
ValidatorReputation {
    validator:          AgentPubKey,
    discipline:         Discipline,
    total_validations:  u32,
    agreement_rate:     f64,              // fraction of times they agreed with consensus
    avg_time_secs:      u64,              // average time invested
    tier:               CertificationTier, // Provisional | Standard | Advanced | Certified
    person_key:         Option<AgentPubKey>, // Phase 1: stable identity across device rotations
}
```

Reputation is **updatable** (not immutable) but only by the `system_coordinator_key` (DNA property). This is the one mutable record in DNA 4 — necessary to track ongoing validator performance over time.

> **Phase 0:** Reputation writes are inactive in production — `_update_reputation_internal` is a no-op until Phase 1 wires in a trusted `system_coordinator_key` caller. All validators are `Provisional` in production.
