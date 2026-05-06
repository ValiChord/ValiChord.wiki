# ValiChord

**Distributed scientific reproducibility infrastructure built on Holochain.**

> *The $200 billion reproducibility crisis isn't a failure of science — it's a failure of infrastructure.*

ValiChord is an open-source system where independent validators cryptographically verify that published computational findings can be reproduced. Results are permanently recorded in tamper-proof **Harmony Records**, publicly queryable by journals, funders, and anyone.

---

## What is ValiChord?

- **A distributed validation network** — no central server, no single point of control
- **A cryptographic anti-gaming protocol** — neither validator nor researcher can move the goalposts
- **A permanent public record** — Harmony Records live on a public DHT, readable via HTTP
- **A researcher self-service tool** — ValiChord at Home checks your deposit before submission
- **An AI evaluation attestation library** — `valichord_attestation` brings the same commit-hash-reveal principle to AI benchmark claims

The infrastructure is **fully built and tested**: four Holochain DNAs, 166 passing integration tests across two suites, complete blind commit-reveal protocol, a browser UI wired to a live conductor, and a governance framework designed to resist institutional capture.

---

## Wiki Pages

| Page | What it covers |
|---|---|
| [[Architecture]] | Four-DNA membrane design, why Holochain |
| [[How a Validation Round Works]] | Step-by-step workflow from submission to Harmony Record |
| [[The Blind Commit-Reveal Protocol]] | Cryptographic anti-gaming mechanism (technical) |
| [[Harmony Records and Badges]] | The permanent outputs — what they contain and why they matter |
| [[ValiChord at Home]] | The static analysis tool for researchers |
| [[Developer Guide]] | Building, testing, and contributing |
| [[Governance]] | Anti-capture mechanisms and brutality commitments |

---

## Status

| Component | Status |
|---|---|
| Four Holochain DNAs | ✅ Built and integration-tested |
| Integration tests | ✅ 166 passing (97 Tryorama + 69 Rust sweettest), 1 skipped (RAM-limited) |
| Blind commit-reveal protocol | ✅ Fully symmetric (researcher + validators) |
| Governance DNA | ✅ Force-finalize, reputation, immutable records |
| Browser UI (Svelte 5 + TypeScript) | ✅ End-to-end tested against live conductor — three role dashboards |
| Decentralised demo | ✅ 5 isolated Docker conductors communicating only via DHT |
| ValiChord at Home (static analysis) | ✅ 100+ failure mode detectors, live on Render |
| Web backend (Flask REST API) | ✅ API keys, webhooks, OpenAPI 3.0 spec |
| `valichord_attestation` Python library | ✅ Canonical attestation format for AI evals — 142 tests, 100% coverage |
| Phase 0 (empirical grounding) | 🟡 Seeking engagement — may be superseded by direct project partnerships |

---

## The Problem

- **70% of researchers** cannot reproduce other scientists' experiments
- **£200 billion** wasted annually on irreproducible research globally
- **Only 11% of "landmark" studies** can be reproduced (Amgen)
- Current peer review does not include reproduction attempts

ValiChord solves this by making reproducibility verification **cryptographically verifiable**, **distributed**, and **permanent**.

---

*© 2026 Ceri John — [topeuph@gmail.com](mailto:topeuph@gmail.com)*
