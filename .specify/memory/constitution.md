<!--
Sync Impact Report:
Version change: 0.0.0 (initial) → 1.0.0
List of modified principles:
  - Code Style: New
  - Testing: New
  - Architecture: New
  - Error Handling: New
  - Documentation: New
Added sections:
  - Core Principles (detailed)
  - Governance (detailed)
Removed sections:
  - None
Templates requiring updates:
  - .specify/templates/plan-template.md: ⚠ pending
  - .specify/templates/spec-template.md: ⚠ pending
  - .specify/templates/tasks-template.md: ⚠ pending
  - .specify/templates/commands/*.md: ⚠ pending
Follow-up TODOs:
  - TODO(RATIFICATION_DATE): If original ratification date is different, update accordingly.
-->
# Python Project Constitution

## Core Principles

### I. Code Style
Python 3.12+ MUST be used. All code MUST be fully typed with type hints. Google-style docstrings MUST be used for all documentation.

### II. Testing
100% test coverage MUST be achieved. A Test-Driven Development (TDD) approach (Red-Green-Refactor) MUST be followed rigorously.

### III. Architecture
All components MUST adhere to a modular design. No function or method body MUST exceed 50 lines of code.

### IV. Error Handling
Bare 'except' clauses are forbidden. All error handling MUST use explicit error types.

### V. Documentation
Every public function and method MUST include a docstring detailing its arguments (Args), return values (Returns), and any exceptions it may raise (Raises).

## Additional Constraints

## Development Workflow

## Governance
This constitution supersedes all other project practices. Amendments require thorough documentation, explicit approval from project architects, and a clear migration plan for any breaking changes. All Pull Requests (PRs) and code reviews MUST verify compliance with these principles. Unjustified complexity is forbidden.

**Version**: 1.0.0 | **Ratified**: 2025-11-27 | **Last Amended**: 2025-11-27
