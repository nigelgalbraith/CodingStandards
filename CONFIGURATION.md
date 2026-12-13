
# Constants and Configuration Standards

These standards form part of the mandatory coding contract.


## 1. Separation of Responsibilities

Maintain the established distinction between:

- Fixed application constants.
- User-editable configuration.
- Runtime data.
- Internal implementation values.

Do not mix these responsibilities unnecessarily.


## 2. Constants Files

Constants files define:

- Tool definitions.
- Configuration requirements.
- Dependencies.
- Menu actions.
- Pipeline steps.
- Pipeline states.
- Shared values required by the pipeline.
- Initial runtime result values.

Constants files define application workflow.

Preserve the project's established constants structure.

Do not introduce executable orchestration into constants files
when the pipeline already provides that functionality.


## 3. JSON Configuration Files

JSON configuration files contain appropriate user-configurable
settings.

Examples include:

- Directory locations.
- Folder names.
- Timeouts.
- Backup naming.
- File extensions.
- File filters.
- Application preferences.

Use the existing configuration loading and validation mechanisms.

Do not introduce alternative configuration systems unnecessarily.

Configuration fields must have a genuine user-configurable purpose.

Do not expose internal implementation details as user settings
merely because they are represented by fixed values.


## 4. Runtime Data

Use the existing pipeline context and result storage mechanisms.

Runtime results must remain distinct from persistent user settings.

Do not write temporary execution state into user configuration
without an established requirement.

Preserve existing result names, types and structures.

Initial result values must match the expectations of the established
pipeline result handling mechanism.


## 5. Utility Module Values

Values used exclusively by an individual function should normally
be defined inside that function.

Shared implementation values may be defined at module level when
genuinely required by multiple functions.

Do not import application constants into utility modules.

Do not scatter identical definitions throughout the codebase.


## 6. Meaningful Constants

Do not create constants simply because a value remains unchanged
during execution.

A module-level constant is justified when:

- It represents a meaningful shared implementation value.
- Changing it provides a genuine maintenance benefit.
- It defines an extensible collection, mapping or validation structure.
- It centralises a value that must remain consistent across operations.

A collection may be defined at module level even when used by
only one function if it provides genuine extensibility.

Do not create unnecessary constants for:

- Fixed encoding names such as "utf-8".
- Fixed Boolean representations.
- Fixed protocol values.
- Single-use strings.
- Simple filesystem components.
- Values that cannot meaningfully change without changing their implementation.

Use direct literals where they make the code clearer.

Use lowercase names for local variables, even when their values
remain unchanged.

Do not blindly remove meaningful module constants or blindly
promote literals into constants.

Evaluate each value according to its actual purpose.


## 7. Configuration Changes

When a configuration field changes, examine:

- Constants definitions.
- Validation rules.
- Configuration files.
- Default or initial values.
- Pipeline argument references.
- Functions consuming the value.
- Configuration documentation.
- Existing configuration compatibility.

Do not rename configuration fields unnecessarily.

Do not change established field meanings without approval.

Identify dependent configuration and documentation changes before
supplying replacement files.


## 8. Configuration Security

Preserve existing path validation, input validation and safety
requirements.

Do not weaken validation to simplify configuration loading.

Do not include credentials, private machine-specific information
or other sensitive settings in public repository configuration.
