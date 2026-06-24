# Skills

This repository is where agent skills that should be shared across repositories should go.

A skills belongs here when it captures a reusable workflow, convention, or operating procedure that is useful in more than one repository. Repository-specific skills should stay with the repository they apply to unless they can be generalized without losing important context.

## Respository layout

```text
.agents/
    skills/
        <skill-name>/
            SKILL.md
            scripts/        # optional helper scripts
            references/     # optional supporting docs
            assets/         # Optional bundled assets
```

Each skill lives in its own dictionary under `.agents/skills/`. The only required file for a skill is `SKILL.md` with YAML frontmatter containing at least:

- `name`: the kebab-case skill identifier
- `description`: what the skill does and when agents should use it

## Current skills

### Spec workflow

- `write-product-spec` - writes user-facing `PRODUCT.md` specs.
- `write-tech-spec` - writes implementation-oriented `TECH.md` specs.
- `spec-drivent-implementation` - guides the full spec-first workflow for substantial features.
- `implement-specs` - implements approved `PRODUCT.md` and `TECH.md` files while keeping specs and code aligned.

### Developement workflow

- `create-pr` - guidance for preparing and opening pull requests.
- `diagnose-ci-failures` - workflow for inspecting Github CI failures and producing a fix plan.
- `fix-errors` - guidance for fixing build, lint, formatting, and test failures.
- `resolve-merge-conflicts` - workflow and helpers script for resolving git conflicts with compact context.
- `review-pr` - produces structured PR review feedback from local diff artifacts.
- `check-impl-against-spec` - compare PR implementation changes against provided spec context during review.

### Investigation and descision-making

- `research` - delegates low signal-to-noise-ratio research work to subagents and returns distilled, evidence-backed findings.
- `cross-critique` - sharpens contested decisions by having agents critique one another's independent proposals before synthesis.

