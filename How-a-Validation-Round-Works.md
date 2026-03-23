# How a Validation Round Works

A ValiChord validation round moves a computational study from submission to a permanent public Harmony Record. Here is what happens at each stage.

---

## Overview

```
Researcher seals results (privately)
    ↓
Researcher submits study + data hash to shared network
    ↓
Validators are assigned (conflict-of-interest checked)
    ↓
Each validator independently reproduces the study
    ↓
Each validator seals their findings (privately)
    ↓
System detects all commitments are in → reveal phase opens
    ↓
Validator and researcher reveal simultaneously
    ↓
On-chain verification: revealed content matches sealed hash
    ↓
Harmony Record written to public DHT
    ↓
Badge issued if thresholds met
```

---

## Stage 1 — Researcher Seals Results

Before any validator touches the study, the researcher locks their claimed results into a cryptographic commitment.

In **DNA 1 (Researcher Repository)**:

```
lock_researcher_result()
    1. Generate 32-byte random nonce
    2. Compute: commitment_hash = SHA-256(msgpack(metrics) ‖ nonce)
    3. Store privately: LockedResult { metrics, nonce, commitment_hash }
    4. Publish to DNA 3: ResearcherResultCommitment { commitment_hash }
```

The **only thing that leaves DNA 1** is the commitment hash — a fingerprint that proves the researcher knew their results but reveals nothing about them. The metrics and nonce never leave the researcher's device.

---

## Stage 2 — Study Submission

The researcher calls `submit_for_validation()` in their own **DNA 3 (Attestation)** cell:

```
ValidationRequest {
    protocol_ref:           ActionHash,     // locked pre-registration
    data_hash:              ExternalHash,   // SHA-256 of dataset
    num_validators_required: u32,
    validation_tier:        ValidationTier,
    discipline:             Discipline,
}
```

This becomes discoverable on the shared Attestation DHT. The `data_hash` (SHA-256 of the actual dataset files) allows validators to verify they are reproducing the correct version of the data.

---

## Stage 3 — Validator Assignment

Validators discover pending requests via `get_pending_validation_requests(discipline)` — filtered by discipline, so validators only see studies in their area.

A validator calls `claim_study(request_ref)` to self-assign. **DNA 3's `validate()` callback automatically checks:**

- Is the validator from the same institution as the researcher? → **Claim rejected**
- Has the validator already claimed this study? → **Rejected**
- Is the panel already full? → **Rejected**

Validators receive a `ValidationTask` in their **DNA 2 (Validator Workspace)** with deadline, discipline, validation focus, and time cap.

---

## Stage 4 — Independent Reproduction

Each validator independently attempts to reproduce the computational study. They:

1. Obtain the dataset (verified against the published `data_hash`)
2. Run the code following the pre-registered protocol
3. Record their findings:
   - `outcome` — `Reproduced | PartiallyReproduced | NotReproduced | FailedToReproduce | UnableToAssess`
   - `outcome_summary` — structured metrics comparison
   - `time_invested_secs` and `time_breakdown` (Phase 0 workload measurement)
   - `deviation_flags` — undeclared deviations observed
   - `computational_resources` — hardware/GPU requirements
   - `confidence` — `High | Medium | Low`

Validators work **independently and in parallel**. No validator can see another's findings.

---

## Stage 5 — Validator Commits (Seals Assessment)

In **DNA 2 (Validator Workspace)**, the validator calls `seal_private_attestation()`:

```
1. Generate 32-byte random nonce
2. Compute: commitment_hash = SHA-256(msgpack(attestation) ‖ nonce)
3. Store privately: ValidatorPrivateAttestation { attestation, nonce }
4. post_commit fires → call DNA 3: notify_commitment_sealed()
5. DNA 3 writes: CommitmentAnchor { request_ref, validator, commitment_hash }
```

Again, only the hash crosses the membrane. The assessment itself stays private on the validator's device.

---

## Stage 6 — Reveal Phase Opens

DNA 3 counts `CommitmentAnchor` entries for this request. When:

```
count(CommitmentAnchors) >= minimum_validators (DNA property)
    → Write PhaseMarker(RevealOpen) to shared DHT
```

**Validators discover this by polling** — not by receiving a signal. `get_current_phase(request_ref)` queries `get_links(phase_path, RequestToPhaseMarker)`. This ensures no validator gets a network-timing head start.

---

## Stage 7 — Dual Reveal

Both the researcher and all validators reveal simultaneously.

### Validator reveal

```
submit_attestation(attestation)
    → ValidationAttestation written to shared DHT (immutable, required_validations=7)
    → post_commit → call DNA 4: check_and_create_harmony_record()
```

### Researcher reveal

```
reveal_researcher_result(request_ref, metrics, nonce)
    → On-chain verification: SHA-256(msgpack(metrics) ‖ nonce) == commitment_hash
    → ResearcherReveal { request_ref, metrics } written (immutable)
```

If the hash doesn't match, the reveal is **rejected on-chain**. The researcher cannot change their claimed results after seeing validator findings.

---

## Stage 8 — Harmony Record Created

DNA 4's `check_and_create_harmony_record()`:

```
1. Retrieve all ValidationAttestations for request_ref
2. Retrieve ResearcherReveal
3. Calculate consensus outcome + agreement level
4. Write HarmonyRecord to public DHT (immutable, creator-key gated)
5. Issue ReproducibilityBadge if thresholds met
```

The Harmony Record is now **permanent and publicly queryable** via HTTP Gateway — no Holochain node required.

---

## Dropout Recovery

If a validator abandons their claim, `reclaim_abandoned_claim(request_ref, timeout_secs)` frees the slot:

- `timeout_secs` floor enforced (default 7 days in production, 0 in tests)
- Validator must not have already attested
- Callable by any participant

If the round stalls entirely, `force_finalize_round()` closes it after 7 days with whatever attestations are available, provided `attestation_count >= min_attestations_for_finalization`.

---

## Timeline Summary

| Stage | Who | DNA | Duration |
|---|---|---|---|
| Seal results | Researcher | DNA 1 | At submission |
| Submit study | Researcher | DNA 3 | Immediate |
| Claim & assign | Validators | DNA 3 | Days–weeks |
| Reproduce | Each validator | (local) | Weeks |
| Commit | Each validator | DNA 2 | At completion |
| Reveal opens | Automatic | DNA 3 | When quorum reached |
| Reveal | Both parties | DNA 3 | Simultaneous |
| Harmony Record | Automatic | DNA 4 | Immediate |
