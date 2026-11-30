# Zero-Trust Agent Framework (Zero-TAF)

**Zero Tough.** · **Site: [zero-taf.github.io](https://zero-taf.github.io/)**

> **No agent, tool, delegation, or action is implicitly trusted.**
> **In agentic systems, the trust boundary is the decision.**

Zero-TAF is an open architecture and assurance model for agentic systems. Three breaks from enterprise zero trust:

1. **The protected unit moves from access to decision.** Agents do not request resources; they exercise delegated authority to take decisions.
2. **Agent identity is minted per task** and delegated down a chain of signed mandates, not held as a stable principal with a stable perimeter.
3. **The decision point sits outside the model context**, and not outside the “network” of actions and interactions.

## The nine components

Agent identity · delegation chain with signed mandate · zero standing privilege · decision point outside the model · per-action enforcement · capability containment · oversight with usable evidence · behavioural verification · independent append-only evidence.

Definitions: [ztaf-foundations — the founding paper](https://github.com/Zero-TAF/ztaf-foundations/blob/main/docs/founding-paper.md).

## Quick start — card to grade card in five commands

The toolchain is one continuous path: an agent discovery card goes in, a graded, evidenced decision point comes out.

```bash
# 1. See the loop run end to end: bootstrap an agent from an Agentic Operations
#    card + profile, then permit / escalate / deny three actions, writing the
#    registry, a signed status list, and an evidence export.
pip install cryptography && pip install \
  https://github.com/Zero-TAF/ztaf-mandate/archive/refs/heads/main.tar.gz \
  https://github.com/Zero-TAF/ztaf-evidence/archive/refs/heads/main.tar.gz
git clone https://github.com/Zero-TAF/ztaf-reference-harness && cd ztaf-reference-harness
python -m ztaf_harness.cli demo

# 2. Run the must-fail set — the things that MUST fail.
git clone https://github.com/Zero-TAF/ztaf-conformance && cd ztaf-conformance
python -m ztaf_conformance.cli fixtures

# 3. Audit a deployment bundle: grade card out, clause failures named.
python -m ztaf_conformance.cli audit --bundle bundle.json

# 4. Baseline the behaviour, then watch it drift (or not).
python -m ztaf_evaluation.cli baseline --store evidence-export.json
python -m ztaf_evaluation.cli check --store evidence-export.json --baseline baseline.json

# 5. Read the adoption methodology before you enforce anything:
#    https://github.com/Zero-TAF/ztaf-adoption
```

## The estate

| Repository | Wave | Owns |
|---|---|---|
| [ztaf-governance](https://github.com/Zero-TAF/ztaf-governance) | W1 | ADRs, change requests, programme plan, foundational research |
| [ztaf-foundations](https://github.com/Zero-TAF/ztaf-foundations) | W1 | Founding paper, three breaks, nine components, ZT glossary, non-goals, misconception ladder |
| [ztaf-landscape](https://github.com/Zero-TAF/ztaf-landscape) | W1 | Landscape survey, claim-by-claim differentiation, corrections register, standards engagement |
| [ztaf-adoption](https://github.com/Zero-TAF/ztaf-adoption) | W1 | The adoption methodology: how an organization practices zero-trust agency |
| [ztaf-spec](https://github.com/Zero-TAF/ztaf-spec) · [ztaf-architecture](https://github.com/Zero-TAF/ztaf-architecture) | W2 | The normative specification: eight trust dimensions, trust clauses (ZT-SEC), conformance clauses (ZT-CC), mandate format + schema, decision-record schema, Tough Grades; the reference architecture: layered view, trust boundaries, runtime loop, topologies (ZT-ARC), threat model |
| [ztaf-evidence](https://github.com/Zero-TAF/ztaf-evidence) · [ztaf-mandate](https://github.com/Zero-TAF/ztaf-mandate) | W3 | The substrate: hash-chained decision-record store, RFC 6962-style batch roots, SCITT anchoring profile; the mandate-chain reference implementation with golden vectors |
| [ztaf-reference-harness](https://github.com/Zero-TAF/ztaf-reference-harness) · [ztaf-registry](https://github.com/Zero-TAF/ztaf-registry) | W4 | The reference decision point (runtime loop, **Agentic Operations adapters**, `ztaf-harness` demo); the registry (mandates, agents, provenance, signed status lists, `ztaf-registry` CLI) |
| [ztaf-conformance](https://github.com/Zero-TAF/ztaf-conformance) · [ztaf-evaluation](https://github.com/Zero-TAF/ztaf-evaluation) | W5 | Must-fail fixtures and **`ztaf-audit`** (bundle in → grade card out); behavioural verification and **`ztaf-eval`** (baseline, drift, canaries) |
| [Zero-TAF.github.io](https://github.com/Zero-TAF/Zero-TAF.github.io) (this site) | — | The programme site at [zero-taf.github.io](https://zero-taf.github.io/) — a rendering surface; it invents no normative content (CR-ZTAF-011) |
| [ztaf-examples](https://github.com/Zero-TAF/ztaf-examples) · [ztaf-bindings](https://github.com/Zero-TAF/ztaf-bindings) | W6 | Byte-reproducible exemplars — a RAN anomaly agent profiled against the AOP exemplar's domain, a payments agent aligned to MAS SAFR — from discovery card to grade card; cross-programme binding assertions (AOP, AO, WSF/ES, OpenDEA, MAMA, SE) |

The authority ladder descends: a repository depends on the tier below it, never on the tier above it.

## Relationship to the wider resource estate

Zero-TAF is the trust discipline in a family of sibling programmes. Each remains the authority in its own layer; nobody copies anybody:

- **Agentic Operating Procedure (AOP)** — [agentic-operating-procedure](https://github.com/agentic-operating-procedure): the procedure discipline. AOP realises Zero-TAF as a profile — its authority check runs outside the model context (SEC-1/SEC-2), its credentials are issued after approval (SEC-3), its case record is append-only and tamper-evident (SEC-8), and its decision-rights ladder over five risk axes (ADR-0006) seeds our Tough Grades.
- **World Semantic Foundation (WSF)** — [World-Semantic-Foundation](https://github.com/World-Semantic-Foundation): foundational concepts. Zero-TAF specializes them for the trust domain (mandate, decision, delegation).
- **Enterprise Semantics (ES)** — [Enterprise-Semantics](https://github.com/Enterprise-Semantics): the canonical enterprise-concept registry and mapping assertions.
- **OpenDEA** — [technehub-labs](https://github.com/technehub-labs): an Open Digital Enterprise Architecture (OpenDEA) — guardrails, controls, digital identities, agent foundry catalogs that Zero-TAF binds to.
- **MAMA** — [Measuring-Automation-Managing-Autonomy](https://github.com/Measuring-Automation-Managing-Autonomy): measuring and managing autonomy; autonomy rungs align with Tough Grades.
- **Source Engineering** — [Source-Engineering](https://github.com/Source-Engineering): grounding AI-based decisions with source integrity; Zero-TAF decision evidence is a specialization of that grounding.

## Standards posture

We cite, never copy (ADR-ZTAF-0004): NIST (SP 800-207; agent-identity design tenets, 27 Oct 2026; AI Agent Standards Initiative), IETF (OAuth token exchange and chaining; SCITT RFC 9943; Transaction Tokens for Agents), OWASP (Agentic Top 10), CSA (Agentic Trust Framework), ISO/IEC 42001, MITRE ATLAS, and the open attestation standards OVERT and Proof-of-Control. 
We agree with the NIST ten tenets and claim nothing they assert — Zero-TAF is the **runtime binding**: mandates as verifiable artifacts, decisions as enforced events, evidence as third-party-verifiable records, grades as the output. 
Positioning claim-by-claim: [ztaf-landscape](https://github.com/Zero-TAF/ztaf-landscape).

## Licence

MIT across the estate — all fifteen repositories, verified exhaustively (ADR-ZTAF-0008). Deliberate divergence, recorded on both sides: the sibling AOP estate is Apache-2.0 under its own ADR-0013; neither estate copies the other, licence included.
