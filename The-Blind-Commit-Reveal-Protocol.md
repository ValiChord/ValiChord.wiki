# The Blind Commit-Reveal Protocol

ValiChord uses a **fully symmetric blind commit-reveal protocol** — the first computational reproducibility system providing cryptographic proof that neither the researcher nor the validators could game the comparison.

---

## The Problem It Solves

Without a commit-reveal protocol:

- **Validator anchoring** — if validators see the researcher's claimed results first, they may (consciously or not) anchor their reproduction on those numbers
- **Researcher retrospective** — if the researcher sees validator findings before revealing their own, they could adjust their claimed results to match
- **Trust-based comparison** — any "comparison" after the fact relies on trusting both parties' self-reports

With most reproducibility frameworks, the comparison is constructed after both parties have communicated. ValiChord makes it **cryptographically impossible** to move the goalposts.

---

## Why "Fully Symmetric"?

Previous commit-reveal schemes in science pre-registration only sealed the *researcher's* results. ValiChord seals **both sides**:

- **Researcher commits** at the time of submission, months before validators begin
- **Each validator commits** independently, before seeing any other validator's result
- **Both reveal simultaneously**, after all commitments are in

Neither party can see the other's envelope until both are sealed.

---

## Cryptographic Mechanism

### Commitment

For both researcher and validators, the commitment is:

```
nonce             = random_bytes(32)    # OS RNG, never leaves device
commitment_hash   = SHA-256( rmp_serde::to_vec_named(content) ‖ nonce )
```

- `content` is either the researcher's `MetricResult` vector, or the validator's `ValidatorPrivateAttestation`
- `rmp_serde::to_vec_named` is MessagePack serialization — the same format used at reveal time, so hashes computed at lock time match verification at reveal time
- The nonce prevents brute-force: even if an adversary knows what result they're looking for, they cannot find the nonce to verify it

Only `commitment_hash` is published to the shared DHT. The `content` and `nonce` stay private on the authoring device.

### Reveal

```
reveal_researcher_result(request_ref, metrics, nonce)
    → On-chain: SHA-256(msgpack(metrics) ‖ nonce) == stored commitment_hash?
    → If yes: write ResearcherReveal (immutable)
    → If no: ExternError("Hash mismatch — reveal rejected")
```

Same verification for validator attestations (via `post_commit` → DNA 4).

---

## Protocol Flow

```
T=0  RESEARCHER SEALS (DNA 1)
     lock_researcher_result()
         nonce_r = random_bytes(32)
         h_r = SHA-256(msgpack(metrics) ‖ nonce_r)
         store private: LockedResult { metrics, nonce_r, h_r }
         publish to DNA 3: ResearcherResultCommitment { h_r }

T+weeks  VALIDATORS WORK (independently, in parallel)
         Each validator reproduces the study independently.
         No validator sees any other's work.

T+weeks  EACH VALIDATOR COMMITS (DNA 2)
         seal_private_attestation(attestation)
             nonce_v = random_bytes(32)
             h_v = SHA-256(msgpack(attestation) ‖ nonce_v)
             store private: ValidatorPrivateAttestation { attestation, nonce_v }
             post_commit → DNA 3: CommitmentAnchor { request_ref, validator, h_v }

T+weeks  QUORUM REACHED (DNA 3)
         count(CommitmentAnchors) >= minimum_validators
             → PhaseMarker(RevealOpen) written to shared DHT

T+weeks  DUAL REVEAL (simultaneous)
         Validator:   submit_attestation(attestation)
                          → on-chain verify h_v; write ValidationAttestation
         Researcher:  reveal_researcher_result(request_ref, metrics, nonce_r)
                          → on-chain verify h_r; write ResearcherReveal

T+weeks  HARMONY RECORD (DNA 4)
         check_and_create_harmony_record()
             → compare ValidationAttestations with ResearcherReveal
             → HarmonyRecord (immutable, public)
```

---

## What the Protocol Guarantees

| Guarantee | How |
|---|---|
| Validators could not see researcher's results before committing | Researcher's metrics never leave DNA 1; only `h_r` published |
| Researcher could not see validator findings before revealing | Validator assessments never leave DNA 2; only `h_v` published |
| Validator could not see other validators' findings before committing | Each `h_v` published only; assessments stay private |
| No party can change their submission after seeing the other side | Reveal rejected on-chain if `SHA-256(content ‖ nonce) ≠ stored hash` |
| Phase cannot open until quorum is sealed | `PhaseMarker(RevealOpen)` written only when `count(CommitmentAnchors) >= minimum_validators` |
| Phase discovery is fair across network conditions | Poll-driven (`get_current_phase()`), not signal-driven |

---

## Security Tests

Seven dedicated security tests (in `valichord/tests/src/`):

| Test | What it verifies |
|---|---|
| S1 | Second `submit_attestation` from same validator rejected |
| S2 | Second `notify_commitment_sealed` from same validator rejected |
| S3 | Second `publish_researcher_commitment` rejected |
| S4.1 | `reclaim_abandoned_claim` `min_claim_timeout_secs` floor enforced |
| S4.2 | timeout_secs=0 succeeds when floor is 0 (test mode) |
| S5 | `force_finalize_round` aborts conservatively on missing ValidationRequest |
| S6 | Second `reveal_researcher_result` rejected (idempotency guard) |

---

## Implementation Notes

**Serialization consistency:** Both `lock_researcher_result()` (DNA 1) and `reveal_researcher_result()` (DNA 3 verify) use `rmp_serde::to_vec_named`. If the serialization format differed between lock and verify, hashes would never match. Named fields are used (not positional tuples) to be resilient to minor struct layout changes.

**Nonce storage:** The nonce is stored in the private `LockedResult` / `ValidatorPrivateAttestation` entry, which never enters the DHT. It is retrieved from the source chain at reveal time via `query()` (not `get()`).

**Idempotency:** Both `publish_researcher_commitment` and `reveal_researcher_result` check for existing entries before writing. Duplicate reveals are rejected, preventing replay attacks.
