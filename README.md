
# Coding Standards

Mandatory development standards for maintaining consistent, reliable
and reusable software across my projects.

These standards apply to:

- TestingTools.
- AutomationTools.
- MacOSTools.
- WindowsTools.
- Other projects using my established development architecture.


## Fundamental Principles

- Reuse before rewriting.
- Preserve before extending.
- Verify before declaring completion.
- The pipeline coordinates.
- The functions perform operations.
- The configuration supplies settings.
- The constants define the workflow.
- The loader executes the workflow.


## Development Standards

| Document | Responsibility |
|---|---|
| CODING_CONTRACT.md | Mandatory universal development requirements |
| ARCHITECTURE.md | Architecture and module responsibilities |
| PIPELINES.md | Pipeline structure and execution |
| CONFIGURATION.md | Constants, configuration and runtime data |
| PYTHON.md | Python development standards |
| POWERSHELL.md | PowerShell development standards |
| BASH.md | Bash and shell scripting standards |
| REFACTORING.md | Modification scope and regression prevention |
| VALIDATION.md | Validation, safety and verification |
| DEVELOPMENT_WORKFLOW.md | Development procedure and completion |
| DOCUMENTATION.md | Project and configuration documentation |


## Applying the Standards

The coding contract is the mandatory starting point.

All common development standards apply regardless of implementation
language.

Language-specific standards apply when working with the corresponding
language.

### Common Standards

- CODING_CONTRACT.md
- ARCHITECTURE.md
- PIPELINES.md
- CONFIGURATION.md
- REFACTORING.md
- VALIDATION.md
- DEVELOPMENT_WORKFLOW.md
- DOCUMENTATION.md

### Python Projects

Apply all common standards and PYTHON.md.

Apply POWERSHELL.md or BASH.md when the project uses those languages
for operating-system operations or entry scripts.

### PowerShell Projects

Apply all common standards and POWERSHELL.md.

Do not apply Python-specific syntax or implementation requirements
to native PowerShell projects.

### Bash Projects

Apply all relevant common standards and BASH.md.

Preserve the established responsibilities of shell scripts within
the project.


## AI-Assisted Development

When using an AI coding assistant, provide access to this repository
and the existing project source files.

The following instruction applies:

Read CODING_CONTRACT.md and all applicable supporting standards
before reviewing, modifying or generating code.

Treat these standards as mandatory requirements.

Examine the existing implementation before proposing changes.

Preserve the established architecture and working functionality.

Do not claim compliance, successful verification or completed testing
without performing the necessary checks.


## Existing Projects

The established implementation of each project is the source of truth.

These standards define common architectural principles without
requiring identical implementation syntax across different languages.

Do not redesign existing working projects merely to achieve superficial
consistency.


## Maintaining the Standards

Update the document responsible for the relevant requirement.

Do not duplicate language-specific rules in common standards.

Do not introduce conflicting requirements across documents.

Changes to these standards must preserve previously agreed development
principles unless explicitly authorised.


## Objective

Produce reliable, consistent and maintainable software efficiently,
without unnecessary redesign, duplicated functionality or repeated
development rework.
