
# Architecture Standards

These standards form part of the mandatory coding contract.


## 1. Established Architecture

Preserve the existing architecture of the project being maintained.

Do not introduce alternative frameworks, execution mechanisms or
architectural patterns without explicit approval.

Equivalent projects must maintain consistent architectural
responsibilities, even where implementation languages differ.


## 2. Separation of Responsibilities

### Loader

The loader is responsible for:

- Application discovery.
- Configuration loading.
- Dependency validation.
- Menu coordination.
- Pipeline execution.
- State machine coordination.
- General error and completion handling.

The loader must not contain application-specific workflow.

### Constants

Constants define application requirements, configuration, menu
actions, pipeline steps and pipeline states.

### Pipeline

The pipeline defines application workflow and execution order.

### Utility Modules

Utility modules implement individual operations required by the
pipeline.

### Configuration

Configuration supplies user-editable application settings.


## 3. Utility Functions

Each utility function must perform one meaningful, cohesive operation.

Functions should:

- Accept the information they require through arguments.
- Perform their defined operation.
- Return the resulting information.
- Allow the pipeline to determine what happens next.
- Remain reusable wherever practical.

Do not retrieve information inside a function when that information
can reasonably be retrieved by a preceding pipeline step and passed
as an argument.

Do not combine multiple independent operations into one function
merely for convenience.

Internal implementation details and essential safety checks may
remain inside a function when necessary to perform that function's
operation correctly.


## 4. Module Responsibilities

Each module must have a clearly defined responsibility.

| Module responsibility | Purpose |
|---|---|
| System utilities | Operating-system operations, command execution and environment path expansion |
| File utilities | Filesystem operations and validation |
| Registry utilities | Generic Windows registry operations |
| Service utilities | Generic Windows service operations |
| JSON utilities | JSON operations, configuration validation and backups |
| Data utilities | Generic data processing and comparison |
| Display utilities | User interaction and information display |
| ZIP utilities | Archive operations |
| State machine utilities | Generic pipeline validation and execution |
| Application-specific utilities | Genuine application-specific operations and data processing |

Preserve the established module names and naming conventions of each
project.

Do not place application-specific functionality inside generic
utility modules.

Do not duplicate functionality across modules.


## 5. Module-to-Module Dependencies

Avoid unnecessary dependencies between utility modules.

Before importing a function from another utility module, determine
whether the pipeline should call that function directly instead.

For example, do not create:

```python
def get_spool_files(path):
    return get_directory_files(path, [".spl", ".shd"])
```

The pipeline must call get_directory_files directly with the required
arguments.

Module-to-module dependencies are permitted when genuinely necessary
to implement a cohesive operation.

Examples include:

- Using an existing command execution function.
- Performing essential internal filesystem validation.
- Performing required internal safety checks.
- Protecting the integrity of an individual operation.

Dependencies must not conceal application orchestration.


## 6. No Unnecessary Wrapper Functions

Do not create functions that merely call another function with
predetermined arguments.

Examples include unnecessary application-specific wrappers for:

- Registry retrieval.
- Service start and stop.
- Directory listing.
- Path expansion.
- Settings navigation.
- Target selection.

Pass the required arguments directly through the pipeline.

A new function must have a meaningful purpose that cannot already
be achieved appropriately using existing functions.


## 7. Framework Reuse

Examine the existing framework before introducing new functionality.

Reuse existing:

- Loaders.
- State machines.
- Shared utility modules.
- Argument resolution mechanisms.
- Configuration validation.
- Dependency checking.
- Menu handling.
- Pipeline execution.
- Result handling.
- Error handling.

Do not modify the generic loader to solve an application-specific
problem that belongs in the application pipeline.

Any necessary framework extension must remain generic, reusable
and independent of application-specific logic.

Explain and obtain approval before introducing significant
architectural changes.


## 8. Readability

The architecture must remain straightforward to understand.

Prefer explicit functions, arguments, results and responsibilities.

Do not replace straightforward implementations with clever
abstractions, excessive comprehensions, unnecessary classes or
additional frameworks.

Do not optimise solely for the smallest number of lines.

A longer, readable implementation is preferable to a shorter
implementation that conceals application behaviour.
