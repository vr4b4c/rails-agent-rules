## PR Sizing

Before writing any plan, assess the size and shape of the change.

### Thresholds

- **Small (ship as-is):** <300 lines changed, single subsystem, no DB schema changes
- **Split candidate:** >400 lines, OR touches 3+ subsystems, OR includes a risky DB migration *(drop column, rename column, NOT NULL without default, change column type)* — may remain a single PR if new behavior is wrapped in a Flipper flag
- **Must split:** any change that cannot deploy without coordinating with another unreleased branch

*(Subsystem = models, controllers, views, services, and external integrations.)*
*(300–400 lines: apply judgment; default to small unless other signals are present.)*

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
- Not require a coordinated deploy with another unreleased branch
  *(A coordinated deploy means two PRs must go live together or in tight sequence because one breaks production without the other — e.g., an API response change and the consumer of that change shipped in a separate PR.)*
- Maintain backward-compatible API contracts (old clients still work)
- Ship DB migrations before the app code that depends on them — never after
- Be rolled back independently if needed

If any item fails, re-split until all items pass.
