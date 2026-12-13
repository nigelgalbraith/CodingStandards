
# Validation, Safety and Verification Standards

These standards form part of the mandatory coding contract.


## 1. Preserve Existing Safety Mechanisms

Preserve existing validation, error handling, backup and recovery
mechanisms.

Do not remove safety checks merely to simplify code.

Use existing validation functions instead of inventing duplicate
validation logic.

Preserve established confirmation requirements for destructive
operations.


## 2. Backup and Recovery

Ensure that:

- Required backups are successfully created before dependent operations.
- Required backups are verified before dependent destructive operations.
- Failed backup operations prevent dependent destructive operations.
- Failed or skipped prerequisite steps cannot accidentally authorise execution.
- Recovery failures are reported accurately.
- Existing recovery mechanisms are preserved.

Do not report successful completion when required protection or
recovery operations have failed.

Internal safety checks and transaction protection may remain inside
a function when necessary to preserve the integrity of its operation.


## 3. Result and Failure Handling

Distinguish between:

- Empty results.
- Cancelled operations.
- Failed operations.
- Skipped operations.
- Successfully completed operations.

Returned values must match the expectations of subsequent pipeline
steps.

Do not silently suppress failures.

Do not treat failures as successful empty results.

Do not report completion when required operations have failed or
have not been performed.


## 4. Cross-File Integration Before Delivery

Review affected files and their dependencies before supplying
replacement code.

Verify where applicable:

- Function names and signatures.
- Named arguments.
- Required and optional parameters.
- Parameter compatibility.
- Return values and structures.
- Module imports and exports.
- Configuration references.
- Configuration validation rules.
- Initial result values.
- Stored result destinations.
- Pipeline step references.
- Pipeline state references.
- Menu action references.
- Target selection compatibility.
- Conditional execution requirements.
- Error propagation.
- Cancellation behaviour.
- Completion behaviour.
- Configuration documentation.

Identify dependent changes before beginning file-by-file replacement.

Do not postpone foreseeable integration checks until all replacement
files have been supplied.


## 5. Dependency Verification

When a function signature changes, identify all affected callers.

When a return structure changes, identify all affected consumers.

When a configuration field changes, identify all affected constants,
validation rules, configuration files and documentation.

When a pipeline step changes, identify all pipeline states that
reuse that step.

When a shared function changes, examine its use across affected
applications.

Check the complete affected execution path, not merely the individual
modified function.

Trace:

1. User or configuration input.
2. Target discovery and selection.
3. Argument resolution.
4. Function execution.
5. Returned values.
6. Result storage.
7. Subsequent argument passing.
8. Error and cancellation handling.
9. Completion reporting.

Do not assume that individually valid files are automatically
compatible when combined.


## 6. Verification Categories

Clearly distinguish between:

- Source-code inspection.
- Syntax validation.
- Import validation.
- Function signature verification.
- Configuration validation.
- Pipeline compatibility verification.
- Automated testing.
- Integration testing.
- Actual operating-system execution.

Only claim a verification or test has been completed when it has
actually been performed.

Reading code is not execution testing.

A successful syntax check does not establish runtime compatibility.

A successful pipeline preview does not establish operational
correctness.


## 7. Repository Verification

When a complete repository archive is supplied for verification,
inspect the actual archive contents.

Do not assume replacement code previously supplied in the conversation
has been applied correctly.

Use the latest actual source files as the basis for final verification.

Where applicable, verify:

- Archive integrity.
- Repository contents.
- Referenced files.
- Required modules.
- Configuration syntax.
- Configuration field compatibility.
- Configuration documentation.
- Pipeline references.
- Pipeline argument compatibility.
- Pipeline result passing.
- Menu action compatibility.
- Existing functionality preservation.
- Agreed feature requirements.

When reporting changes between repository versions, compare the
actual versions.

Do not report file counts, comparison results, syntax results,
validation results or compatibility results without performing the
corresponding checks.


## 8. Verification Accuracy

Clearly identify whether verification is based on:

- Supplied source files.
- Proposed replacement code.
- Actual executed software.

Do not invent test results.

Do not present illustrative or assumed results as actual verification
results.

A check that cannot be performed must be reported as unverified,
not passed.

Identify limitations arising from unavailable:

- Source code.
- Dependencies.
- Operating systems.
- Language runtimes.
- Testing environments.

Do not claim an application is production-ready merely because its
individual files have been reviewed.

Do not introduce tests or testing frameworks unless requested or
approved.


## 9. Final Verification

Perform all applicable verification genuinely available within the
current environment.

Do not introduce unrelated modifications while performing checks.

Where a dependency cannot be verified, identify it explicitly.

Report:

- Checks performed.
- Results obtained.
- Confirmed defects.
- Corrections required.
- Checks that could not be performed.
- Remaining operating-system or runtime verification.

Distinguish completion of source-code review from completion of
runtime testing.
