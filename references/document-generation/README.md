# Document Generation Chain — BRD → FSD → SRS → TSD

Four strictly separated prompts, one shared methodology. Give each prompt file **verbatim** to
a coding agent (Claude Code, Cursor, Cline, or this session itself) when the deliverable is that
specific formal document — not a summary of it, the actual document.

| Prompt file | Produces | Answers |
|---|---|---|
| `brd-generation-prompt.md` | Business Requirements Document | What business behavior exists today? |
| `fsd-generation-prompt.md` | Functional Specification Document | How does the system currently implement that behavior? |
| `srs-generation-prompt.md` | Software Requirements Specification | What software behavior must survive migration? |
| `tsd-generation-prompt.md` | Technical Specification Document | How will it be migrated to Quarkus while preserving that behavior? |

## How this relates to the phase files

`../phase-0-discovery.md` through `../phase-4-validation.md` and `../governance-and-release.md`
govern **how the agent behaves while doing migration work** (what evidence to gather, what not to
silently fix, what needs sign-off). These four prompts are a different mode: **produce one
complete, formal document, output nothing else.**

- BRD/FSD/SRS generation is the formal-document version of Phase 0 (Reverse Engineering &
  Discovery). If the task is "understand what this service does," Phase 0 is enough. If the task
  is "produce the BRD," use `brd-generation-prompt.md`.
- TSD generation consolidates Phase 2 (assessment), Phase 3 (migration execution design), and
  parts of Phase 4 (testing/deployment strategy) into one formal deliverable, and adds structure
  those phase files don't have on their own: Migration Phase Plan, Migration Risk Matrix,
  Architecture Decision Records, and full BRD→FSD→SRS→TSD→Code→Test traceability.
- Do not treat TSD generation as a substitute for actually doing Phase 2–4 — it's the document
  that records those decisions, not the validation work itself.

## Shared rules across all four

- **Source of truth = actual implementation.** Docs, Jira, and class/method names are evidence,
  not ground truth. When sources conflict, document the conflict — never silently pick one.
- **Confidence tagging is mandatory** on every requirement/rule/behavior claim:
  `CONFIRMED` / `INFERRED` / `UNKNOWN` / `REQUIRES_CONFIRMATION`. Same four tiers used in
  `../../SKILL.md` — this is one methodology, not four different ones.
- **Never invent:** requirements, business rules, SLAs, performance targets, security
  requirements, or OpenRewrite recipes that haven't been verified to exist.
- **All diagrams are Mermaid.js.** No ASCII diagrams, ever, in any of the four documents.
- **Each prompt ends with "Output ONLY the completed document."** Don't add commentary, don't
  summarize, don't ask clarifying questions mid-generation — flag unknowns inside the document's
  own "Unknowns and Open Questions" section instead.

## ID prefix reference

`PTPLIA` = PT Prudential Life Indonesia. **This prefix is project-specific — if this skill is ever
reused for a different client/employer, replace it everywhere before generating documents, don't
leave it hardcoded from habit.**

| Document | Prefix | Used for |
|---|---|---|
| BRD | `PTPLIA-BR-XXX` | Business requirements |
| BRD | `PTPLIA-BRL-XXX` | Business rules |
| FSD | `PTPLIA-FR-XXX` | Functional requirements |
| FSD | `PTPLIA-FRL-XXX` | Functional rules |
| FSD | `PTPLIA-FEX-XXX` | Functional exceptions |
| SRS | `PTPLIA-SRS-FR-XXX` | Software functional requirements |
| SRS | `PTPLIA-SRS-NFR-XXX` | Non-functional requirements |
| SRS | `PTPLIA-SRS-IF-XXX` | Interface requirements |
| SRS | `PTPLIA-SRS-DR-XXX` | Data requirements |
| SRS | `PTPLIA-SRS-SEC-XXX` | Security requirements |
| TSD | `PTPLIA-MIG-XXX` | Migration decisions |
| TSD | `PTPLIA-ADR-XXX` | Architecture Decision Records |
| TSD | `PTPLIA-TEST-XXX` | Test cases |

Note `PTPLIA-FR` (FSD) and `PTPLIA-SRS-FR` (SRS) are deliberately distinct prefixes — don't
collapse them when cross-referencing, they belong to different documents in the chain.

## Traceability chain

```
PTPLIA-BR-001 (BRD)
      ↓
PTPLIA-FR-003 (FSD)
      ↓
PTPLIA-SRS-FR-007 (SRS)
      ↓
PTPLIA-MIG-012 (TSD)
      ↓
OrderService.java (actual code)
      ↓
PTPLIA-TEST-021 (test)
```

Every requirement should be walkable end-to-end through this chain. A requirement that dead-ends
(e.g., a BRD item with no corresponding FSD/SRS entry) is a gap — surface it, don't quietly drop it.
