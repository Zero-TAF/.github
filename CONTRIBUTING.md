# Contributing to Zero-TAF

The programme is governed, not casual. Changes follow the ADR/CR discipline in [ztaf-governance](https://github.com/Zero-TAF/ztaf-governance).

## How change works

1. **Normative or estate change** (definitions, clauses, repositories, tiers): open a change request using `ztaf-governance/templates/cr-template.md`. Structural estate change — repository creation, retirement, renaming, tier reassignment — *is* a CR.
2. **Architectural decisions** land as ADRs (`ADR-ZTAF-NNNN`, `ztaf-governance/templates/adr-template.md`), Proposed first, Accepted by the owner.
3. **Editorial fixes** (typos, broken links, citation corrections) may go straight to pull requests; citation corrections should also be appended to the [corrections register](https://github.com/Zero-TAF/ztaf-landscape/blob/main/docs/corrections-register.md).

## Rules that apply to every contribution

- **Cite, never copy** (ADR-ZTAF-0004): external frameworks are referenced by publisher and URL with their own identifiers; programme reasoning is marked as such.
- **Confidence flags**: factual claims carry VERIFIED / PARTIAL / NOT FOUND and trace to the foundational research.
- **Identifiers are `ZT`-prefixed** and minted in `ztaf-foundations` only (ADR-ZTAF-0003). External concepts are cited by their own IDs; gaps are declared, never invented.
- **No external collaboration materials as sources** — all scenario content is built from first principles within Zero-TAF.
- **Waves gate scope**: Wave-1 repositories carry no normative clause text until `ztaf-spec` exists.

## Local versus pushed

Records are edited in the programme workspace, committed with clear messages, and pushed. Accepted records are never silently edited; they are superseded by new records.
