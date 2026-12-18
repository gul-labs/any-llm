<!-- owner-policy-bootstrap: conditional on owner-directed work -->

## Policy scope

Owner-directed tasks inherit the owner's supplied current global policy and configured resolver. If that policy packet or loader is unavailable, stop and obtain it; do not infer permissions from old memory. While unresolved, perform no live Google generative calls, credential disclosure, spending, deployment or destructive actions. Other contributors follow this self-contained public project contract without needing the owner's private installation. Automated verification uses fixtures/stubs; live provider calls require explicit authorization under the applicable policy.
<!-- /owner-policy-bootstrap -->

# Complete project contract

Owner-wide policy is inherited from the host. This document owns project-specific requirements. Historical global defaults quoted by project material do not override the current shared policy or its recorded scoped exceptions.

## Original AGENTS.md project requirements

# Project Instructions

## P0 Engineering Rule: No Legacy Compatibility

This codebase is greenfield until this rule is explicitly revised by the owner.

- Backward compatibility is not a design constraint.
- Do not add compatibility shims, deprecated aliases, legacy adapters, migration
  helpers, feature flags, or fallback code paths to preserve old behavior.
- Delete legacy, dead, transitional, and compatibility code instead of wrapping
  it.
- Prefer the cleanest current contract even when it is breaking.
- If a plan or review proposes keeping old behavior "for compatibility," treat
  that as a P0 blocker and revise the design.
- Migration documentation may explain the new contract, but it must not introduce
  legacy APIs or compatibility layers.

## Private working files

This repository is public. Plans, probe output, and notes that name a host
project, a customer, production data, or local paths go in `.private/`
(gitignored), never under `docs/`. Public design records (`DECISIONS.md`,
`SPEC.md`, `docs/`) describe hosts generically.

## No live Gemini / Google API calls

Inherited from the host's shared owner policy and its canonical domain authorities. Read those current sources; do not redefine them in this project.

## Retained scoped owner restriction

The no-legacy rule below is part of this public project contract and remains binding for this repository. Owner-local distribution records do not expand its scope to other repositories.

Any-LLM only: backward compatibility is not a constraint until explicitly revised by the owner. Do not preserve legacy APIs, deprecated aliases or compatibility shims. This project rule does not apply to other repositories.
