
# Python Coding Standards

These standards apply to Python projects and Python components.

All common coding standards remain applicable.


## 1. Implementation Responsibilities

Python is responsible for application logic, data processing and
orchestration in established Python-based projects.

PowerShell, Bash and external operating-system commands should
perform the specific operating-system operations for which they
are required.

Do not move application orchestration into shell scripts when the
Python pipeline already provides that functionality.

Preserve the established Python version requirements.

Do not change the implementation language without approval.


## 2. Project Structure

Preserve established project and module naming conventions.

Common module responsibilities may include:

- system_utils.py
- file_utils.py
- registry_utils.py
- service_utils.py
- json_utils.py
- data_utils.py
- display_utils.py
- zip_utils.py
- state_machine_utils.py

Application-specific modules must contain genuine application-specific
operations.

Do not introduce new modules merely to wrap existing functionality.


## 3. Import Formatting

Use multiline parenthesised imports when importing multiple functions
from a module.

```python
from modules.file_utils import (
    build_directory_path,
    initialize_directory,
    assert_directory,
)
```

Use single-line imports when importing one function.

```python
from modules.system_utils import run_cmd
```

Separate module import groups with blank lines.

Preserve existing import organisation.

Avoid unnecessary module dependencies.


## 4. Function Formatting

- Use descriptive function names.
- Follow established snake_case naming conventions.
- Use lowercase local variable names.
- Preserve existing type annotation conventions.
- Preserve existing docstring conventions.
- Maintain consistent indentation.
- Do not include blank lines inside function bodies.
- Preserve existing section headings and comment formatting.
- Preserve established return structures.

Do not introduce unnecessary classes, wrappers or abstractions.


## 5. Pipeline Structure

Preserve the project's existing pipeline implementation.

Use the established pipeline fields:

- phase
- fn
- args
- when
- result

Use existing context and configuration references, including ctx
and meta, where supported by the project.

Returned values must flow through the pipeline.

Reuse existing pipeline step definitions wherever appropriate.


## 6. Pipeline Assembly

Assemble pipeline states directly using iterable unpacking.

```python
"pipeline": [
    *PREPARE_PATHS_PRE,
    *GET_CONFIGURATION_EXEC,
    *BACKUP_CONFIGURATION_EXEC,
],
```

Do not use list concatenation to assemble pipelines.

Do not introduce unnecessary intermediate pipeline groups.

Do not introduce lambda functions into constants files.

Preserve established completion labels and execution conditions.

Do not introduce PowerShell-specific pipeline fields into Python
projects merely to achieve syntactic consistency.


## 7. Operating-System Commands

Use existing command execution functions such as run_cmd.

Do not introduce unnecessary:

- Command builders.
- Placeholder substitution systems.
- Command execution wrappers.
- Alternative subprocess execution frameworks.
- External dependencies.

Pass required arguments explicitly.

Preserve existing error handling and return value conventions.

Use operating-system commands for their specific required operations,
not as an alternative application orchestration mechanism.


## 8. Implementation Simplicity

Prefer straightforward, readable Python implementations.

Do not replace established working code with clever abstractions,
excessive comprehensions or unnecessary classes.

Reuse existing shared functions before introducing additional
implementations.

Keep application workflow explicit in the pipeline.
