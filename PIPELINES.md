
# Pipeline and State Machine Standards

These standards form part of the mandatory coding contract.


## 1. The Pipeline Is the Application Logic

The pipeline is responsible for:

- Determining execution order.
- Calling functions.
- Passing arguments.
- Storing returned values.
- Passing returned values into subsequent functions.
- Conditional execution.
- Preparation, validation and execution.
- Coordinating application operations.
- Determining completion states.

Utility modules must not duplicate orchestration already provided
by the pipeline.

If an operation can be performed by calling existing functions
sequentially through the pipeline, it must be implemented that way.

Do not move application workflow into utility functions.

Do not bypass the pipeline.

Do not create another orchestration mechanism.


## 2. Preserve the Existing Pipeline

The established pipeline implementation of the project being
modified is the source of truth.

Do not replace one project's established pipeline representation
with another project's representation merely to achieve syntactic
consistency.

Use the applicable language-specific standards for pipeline syntax.

Preserve:

- Existing pipeline fields.
- Context and configuration references.
- State names.
- Execution ordering.
- Completion labels.
- Execution conditions.
- Cancellation behaviour.
- Failure handling.
- Result storage.

Do not invent additional pipeline fields or execution mechanisms
without a genuine requirement and appropriate approval.


## 3. Explicit Data Flow

Returned values must flow explicitly through the pipeline.

Functions receive information through named arguments.

Functions return the information required by subsequent steps.

The pipeline stores results using its established result mechanism.

Subsequent steps receive those results through the existing context
or configuration reference mechanism.

Do not retrieve previously available information again unnecessarily.

Do not introduce hidden state to bypass explicit result passing.

Preserve the expected type and structure of stored values.

Check that empty, single and multiple results are handled correctly.


## 4. Reusable Pipeline Steps

Reuse existing pipeline step definitions wherever appropriate.

Do not create duplicate steps for operations that already exist.

Combined operations should reuse existing execution steps rather
than create new orchestration functions.

For example, a service restart pipeline should reuse the existing
stop and start operations where their behaviour is equivalent.

Do not introduce unnecessary intermediate pipeline groups.

Preserve established completion behaviour.


## 5. Existing Framework Capabilities

Before introducing any new function, pipeline field, configuration
field or execution mechanism:

1. Examine the existing loader.
2. Examine the existing state machine utilities.
3. Examine the existing shared modules.
4. Examine equivalent implementations in other available projects.
5. Determine whether existing functionality satisfies the requirement.

Reuse existing mechanisms even when an alternative implementation
appears more convenient.

Relevant existing capabilities include:

- Menu generation.
- Target discovery.
- Individual target selection.
- ALL target selection.
- Confirmation handling.
- Cancellation handling.
- Dependency validation.
- Configuration validation.
- Argument resolution.
- Pipeline execution.
- Result storage.
- Error reporting.
- Completion handling.

Extend existing functionality only where a genuine capability is
missing.


## 6. Menu Actions and Target Selection

Do not create separate menu actions or pipelines when an existing
selection mechanism can accommodate the required behaviour.

Do not duplicate execution logic simply to support different
selections.

Different input selections should use the same execution pipeline
wherever practical.

If an existing target selection function supports individual and
ALL selections, reuse that functionality.

Do not create separate Run All and Run Selected actions when the
existing selection mechanism already supports both.

The selection determines the input to the pipeline.

The pipeline determines the operation performed on that input.

Do not create multiple execution pipelines merely because the
number of selected targets differs.

Do not create a new selection function when an existing generic
selection function can display and return the required targets.

Do not confuse adding new application data with requiring a new
framework mechanism.


## 7. Execution Conditions

Use the established conditional execution mechanism.

Preparation, validation, backup and execution must occur in the
required order.

Failed or skipped prerequisite steps must not accidentally authorise
dependent operations.

Do not execute dependent destructive operations when backup or
validation requirements have not been satisfied.

Distinguish between:

- Empty results.
- Cancellation.
- Failure.
- Skipped execution.
- Successful completion.

Do not silently treat failures as successful empty results.


## 8. Explicit Workflow and Readability

The complete application workflow should be understandable by
reading its constants file and pipeline definitions.

A developer should not have to follow multiple layers of function
calls to understand which operations occur.

Prefer:

- Explicit pipeline steps.
- Explicit function arguments.
- Explicit returned values.
- Explicit execution conditions.
- Descriptive runtime context keys.
- Straightforward implementations.

A longer, readable pipeline is preferable to a shorter pipeline
that conceals application workflow inside utility functions.

Internal implementation logic may remain inside a function when
necessary to complete its defined operation.

Do not confuse internal implementation logic with application
orchestration.


## 9. Pipeline Compatibility

Before supplying modified pipeline definitions, verify:

- Referenced functions exist.
- Named arguments match function signatures.
- Required parameters are supplied.
- Optional parameters are used correctly.
- Referenced context and configuration values exist.
- Stored result destinations are defined.
- Returned values match subsequent function requirements.
- Referenced pipeline steps exist.
- Referenced pipeline states exist.
- Cancellation prevents dependent execution.
- Failure behaviour is preserved.
- Completion reporting accurately reflects execution.

Structural validation alone does not establish runtime correctness.
