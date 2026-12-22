<!--
Sync Impact Report
- Version change: (unversioned template) → 1.0.0
- Modified principles: N/A (initial adoption; all placeholders replaced)
- Added sections: Technology Constraints, Development Workflow (filled)
- Removed sections: None
- Follow-up TODOs: None
-->

# Resume Website Constitution

## Core Principles

### I. Content-First Domain Models

Resume content (experience, portfolio/projects, skills) MUST be represented as explicit,
typed structures aligned with the domain outlined in project documentation. Presentation
components MUST consume data—they MUST NOT embed long-form copy as unstructured literals
when that content belongs in reusable models or data sources.

**Rationale**: A resume site succeeds when content is easy to update, consistent across
sections, and safe to refactor as the portfolio grows.

### II. Accessible, Semantic UI

User-facing markup MUST use semantic HTML, meaningful text alternatives for non-decorative
media, and keyboard-navigable interactive elements. External links that open new contexts
MUST be clearly indicated (e.g., `target="_blank"` with appropriate security attributes
where applicable). Styling MUST not remove focus indicators or hide essential content
from assistive technologies.

**Rationale**: Recruiters and visitors use diverse devices and assistive tech; accessibility
is a quality requirement, not an optional polish pass.

### III. Build Integrity (NON-NEGOTIABLE)

`npm run build` MUST succeed before any change is considered complete. TypeScript MUST
remain strict-compatible; type errors MUST be fixed rather than suppressed without documented
justification. `npm run lint` MUST pass with no new violations.

**Rationale**: The deployable artifact is a static Vite build; a green build and clean lint
are the minimum verifiable quality bar for this repository.

### IV. Performance by Default

The site MUST remain suitable for static hosting: prefer minimal JavaScript on critical
paths, optimize images used in the hero and portfolio, and avoid unnecessary runtime
dependencies. New libraries MUST be justified by clear capability gaps that cannot be met
with existing stack (React, Vite, Tailwind).

**Rationale**: Fast first paint and low bundle weight improve engagement and reflect
engineering discipline on a portfolio property.

### V. Simplicity and Incremental Delivery

Features MUST be delivered in the smallest vertical slice that meets the spec. Unused
template or demo code SHOULD be removed when it no longer serves the resume experience.
Abstractions (shared hooks, generic layout systems) MUST NOT be introduced until a second
concrete use case exists.

**Rationale**: YAGNI keeps the codebase maintainable for a single-owner portfolio project.

## Technology Constraints

The production stack for this repository is fixed unless amended via Governance:

- **Runtime**: React (current major as declared in `package.json`) with function components
- **Build**: Vite with TypeScript project references (`tsc -b` before production build)
- **Styling**: Tailwind CSS via the Vite plugin; component-level CSS only when Tailwind is
  insufficient
- **Linting**: oxlint via `npm run lint`
- **Hosting model**: Static assets from `vite build`; no server-side rendering requirement
  unless a future amendment adds it explicitly

Domain entities (Experience, Portfolio/Project, Skill) SHOULD map to TypeScript types or
modules under `src/` as they are implemented, matching the field shapes documented in
`README.md`.

## Development Workflow

1. **Spec-driven changes**: Non-trivial features MUST begin with a Spec Kit specification
   (`/speckit-specify`) and flow through plan and tasks before bulk implementation when
   using Spec Kit on this project.
2. **Local verification**: Before merge or handoff, run `npm run dev` for smoke checks,
   `npm run build`, and `npm run lint`.
3. **Constitution compliance**: Implementers MUST verify changes against Core Principles;
   exceptions REQUIRE a documented note in the feature spec or PR description.
4. **Data changes**: Updates to resume content or structure SHOULD be reviewable in diff
   form (typed data files or clearly scoped components), not scattered one-off edits.

When automated tests are added to the project, they SHOULD cover parsing/rendering of core
domain models and critical navigation; until then, build and lint gates remain mandatory.

## Governance

This constitution supersedes ad-hoc conventions for this repository. All substantive
changes MUST remain consistent with the principles above unless explicitly amended.

**Amendment procedure**

1. Propose changes via `/speckit-constitution` with rationale and version bump type.
2. Record ratification or amendment dates in the version line below.
3. Propagate impacts to active specs/plans as needed (template and workflow artifacts
   read this file at runtime).

**Versioning policy**

Constitution versions follow semantic versioning: MAJOR for breaking governance or
removed/redefined principles; MINOR for new principles or materially expanded guidance;
PATCH for clarifications and non-semantic wording.

**Compliance review**

Reviewers (or the author when working solo) MUST confirm build/lint success and check
accessibility and content-model alignment for UI changes before considering work complete.

**Version**: 1.0.0 | **Ratified**: 2025-12-22 | **Last Amended**: 2025-12-22