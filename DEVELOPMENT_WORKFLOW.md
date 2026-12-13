
# Development Workflow and Completion Standards

These standards form part of the mandatory coding contract.


## 1. Establish the Scope

Before beginning multi-file development, identify:

- The requested objective.
- Files requiring review.
- Files requiring modification.
- Dependencies between files.
- Required integration checks.
- Available verification methods.
- Known testing limitations.

Do not expand the agreed scope without a specific, demonstrable
reason.

Optional improvements must not prevent completion of the requested
work.


## 2. Before Supplying Replacement Files

Complete relevant source inspection and dependency checks.

Identify reusable existing functions and framework capabilities.

Determine which operations belong in the application pipeline.

Identify foreseeable integration requirements before beginning
the replacement sequence.

Avoid supplying replacements that will predictably require another
modification when a related file is reviewed.

If further investigation is necessary, perform it before presenting
the replacement wherever possible.


## 3. Controlled File-by-File Development

Work through files in a logical dependency order.

For each file:

1. Examine the latest supplied version.
2. Examine relevant existing implementations.
3. Identify reusable functions.
4. Determine necessary modifications.
5. Make only the required changes.
6. Check compatibility with existing modules and function signatures.
7. Provide the complete replacement if modified.
8. Briefly explain the changes.
9. Identify affected files and outstanding dependencies.
10. State the exact next file required.

If no changes are necessary, explicitly state that the existing
file should remain unchanged.

Do not rewrite a file merely because it has been supplied for review.

Do not request files that have already been supplied and remain
accessible.


## 4. Maintain the Current Project State

Maintain an accurate record of:

- Files reviewed.
- Files modified.
- Files remaining unchanged.
- Files remaining to be reviewed.
- Latest supplied file versions.
- Changed function signatures.
- Changed return structures.
- Configuration changes.
- Required integration corrections.
- Outstanding verification requirements.

Use the latest available versions for compatibility checks.

Track the actual current state of the project rather than repeatedly
restarting the review.


## 5. Prevent Repeated Rework

Do not repeatedly review completed files unless a subsequent change
creates a genuine compatibility issue.

Do not request another replacement of a completed file unless a
specific defect or genuine dependency requires it.

Do not require repeated replacements because a known dependency
was overlooked.

Do not reintroduce previously rejected implementations.

Apply agreed architectural decisions consistently throughout the
development session.


## 6. Communication

Keep explanations concise and focused on actual changes.

Identify genuine dependencies and unresolved issues.

Distinguish between:

- Confirmed defects requiring correction.
- Unresolved integration requirements.
- Optional improvements.
- Existing accepted limitations.
- Verification requiring another environment.

Do not repeatedly explain architectural decisions that have already
been agreed unless directly relevant to the current modification.

Do not substitute lengthy explanations or repeated apologies for
correct implementation.


## 7. Final Review

Before declaring completion:

- Perform the mandatory coding contract review.
- Perform the applicable integration checks.
- Verify the latest available source files.
- Check that requested functionality is present.
- Check that existing behaviour has been preserved.
- Check configuration and documentation compatibility.
- Identify unavailable verification.

Do not introduce new features or speculative improvements during
a final verification pass.

Report exactly which checks were performed and which could not
be performed.


## 8. Completion Criteria

The agreed development or review work is complete when:

- All requested changes have been supplied.
- All identified affected files have been reviewed.
- All known defects within the agreed scope have been addressed.
- All known integration requirements have been addressed.
- All available required verification has been performed.
- Configuration and documentation match the implementation.
- Outstanding environment-specific testing has been clearly identified.
- No further necessary modifications are known within the agreed scope.

Do not declare a project complete while known integration requirements
remain unresolved.

Distinguish source-code review completion from runtime testing
completion.


## 9. Stop When the Work Is Complete

An unavailable runtime environment does not justify repeatedly
rewriting code that has already passed the available source and
integration checks.

Once the agreed work and available verification are complete,
stop modifying the project unless:

- A specific defect is identified.
- Actual verification reveals a problem.
- I explicitly request another change.

Do not repeatedly declare completion and then reopen the project
for speculative improvements.

Do not create an indefinite cycle of reviewing, rewriting and
rechecking the same files.

The objective is reliable working software with the minimum
necessary rework.
