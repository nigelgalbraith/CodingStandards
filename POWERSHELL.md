
# PowerShell Coding Standards

These standards apply to native PowerShell projects and PowerShell
components.

All common coding standards remain applicable.


## 1. Implementation Responsibilities

In native PowerShell projects, PowerShell is responsible for:

- Application logic.
- Data processing.
- Operating-system operations.
- Pipeline execution.
- State machine coordination.

The established PowerShell pipeline and state machine remain
responsible for application orchestration.

Do not introduce Python or another scripting language merely to
replace working PowerShell functionality.

When PowerShell is used by a Python-based project, preserve the
Python pipeline's responsibility for application orchestration.


## 2. Version Compatibility

Preserve the established PowerShell version requirements.

For WindowsTools projects targeting Windows PowerShell 5.1,
maintain Windows PowerShell 5.1 compatibility.

Preserve existing version requirement headers where applicable.

Do not introduce syntax, operators or commands requiring a newer
PowerShell version without approval.


## 3. Project Structure

Preserve established PowerShell project structures.

These may include:

- Loader scripts.
- Constants data files.
- Utility modules.
- JSON configuration files.
- JSON configuration documentation.

Use the established file naming conventions.

Preserve the responsibilities of generic and specialist utility
modules.


## 4. Naming and Formatting

Follow the established PowerShell coding style.

- Use Verb-Noun function names.
- Use lowercase local variable names.
- Preserve established parameter naming.
- Use consistent named arguments.
- Use uppercase script-level configuration constants.
- Use uppercase pipeline step and state names.
- Use consistent indentation.
- Preserve existing section headings.
- Do not include blank lines inside function bodies.
- Use single quotes for static strings where appropriate.
- Use double quotes for interpolated strings where appropriate.

Preserve established parameter declarations and return structures.

Do not rename existing functions or parameters unnecessarily.


## 5. Section Formatting

Preserve established section separators.

```powershell
# ==================================================
# SECTION NAME
# ==================================================
```

Preserve established subsection separators.

```powershell
# --------------------------------------------------
# SUBSECTION NAME
# --------------------------------------------------
```


## 6. Module Loading and Exports

Preserve the existing loader's module loading mechanism.

Use established explicit module exports.

Avoid unnecessary module-to-module imports.

Do not introduce alternative module loading frameworks.

When modifying a function, check all affected callers and module
exports.


## 7. Native Commands

Use native PowerShell commands directly through the pipeline wherever
practical.

Use existing shared utility functions when operations require:

- Additional validation.
- Data processing.
- Error handling.
- Backup protection.
- Recovery handling.

Do not create application-specific wrappers around existing generic
registry, service, filesystem or system functions.

Pass the required arguments directly through the pipeline.


## 8. Pipeline Structure

Preserve the existing PowerShell loader, state machine and constants
data files.

Use established structures, including:

- ACTIONS
- PIPELINE_STEPS
- PIPELINE_STATES

Use established execution step fields, where supported:

- Command
- Args
- Output
- Result
- StopOnEmpty

Use the existing configuration reference mechanism, including
@config references where supported.

Do not introduce Python-specific pipeline fields into native
PowerShell projects.

Preserve established target selection, argument resolution, result
storage and output handling mechanisms.


## 9. Pipeline Assembly

Reuse named execution steps when assembling pipeline states.

Example:

```powershell
'PIPELINE_STATES' = @{
    'RESTART' = @(
        'STOP_SERVICE'
        'START_SERVICE'
        'SHOW_SERVICE_STATUS'
    )
}
```

Do not create an additional orchestration function when existing
steps can provide equivalent behaviour through the pipeline.

Preserve established execution ordering and completion requirements.


## 10. Return Values

Preserve existing PowerShell output conventions.

Distinguish between:

- Returned data.
- Host display output.
- Error output.
- Empty results.
- Single results.
- Multiple results.

Ensure returned values match the expectations of subsequent
pipeline steps.

Preserve the existing result storage behaviour.

Do not introduce unintended output that interferes with stored
pipeline results.


## 11. Error Handling

Use terminating errors for administrative operations wherever
practical.

Preserve established error handling and recovery mechanisms.

Do not silently suppress operation failures.

Use internal try/catch/finally handling where necessary to protect
an individual operation.

Do not use internal error handling to conceal application workflow.

Preserve required backups, confirmations and validation before
destructive operations.


## 12. PowerShell Verification

Where the required PowerShell runtime is available, perform the
applicable syntax, module loading and execution checks.

Do not claim Windows PowerShell compatibility merely because code
has been inspected.

Do not treat successful execution under a different PowerShell
version or operating system as proof of Windows PowerShell 5.1
operational correctness.

Report unavailable operating-system dependencies and runtime
verification explicitly.
