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

The infrastructure is **fully built and tested**: four Holochain DNAs, 89 passing integration tests, complete blind commit-reveal protocol, and a governance framework designed to resist institutional capture.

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
| Four Holochain DNAs | ✅ Built |
| Integration tests | ✅ 89 passing, 1 skipped (RAM-limited) |
| Blind commit-reveal protocol | ✅ Fully symmetric (researcher + validators) |
| Governance DNA | ✅ Force-finalize, reputation, immutable records |
| ValiChord at Home (static analysis) | ✅ 80+ failure mode detectors |
| Web backend | ✅ Flask REST API |
| Phase 0 funding (UKRI Metascience) | 🟡 Application in progress (April 2026) |

---

## The Problem

- **70% of researchers** cannot reproduce other scientists' experiments
- **£200 billion** wasted annually on irreproducible research globally
- **Only 11% of "landmark" studies** can be reproduced (Amgen)
- Current peer review does not include reproduction attempts

ValiChord solves this by making reproducibility verification **cryptographically verifiable**, **distributed**, and **permanent**.

---

*© 2026 Ceri John — [topeuph@gmail.com](mailto:topeuph@gmail.com)*
