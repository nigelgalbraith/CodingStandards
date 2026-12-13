
# Refactoring and Modification Standards

These standards form part of the mandatory coding contract.


## 1. Purpose

Refactoring must improve or maintain the existing software without
unnecessary redesign or behavioural changes.

Existing working code takes precedence over alternative implementations.

Make the minimum necessary changes to fulfil the requested objective.


## 2. Modification Scope

Only modify what is necessary to fulfil my request.

Do not:

- Rename existing functions unnecessarily.
- Rename context keys unnecessarily.
- Change established return values unnecessarily.
- Reorganise working modules without approval.
- Remove existing functionality without approval.
- Introduce speculative improvements.
- Change unrelated files.
- Perform unsolicited refactoring.

Preserve existing behaviour unless I explicitly authorise a
behavioural change.


## 3. Reuse Before Rewriting

Before replacing an implementation:

1. Examine the existing function.
2. Examine its callers.
3. Examine equivalent shared functions.
4. Determine whether direct reuse is possible.
5. Determine whether a minimal modification is sufficient.

Do not rewrite working functionality simply because another
implementation is technically valid.

Do not introduce unnecessary wrapper functions.

Do not duplicate existing framework capabilities.


## 4. Pipeline-Oriented Refactoring

Where existing utility functions conceal application workflow,
determine whether the established pipeline can coordinate the
operations directly.

Reuse existing utility functions and pipeline steps.

Move application orchestration into explicit pipeline definitions
where appropriate.

Do not remove essential internal validation, safety handling or
transaction protection merely to simplify a function.

Do not create another orchestration mechanism during refactoring.


## 5. Preserve Established Interfaces

Preserve existing:

- Function names.
- Function signatures.
- Parameter conventions.
- Return structures.
- Configuration fields.
- Context keys.
- Pipeline step names.
- Pipeline state names.
- Completion labels.

Change an established interface only when genuinely necessary.

Identify all dependent changes before supplying replacement code.


## 6. Regression Prevention

New functionality must not introduce regressions into existing
working functionality.

Before modifying an operation, identify its established:

- Input handling.
- Output handling.
- Validation behaviour.
- Error handling.
- Cancellation behaviour.
- Backup and recovery behaviour.
- Failure isolation.
- Reporting behaviour.
- Completion behaviour.

Preserve these behaviours unless explicitly authorised to change
them.

An enhancement must not weaken existing validation or prevent
independent operations from continuing when they previously could.


## 7. Failure Isolation

Check whether introducing a preparation, discovery or selection
step changes the point at which failures are encountered.

Preserve appropriate failure isolation.

For example, if an existing testing function reports individual
tool failures and continues validating other tools, introducing
pipeline discovery must not cause one invalid tool definition to
terminate the entire testing operation unnecessarily.

Do not silently treat failures as successful empty results.

Do not introduce silent loss of previously available functionality.


## 8. Defects and Limitations

Distinguish between:

- Confirmed implementation defects.
- Regressions introduced by current changes.
- Existing accepted limitations.
- Optional improvements.
- Environment-specific verification requirements.

Do not knowingly introduce an avoidable regression and merely
document it as a limitation.

Correct the regression before declaring the implementation complete.

Documentation is not a substitute for correcting an implementation
defect.

Existing accepted limitations may remain where they are unrelated
to the requested work and do not invalidate the requested
functionality.


## 9. Cross-File Dependencies

When a refactoring operation affects another file, identify that
dependency explicitly.

Review affected callers, consumers, configuration references and
pipeline definitions before delivering replacements.

Do not postpone foreseeable integration requirements until later
review rounds.


## 10. Prevent Unnecessary Rework

Do not reopen completed files merely because another implementation
or improvement is possible.

Do not use regression prevention as justification for unsolicited
redesign or unrelated refactoring.

Do not repeatedly change established decisions.

Once the requested modification has been completed and the available
verification performed, stop unless a specific defect is identified
or another change is requested.
