
# Bash and Shell Scripting Standards

These standards apply to Bash scripts and shell components.

All applicable common coding standards remain mandatory.


## 1. Implementation Responsibilities

Preserve the established purpose of each shell script.

In Python-based projects, Bash should perform the specific
operating-system operations, entry-point handling or application
launching for which it is required.

The Python pipeline remains responsible for application orchestration.

Do not duplicate the Python pipeline in Bash.

Do not introduce another loader or execution mechanism when an
existing loader already provides the required functionality.


## 2. Existing Shell Implementations

Examine existing shell scripts before modifying them.

Preserve:

- Established shell compatibility.
- Operating-system compatibility.
- Existing command paths.
- Argument handling.
- Return values and exit behaviour.
- Error handling.
- Dependency requirements.

Do not rewrite existing working shell functionality merely because
another implementation is possible.


## 3. Operating-System Commands

Use existing command execution mechanisms.

Pass the required arguments explicitly.

Do not introduce unnecessary:

- Command builders.
- Placeholder substitution systems.
- Shell execution wrappers.
- Additional execution layers.
- External dependencies.

Do not duplicate functionality already provided by existing utility
modules or application pipelines.


## 4. Entry Scripts

Where an established shell script launches an application loader,
preserve that separation of responsibilities.

The entry script must not absorb application-specific pipeline logic.

Do not introduce unnecessary configuration loading or application
orchestration into a launch script.

Preserve the established entry-point behaviour.


## 5. Coding Style

Follow the existing shell script formatting and naming conventions.

Preserve:

- Existing script headers.
- Function naming.
- Variable naming.
- Constant naming.
- Indentation.
- Comment formatting.
- Argument conventions.

Do not introduce unrelated formatting changes.


## 6. Platform Compatibility

Preserve the project's established operating-system requirements.

Do not assume commands available on Linux are available on macOS.

Do not introduce operating-system-specific dependencies without
checking the target platform requirements.

Do not assume a successful shell syntax check establishes successful
execution on the target operating system.


## 7. Verification

Perform available shell syntax and execution checks where appropriate.

Distinguish between:

- Source inspection.
- Shell syntax validation.
- Command availability.
- Dependency availability.
- Actual target operating-system execution.

Do not claim successful macOS or Linux execution unless the relevant
execution has actually been performed.
