
# Documentation Standards

These standards form part of the mandatory coding contract.


## 1. Documentation Accuracy

Documentation must describe the actual implementation.

Do not document speculative features as existing functionality.

Do not assume proposed replacement code has been applied to the
repository.

Use the latest available source files when verifying documentation.

Preserve established project terminology, naming conventions and
architectural descriptions.


## 2. README Documentation

Maintain existing relevant README content.

Update the README when requested implementation changes affect:

- Application functionality.
- Menu actions.
- Target selection.
- Configuration.
- Pipeline definitions.
- Dependencies.
- Repository structure.
- Execution instructions.
- Validation procedures.
- Known limitations.

Do not remove unrelated documentation unnecessarily.

Do not introduce unrelated documentation changes during a focused
implementation correction.


## 3. Configuration Documentation

Preserve the project's established configuration documentation
structure.

Configuration documentation must match:

- Actual configuration fields.
- Field names.
- Expected value types.
- Validation requirements.
- Supported values.
- Valid examples.

Where JSON documentation files are used, preserve their established
structure and naming conventions.

Update affected documentation whenever configuration fields or
validation requirements change.


## 4. Pipeline Documentation

Pipeline examples must use the actual established pipeline fields
and execution mechanisms.

Document:

- Workflow ordering.
- Argument passing.
- Result storage.
- Relevant execution conditions.
- Target selection.
- Cancellation.
- Completion behaviour.

Do not document alternative pipeline syntax as supported when it
is not implemented.

Do not describe duplicate or removed execution workflows as
existing functionality.


## 5. Source Documentation

Preserve established:

- File headers.
- Section headings.
- Comment formatting.
- Function documentation.
- Docstring conventions.

Comments must accurately describe the corresponding implementation.

Do not introduce unnecessary comments that merely repeat obvious
code behaviour.


## 6. Defects and Limitations

Distinguish between:

- Confirmed implementation defects.
- Existing accepted limitations.
- Platform requirements.
- Unavailable runtime verification.

Do not knowingly introduce an avoidable regression and merely
document it as a limitation.

Documentation is not a substitute for correcting an implementation
defect.

When a documented defect is corrected, update the affected
documentation.

Do not leave obsolete warnings describing corrected behaviour.


## 7. Verification Documentation

Do not describe source inspection as execution testing.

Do not report successful syntax checks, module imports or runtime
tests unless they have actually been performed.

Clearly identify outstanding verification requirements.

Do not imply production readiness when the required operating-system
execution has not been verified.


## 8. Documentation Security

Do not include credentials, API keys, private network information,
generated backups or private machine-specific configuration in
public repository documentation.


## 9. Complete Replacement

When an updated documentation file is requested, provide the
complete replacement unless I explicitly request only a section.

Preserve all unaffected sections.

Do not provide abbreviated documents, omitted sections or
placeholders when a full replacement is requested.
