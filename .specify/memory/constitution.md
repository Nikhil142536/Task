<!--
Sync Impact Report
Version change: template placeholders → 1.0.0
Modified principles:
- [PRINCIPLE_1_NAME] → Simplicity First
- [PRINCIPLE_2_NAME] → User-Centric Design
- [PRINCIPLE_3_NAME] → Specification-Driven Development
- [PRINCIPLE_4_NAME] → Clear Separation of Concerns
- [PRINCIPLE_5_NAME] → Predictable Behavior
Added sections:
- Quality Constraints
- Development Workflow
Templates checked:
- .specify/templates/plan-template.md ✅
- .specify/templates/spec-template.md ✅
- .specify/templates/tasks-template.md ✅
Follow-up TODOs: none
-->

# Practice Constitution

## Core Principles

### Simplicity First
Every feature, interaction, and implementation MUST be as simple as possible and no simpler.
- Requirements MUST be narrowed until every element has a clear, user-facing purpose.
- Code SHOULD avoid unnecessary libraries, abstractions, or patterns that do not directly support the feature.
- Design decisions MUST favor clarity, readability, and maintainability over cleverness.

### User-Centric Design
The product experience MUST be intuitive and require the fewest possible steps.
- Labels, messages, and feedback MUST be clear and unambiguous.
- Success and failure states MUST be visible and communicated immediately.
- User decisions MUST drive the interface, not internal implementation preferences.

### Specification-Driven Development
Work MUST begin with written specifications and acceptance criteria.
- Every feature change MUST have an explicit requirement before coding starts.
- Specifications are the single source of truth for scope, behavior, and validation.
- Implementation MUST be guided by the spec, not by undocumented assumptions.

### Clear Separation of Concerns
UI, styling, and behavior MUST remain separate and independently testable.
- HTML/CSS MUST define structure and presentation; JavaScript MUST define behavior.
- Each component or module MUST own only one responsibility.
- Changes to one concern MUST have minimal impact on the others.

### Predictable Behavior
The same input MUST always produce the same output.
- Validation and error handling MUST be explicit and deterministic.
- No hidden state, implicit defaults, or non-obvious side effects are allowed.
- Results MUST be reproducible across equivalent environments.

## Quality Constraints
- Every feature MUST include measurable acceptance criteria before implementation.
- Performance and accessibility MUST be sufficient for the intended user journey, not over-optimized.
- Documentation MUST clearly explain behavior and how to verify it.

## Development Workflow
- Work MUST start with a written spec and end with review against this constitution.
- Every change MUST reference the relevant principle(s) in its acceptance criteria.
- Reviews MUST verify that implementation is minimal, user-centered, and deterministic.

## Governance
This constitution is the authoritative guide for design, implementation, and review.
- Amendments require a documented rationale and a follow-up review of affected work.
- New principles or workflow sections MUST trigger a MINOR version bump.
- Clarifications and wording improvements MUST trigger a PATCH version bump.
- Principle redefinitions or removals MUST trigger a MAJOR version bump.
- Every feature and workflow change MUST cite the applicable constitution version.
- Compliance reviews MUST confirm that each feature maps to at least one principle.

**Version**: 1.0.0 | **Ratified**: 2026-05-05 | **Last Amended**: 2026-05-05
