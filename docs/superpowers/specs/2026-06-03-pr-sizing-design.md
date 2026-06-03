# PR Sizing Rule — Design Spec

**Date:** 2026-06-03
**Status:** Approved

## Overview

A rule file (`pr/sizing.md`) for the `rails-agent-rules` repo that agents load via `@` import from a host project's `AGENTS.md`. It tells an agent how to size and split PRs before writing a plan.

## Delivery mechanism

The repo is used as a git submodule. Host projects reference individual files:

```
@agent-rules/pr/sizing.md
```

The file is inlined into agent context at read time — it must be fully self-contained prose/markdown with no external dependencies.

## File location

`pr/sizing.md` — establishing `<topic>/<file>.md` as the directory convention for this repo.

## Structure: two sections

### Section 1 — Assess

Run before writing any plan. Establishes thresholds and the Flipper modifier.

**Thresholds:**
- Small (ship as-is): <300 lines changed, single subsystem, no DB schema changes
- Split candidate: >400 lines, OR touches 3+ subsystems, OR includes a risky DB migration *(destructive or irreversible: drop column, rename column, NOT NULL without default, change column type)*
- Must split: any change that cannot deploy without coordinating with another unreleased branch

**Flipper modifier:** a Flipper flag wrapping new behavior can reduce a split candidate to a single PR. It does not eliminate must-split conditions caused by DB schema changes or cross-branch deploy dependencies.

**When splitting, the agent must produce:**
- A numbered list of PRs in deploy order
- One sentence per PR explaining why it is independently safe to deploy
- Any sequencing dependencies between PRs

### Section 2 — Verification gate

Before proposing a plan, each proposed PR must pass all items:

1. Deploys to production standalone without breaking existing features
2. Does not require a coordinated deploy with another unreleased branch *(a coordinated deploy means two PRs must go live together or in tight sequence because one breaks production without the other — e.g., an API response change and the consumer of that change)*
3. Maintains backward-compatible API contracts (old clients still work)
4. DB migrations ship before the app code that depends on them — never after
5. Can be rolled back independently if needed

If any item fails, re-split until all items pass.

## What was considered and dropped

- **Rails-specific sizing rules** (migration as automatic split signal, `schema.rb` conflict sequencing, service/concern boundary splits, route isolation, gem additions) — all dropped. The universal thresholds cover the real risks; Rails-specific signals introduced complexity without clear team value.
- A dedicated "Rails augmentations" section — dropped for the same reason.
