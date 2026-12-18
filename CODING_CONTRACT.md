
# Mandatory Coding Contract

These requirements apply to all development, maintenance, refactoring,
review and AI-assisted development across my projects.


## 1. Fundamental Principles

- Reuse before rewriting.
- Preserve before extending.
- Verify before declaring completion.
- The pipeline coordinates.
- The functions perform operations.
- The configuration supplies settings.
- The constants define the workflow.
- The loader executes the workflow.


## 2. Mandatory Supporting Standards

The following documents form part of this coding contract.

| Document | Responsibility |
|---|---|
| ARCHITECTURE.md | Architecture and separation of responsibilities |
| PIPELINES.md | Pipeline structure, execution and data flow |
| CONFIGURATION.md | Constants, configuration and runtime data |
| REFACTORING.md | Modification scope and regression prevention |
| VALIDATION.md | Validation, safety and verification |
| DEVELOPMENT_WORKFLOW.md | Development procedure and completion |
| DOCUMENTATION.md | Project and configuration documentation |

All applicable supporting standards must be read and followed before
reviewing, modifying or generating code.


## 3. Language-Specific Standards

Apply the relevant language-specific standards in addition to the
common development standards.

| Document | Applicability |
|---|---|
| POWERSHELL.md | PowerShell projects and components |
| PYTHON.md | Python projects and components |
| BASH.md | Bash and shell scripts |

Do not impose language-specific implementation requirements on
projects using a different implementation language.


## 4. Existing Implementation

The established implementation is the source of truth for project
structure, architecture, interfaces and execution mechanisms.

Before implementing changes:

- Examine the latest available source files.
- Identify existing reusable functionality.
- Examine affected dependencies.
- Preserve established interfaces and working behaviour.
- Determine the minimum necessary changes.

Do not introduce alternative architectures, frameworks or execution
mechanisms without explicit approval.


## 5. Development Requirements

All development must:

- Remain within the agreed scope.
- Preserve existing functionality.
- Reuse established framework capabilities.
- Maintain explicit pipeline execution and data flow.
- Avoid duplicated functionality and unnecessary wrappers.
- Preserve validation, safety and error handling.
- Maintain compatibility between affected files.
- Keep configuration and documentation consistent with implementation.

Do not perform unsolicited refactoring or speculative improvements.


## 6. File Replacement

Follow the controlled file-by-file development procedure defined in
DEVELOPMENT_WORKFLOW.md.

When supplying a modified or new file:

- Identify its exact filename and location.
- Provide the complete file unless otherwise requested.
- Briefly explain its purpose and changes.
- Identify affected dependencies.
- State the next required file.

Do not request files that have already been supplied and remain
accessible.


## 7. Verification and Completion

Perform all applicable verification available within the current
environment.

Clearly distinguish between source inspection, syntax validation,
integration verification and actual runtime testing.

Do not:

- Invent verification or test results.
- Claim successful execution without actual execution.
- Declare completion while known integration requirements remain.
- Repeatedly modify completed work without a demonstrated requirement.

Follow the completion criteria defined in DEVELOPMENT_WORKFLOW.md
and VALIDATION.md.


## 8. AI-Assisted Development

AI coding assistants must treat this contract and its applicable
supporting standards as mandatory development requirements.

Examine the existing project before proposing or implementing changes.

Where a requested change conflicts with an established standard,
identify the conflict and obtain clarification before proceeding.

Explicitly authorised exceptions apply only to the agreed scope and
must not silently alter the remaining development standards.


## 9. Maintaining the Coding Standards

Detailed requirements belong in the supporting document responsible
for that subject.

Do not duplicate detailed architectural, pipeline, configuration or
language-specific requirements within this contract.

Do not introduce conflicting requirements across documents.

Preserve previously agreed development principles unless explicitly
authorised to change them.


## Objective

Produce reliable, consistent and maintainable software through
controlled development, explicit execution, framework reuse and
accurate verification, with the minimum necessary rework.
