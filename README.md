# SCRMS

Security, Compliance & Resilience Management System (SCRMS) skill assets based on SCF Council SCRMS v2026.1.

This repository provides:
- A reusable skill definition for SCRMS-aligned guidance.
- Prompt-ready command files for common SCRMS workflows.
- Reference documentation for risk governance, domain requirements, and defensible evidence.

## What This Repository Is For

Use this repository to support practical SCRMS activities such as:
- Running structured SCRMS gap assessments.
- Building or reviewing a Living Control Set (LCS).
- Creating risk-prioritized cybersecurity roadmaps.
- Planning defensible evidence collection and CISO defensibility documentation.
- Performing deep-dive analysis for any of the 33 SCRMS domains.

## SCRMS Concepts Covered

The included content is organized around key SCRMS concepts:
- MCR (Minimum Compliance Requirements)
- DSR (Discretionary Security Requirements)
- MSR (Minimum Security Requirements = MCR + DSR)
- LCS (Living Control Set)
- Due Diligence and Due Care
- Defensible Evidence (Annex 3)
- CISO Planning for Resistance (Annex 4)

## Repository Layout

```text
SCRMS/
  SKILL.md                      # Primary skill definition and framework guidance
  scrms.skill                   # Packaged skill artifact
   commands/
    scrms-assess.md             # Structured SCRMS gap assessment workflow
    scrms-domain.md             # Domain-specific deep dive workflow
    scrms-evidence.md           # Defensible evidence planning workflow
    scrms-lcs.md                # Living Control Set build/review workflow
    scrms-roadmap.md            # Tiered SCRMS roadmap generation workflow
  references/
    domains.md                  # 33 SCRMS domain requirements + SCF mappings
    defensible-evidence.md      # Annex 3/4 evidence and CISO defensibility guidance
    risk-governance.md          # ERM/CDPRM/TPRM, materiality, and LCS governance
```

## Quick Start

1. Open and review `SKILL.md` for the full SCRMS model context.
2. Choose a command in ` commands/` based on your goal:
- `scrms-assess.md` for a maturity and gap snapshot.
- `scrms-lcs.md` to define MCR/DSR/MSR and material controls.
- `scrms-roadmap.md` to produce strategic, operational, and tactical objectives.
- `scrms-evidence.md` to build an Annex 3/4 evidence program.
- `scrms-domain.md` for domain-specific guidance.
3. Use the files under `references/` to ground outputs in SCRMS terminology and control mappings.
4. Capture outputs as formal working artifacts (assessment report, LCS doc, roadmap, evidence plan).

## Typical Workflow

1. Establish context and obligations (industry, geography, legal/regulatory/contractual scope).
2. Build baseline requirements (MCR + DSR = MSR) and define LCS.
3. Assess current state across the 9 SCRMS principles and key domains.
4. Prioritize remediation based on risk and materiality.
5. Build defensible evidence and executive reporting artifacts.
6. Reassess on a PDCA cadence to keep the LCS and roadmap current.

## Command Output Expectations

Each command file is designed to produce structured output suitable for governance and audit workflows, including:
- Executive summaries
- Gap tables
- Prioritized remediation actions
- Domain or control mappings
- Evidence inventories and scorecards

## Notes

- This repository is content-first and does not include runtime scripts.
- The ` commands/` directory name currently includes a leading space; keep this in mind when referencing paths in tooling.
- For official framework language, consult the SCF Council SCRMS publication cited in `SKILL.md`.

## License and Use

Use these materials according to your organization policies and applicable licensing terms for associated methodology content.
