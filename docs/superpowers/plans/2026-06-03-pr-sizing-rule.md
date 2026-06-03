# PR Sizing Rule Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Create `pr/sizing.md` — a self-contained agent rule file for PR sizing, referenced via `@` import from host project `AGENTS.md` files.

**Architecture:** A single markdown file with two sections: (1) Assess — thresholds and a Flipper flag modifier the agent checks before planning; (2) Verification gate — a checklist every proposed PR must pass before a plan is written. The file is plain prose/markdown with no external dependencies, designed to be inlined into agent context verbatim.

**Tech Stack:** Markdown only.

---

### Task 1: Create `pr/sizing.md`

**Files:**
- Create: `pr/sizing.md`

- [ ] **Step 1: Create the `pr/` directory and write the rule file**

Create `pr/sizing.md` with this exact content:

```markdown
## PR Sizing

Before writing any plan, assess the size and shape of the change.

### Thresholds

- **Small (ship as-is):** <300 lines changed, single subsystem, no DB schema changes
- **Split candidate:** >400 lines, OR touches 3+ subsystems, OR includes a risky DB migration *(drop column, rename column, NOT NULL without default, change column type)*
- **Must split:** any change that cannot deploy without coordinating with another unreleased branch

### Feature flags

A Flipper flag wrapping new behavior can reduce a split candidate to a single PR. It does not eliminate must-split conditions caused by DB schema changes or cross-branch deploy dependencies.

### When splitting

Produce:

1. A numbered list of PRs in deploy order
2. One sentence per PR explaining why it is independently safe to deploy
3. Any sequencing dependencies between PRs

---

### Verification gate

Before proposing a plan, verify each proposed PR can:

- Deploy to production standalone without breaking existing features
- Not require a coordinated deploy with another unreleased branch *(a coordinated deploy means two PRs must go live together or in tight sequence because one breaks production without the other — e.g., an API response change and the consumer of that change shipped in a separate PR)*
- Maintain backward-compatible API contracts (old clients still work)
- Ship DB migrations before the app code that depends on them — never after
- Be rolled back independently if needed

If any item fails, re-split until all items pass.
```

- [ ] **Step 2: Verify the file reads correctly**

Open `pr/sizing.md` and confirm:
- Both sections (Thresholds and Verification gate) are present
- The Flipper note appears under "Feature flags"
- The coordinated deploy explanation is in the gate item
- No broken markdown

- [ ] **Step 3: Commit**

```bash
git add pr/sizing.md
git commit -m "Add PR sizing rule"
```

---

### Task 2: Remove superseded draft

**Files:**
- Delete: `pr-strategy.md`

- [ ] **Step 1: Delete the root-level draft**

```bash
git rm pr-strategy.md
```

- [ ] **Step 2: Commit**

```bash
git commit -m "Remove pr-strategy.md draft, superseded by pr/sizing.md"
```
