# Zero-Trust Agent Framework (Zero-TAF)

**Zero Tough.**

> **No agent, tool, delegation, or action is implicitly trusted.**
> **In agentic systems, the trust boundary is the decision.**

Zero-TAF is an open architecture and assurance model for agentic systems. Three breaks from enterprise zero trust:

1. **The protected unit moves from access to decision.** Agents do not request resources; they exercise delegated authority to take decisions.
2. **Agent identity is minted per task** and delegated down a chain of signed mandates — not held as a stable principal with a stable perimeter.
3. **The decision point sits outside the model context**, not merely outside the network.

## The nine components

Agent identity · delegation chain with signed mandate · zero standing privilege · decision point outside the model · per-action enforcement · capability containment · oversight with usable evidence · behavioural verification · independent append-only evidence.

Definitions: [ztaf-foundations — the founding paper](https://github.com/Zero-TAF/ztaf-foundations/blob/main/docs/founding-paper.md).

## The estate

| Repository | Wave | Owns |
|---|---|---|
| [ztaf-governance](https://github.com/Zero-TAF/ztaf-governance) | W1 | ADRs, change requests, programme plan, foundational research |
| [ztaf-foundations](https://github.com/Zero-TAF/ztaf-foundations) | W1 | Founding paper, three breaks, nine components, ZT glossary, non-goals, misconception ladder |
| [ztaf-landscape](https://github.com/Zero-TAF/ztaf-landscape) | W1 | Landscape survey, claim-by-claim differentiation, corrections register, standards engagement |
| [ztaf-adoption](https://github.com/Zero-TAF/ztaf-adoption) | W1 | The adoption methodology: how an organization practices zero-trust agency |
| [ztaf-spec](https://github.com/Zero-TAF/ztaf-spec) · [ztaf-architecture](https://github.com/Zero-TAF/ztaf-architecture) | W2 | The normative specification: eight trust dimensions, trust clauses (ZT-SEC), conformance clauses (ZT-CC), mandate format + schema, decision-record schema, Tough Grades; the reference architecture: layered view, trust boundaries, runtime loop, topologies (ZT-ARC), threat model |
| [ztaf-evidence](https://github.com/Zero-TAF/ztaf-evidence) · [ztaf-mandate](https://github.com/Zero-TAF/ztaf-mandate) | W3 | The substrate: hash-chained decision-record store, RFC 6962-style batch roots, SCITT anchoring profile; the mandate-chain reference implementation with golden vectors |
| `ztaf-reference-harness` · `ztaf-registry` | W4 | Reference decision point; registries — gated by CR |
| `ztaf-conformance` · `ztaf-evaluation` | W5 | Conformance, certification, **Tough Grades TG-0..TG-4**; behavioural verification — gated by CR |
| `ztaf-examples` · `ztaf-bindings` | W6 | Worked exemplars; cross-programme bindings — gated by CR |

The authority ladder descends: a repository depends on the tier below it, never on the tier above it.

## Relationship to the wider programme estate

Zero-TAF is the trust discipline in a family of sibling programmes. Each remains the authority in its own layer; nobody copies anybody:

- **Agentic Operating Procedure (AOP)** — [agentic-operating-procedure](https://github.com/agentic-operating-procedure): the procedure discipline. AOP realises Zero-TAF as a profile — its authority check runs outside the model context (SEC-1/SEC-2), its credentials are issued after approval (SEC-3), its case record is append-only and tamper-evident (SEC-8), and its decision-rights ladder over five risk axes (ADR-0006) seeds our Tough Grades.
- **World Semantic Foundation (WSF)** — [World-Semantic-Foundation](https://github.com/World-Semantic-Foundation): foundational concepts. Zero-TAF specializes them for the trust domain (mandate, decision, delegation).
- **Enterprise Semantics (ES)** — [Enterprise-Semantics](https://github.com/Enterprise-Semantics): the canonical enterprise-concept registry and mapping assertions.
- **OpenDEA** — [technehub-labs](https://github.com/technehub-labs): digital enterprise architecture — guardrails, controls, digital identities, agent foundry catalogs that Zero-TAF binds to.
- **MAMA** — [Measuring-Automation-Managing-Autonomy](https://github.com/Measuring-Automation-Managing-Autonomy): measuring and managing autonomy; autonomy rungs align with Tough Grades.
- **Source Engineering** — [Source-Engineering](https://github.com/Source-Engineering): grounding AI-based decisions with source integrity; Zero-TAF decision evidence is a specialization of that grounding.

## Standards posture

We cite, never copy (ADR-ZTAF-0004): NIST (SP 800-207; agent-identity design tenets, 27 Oct 2026; AI Agent Standards Initiative), IETF (OAuth token exchange and chaining; SCITT RFC 9943; Transaction Tokens for Agents), OWASP (Agentic Top 10), CSA (Agentic Trust Framework), ISO/IEC 42001, MITRE ATLAS, and the open attestation standards OVERT and Proof-of-Control. We agree with the NIST ten tenets and claim nothing they assert — Zero-TAF is the **runtime binding**: mandates as verifiable artifacts, decisions as enforced events, evidence as third-party-verifiable records, grades as the output. Positioning claim-by-claim: [ztaf-landscape](https://github.com/Zero-TAF/ztaf-landscape).

## Licence

MIT across the estate.
