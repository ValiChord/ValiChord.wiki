# Governance

ValiChord's governance framework exists because **reproducibility systems fail not technically but by institutional capture**. The governance design is explicitly built around this reality.

---

## The Capture Problem

Any centralised reproducibility system faces the same threat: whoever controls the infrastructure can suppress inconvenient findings, favour certain institutions, or quietly adjust thresholds. This has already happened in multiple attempts at systematic science quality control.

ValiChord's response is architectural: distribute control so that no single actor — funder, journal, institution, or validator cohort — can corrupt outcomes.

---

## Six Brutality Commitments

These are non-negotiable epistemic principles embedded in the architecture, not just stated as policy.

### 1. Forced Disagreement Visibility

Material disagreement between validators **cannot be hidden, averaged, or footnoted**. It appears prominently in the Harmony Record and remains visible for ≥24 months.

*Mechanism:* `agreement_level: AgreementLevel::Divergent` is recorded immutably. No post-hoc averaging function exists.

### 2. Institutional Attribution

Validators are identified by institution. Patterns of bias — one institution consistently finding results the rest don't — become **automatically visible** over time through reputation aggregation.

*Mechanism:* `ValidatorProfile { institution }` indexed by `InstitutionPath`. Aggregate patterns queryable publicly via DNA 4.

### 3. No Guaranteed Closure

Some studies will remain "Persistently Indeterminate". ValiChord refuses to force a verdict where evidence doesn't support one.

*Mechanism:* `AttestationOutcome::UnableToAssess` is a valid outcome. The system does not coerce consensus.

### 4. Rapid Reputation Consequences

Validators gaming the system face immediate reputation loss. Holochain's `warrant` mechanism enables **cryptographic proof of fraud** — a validator cannot repudiate an action on their source chain.

*Mechanism:* `ValidatorReputation { agreement_rate, tier }` updated by the system coordinator. Warrants can be published to flag fork/fraud.

### 5. Institutional-Level Exposure

Aggregate patterns of validator behaviour are published automatically. An institution that consistently diverges from consensus becomes visible at the institutional level, not just the individual validator level.

*Mechanism:* `InstitutionPath` links aggregate all validator outcomes by institution. Public query via DNA 4 HTTP Gateway.

### 6. Legible Governance

Every governance decision is logged publicly with rationale. No behind-closed-doors decisions.

*Mechanism:* `GovernanceDecision { proposal, decision, votes_for, votes_against }` — immutable, creator-key gated, publicly readable by anyone.

---

## Anti-Capture Mechanisms

| Mechanism | How it works |
|---|---|
| No central server | Holochain: data distributed across all peers |
| Credentialed membranes | Only institutionally verified validators participate in DNA 3 |
| Immutable records | Harmony Records, badges, and governance decisions reject all updates/deletes in `validate()` |
| Participatory finalisation | Only validators who took part in a round may write the HarmonyRecord — no fixed creator key |
| Structural network separation | DNA boundaries make it physically impossible for private data to leak |
| Blind commit-reveal | Neither researcher nor validators can game the comparison |
| Conflict-of-interest detection | `StudyClaim` validation rejects same-institution claims |

---

## Governance Decisions

All policy changes are recorded as `GovernanceDecision` entries in DNA 4:

```rust
GovernanceDecision {
    proposal:        String,
    decision:        String,
    decided_at_secs: u64,
    votes_for:       u32,
    votes_against:   u32,
}
```

These are:
- **Immutable** — cannot be updated or deleted
- **Public** — readable by anyone via HTTP Gateway
- **Attributed** — only participating validators may write, providing an auditable chain of authorship

---

## Validator Tiers

| Tier | Threshold | Meaning |
|---|---|---|
| `Provisional` | (default) | New validator, no verified track record |
| `Standard` | ≥ 5 completed rounds | Established participation |
| `Advanced` | ≥ 20 rounds + agreement rate ≥ 60% | Consistent, disciplined validation |
| `Certified` | ≥ 50 rounds + agreement rate ≥ 80% | Highest trust tier |

Tiers affect validator selection weighting and study claim capacity. Reputation is updated by the system coordinator key (DNA 4 property), not self-reported.

> **Phase 0 caveat:** In Phase 0, the reputation write is a **no-op in production** — `_update_reputation_internal` is gated behind `system_coordinator_key.is_empty()` and is intentionally inactive until Phase 1 wires in a trusted caller. Every validator is therefore `Provisional` in production regardless of completed rounds. Tier-based selection weighting and capacity rules take effect in Phase 1.

---

## Phase 0: Empirical Grounding

The governance framework is currently informed by theory and design reasoning. **Phase 0** will empirically ground it:

- Quantify the true cost and time of computational validation across disciplines
- Identify validator dropout rates and causes
- Calibrate `minimum_validators` thresholds by field
- Inform penalty structures based on observed gaming attempts

This data feeds directly back into governance parameter calibration for Phase 1 deployment.

---

## What ValiChord Does Not Promise

- ValiChord does not guarantee that all studies will be validated (resources are finite)
- ValiChord does not guarantee unanimous consensus (genuine disagreement is preserved)
- ValiChord does not guarantee immediate verdicts (complex studies may remain open)
- ValiChord does not replace statistical methodology — it verifies that code runs and produces the claimed numbers

These are design choices, not limitations. A system that promises all of the above would be making false promises.
