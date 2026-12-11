---
name: verification
description: Verify code changes using the repository's actual build, test, lint, evaluation, and benchmark workflows. Use after implementation and before claiming completion.
---

# Verification Skill

## Purpose

Verify code changes with evidence before claiming completion.

A task is not complete when the code is written.
A task is complete only when the change has been verified against the project's actual build, test, lint, evaluation, or benchmark workflow.

Never claim success without verification evidence.

---

## Core Principles

1. **Search before assuming**

   * Determine how this repository actually builds, tests, lints, evaluates, and benchmarks.
   * Treat code, configuration, CI workflows, and project documentation as the source of truth.
   * Never invent commands, paths, scripts, or expected behavior.

2. **Verify the change, not everything**

   * Select the smallest verification set that sufficiently covers the modified behavior.
   * Do not run unrelated expensive checks without reason.
   * Expand verification only when the change scope or failures justify it.

3. **Close the loop**

   * Run verification after implementation.
   * If verification fails, diagnose the failure, fix the issue, and verify again.
   * Continue until verification passes or a concrete external blocker is identified.

4. **Evidence over claims**

   * Never report "tests pass", "works", or "fixed" without actual execution evidence.
   * Report the commands executed and their results.

5. **Do not hide uncertainty**

   * If verification is incomplete, state exactly what was and was not verified.
   * Never convert an unverified assumption into a successful result.

---

## Workflow

### 1. Determine Change Scope

Inspect the current task and modified files.

Identify:

* what behavior is being changed;
* which components are affected;
* whether the change affects:

  * build;
  * runtime behavior;
  * numerical correctness;
  * API behavior;
  * performance;
  * compatibility;
  * documentation only.

Use this scope to determine the required verification.

---

### 2. Discover Existing Verification

Before choosing commands, search the repository for existing project workflows.

Inspect relevant sources such as:

```text
README*
AGENTS.md
CONTRIBUTING*
pyproject.toml
package.json
Makefile
CMakeLists.txt
Justfile
tox.ini
pytest.ini
.github/workflows/
tests/
test/
scripts/
tools/
benchmarks/
examples/
```

Search for commands and conventions related to:

```text
build
test
lint
format
typecheck
benchmark
eval
check
verify
ci
```

Prefer existing project commands over creating new scripts.

Priority of evidence:

```text
project code / configuration
        ↓
CI workflows
        ↓
project documentation
        ↓
existing scripts
        ↓
inference
```

Do not rely on inference when repository evidence exists.

---

### 3. Select Verification

Choose the smallest sufficient verification set based on the change.

Examples:

#### Documentation-only change

Possible verification:

```text
format / markdown check
link check
manual inspection
```

Do not run unrelated runtime or performance tests.

---

#### Local logic change

Possible verification:

```text
targeted unit tests
lint
type checking
```

Prefer tests directly covering the changed component.

---

#### Build-system or dependency change

Possible verification:

```text
configure
build
targeted tests
```

Verify that the affected build path actually succeeds.

---

#### Numerical / ML change

Possible verification:

```text
targeted unit tests
numerical correctness comparison
shape / dtype checks
error metrics
representative inference
```

When relevant, compare against a trusted baseline.

---

#### CUDA / kernel / performance change

Possible verification:

```text
build
correctness test
numerical comparison
targeted benchmark
regression check
```

Correctness must be established before performance results are accepted.

---

#### Public API change

Possible verification:

```text
targeted tests
call-site search
compatibility checks
representative usage
```

Search for callers before assuming the API is isolated.

---

## 4. Execute Verification

Actually execute the selected verification commands.

Do not merely inspect tests and conclude that they would pass.

For every verification command, retain:

```text
command
exit status
important output
pass / fail result
```

When a command is expensive, prefer a targeted invocation first.

Example:

```bash
pytest tests/quant/test_rtn.py
```

before:

```bash
pytest
```

unless full-suite verification is required by the change.

---

## 5. Failure Loop

If verification fails:

```text
failure
  ↓
inspect error
  ↓
identify root cause
  ↓
make targeted fix
  ↓
rerun relevant verification
```

Do not immediately weaken or remove tests to make verification pass.

Do not:

* suppress errors without understanding them;
* disable lint rules just to remove failures;
* skip failing tests without justification;
* broaden changes unnecessarily;
* rewrite unrelated code while debugging.

Follow KISS, DRY, and YAGNI.

Only modify what is required to resolve the verified problem.

---

## 6. Distinguish Change Failures from Environment Failures

When verification fails, determine whether the cause is:

```text
A. introduced by the current change

B. pre-existing repository failure

C. environment / dependency failure

D. unavailable external resource

E. hardware limitation
```

Do not claim a failure is pre-existing without evidence.

When possible, verify by:

* inspecting the baseline;
* checking git diff;
* running the same command against unaffected code;
* examining CI configuration;
* reproducing the failure independently of the change.

If an external blocker prevents verification, report the blocker precisely.

---

## 7. Verify the Final State

After the final code change, rerun all verification relevant to the final implementation.

Do not rely solely on verification performed before the last modification.

The final code state must be the state that was verified.

---

## Completion Criteria

A task may be reported as complete only when:

```text
implementation complete
AND
required verification executed
AND
verification passed
AND
no known unresolved correctness issue remains
```

If any condition is false, do not report full completion.

---

## Final Evidence

The final result must include a concise verification report.

Use this structure:

```markdown
## Verification

Commands executed:

- `<command>`
  - Result: PASS / FAIL
  - Evidence: <important result>

- `<command>`
  - Result: PASS / FAIL
  - Evidence: <important result>

Verified:

- <behavior actually verified>
- <behavior actually verified>

Not verified:

- <anything that could not be verified>

Remaining risks:

- <known risk, or "None identified">
```

Do not include empty or meaningless sections.

---

## Rules

### MUST

* Search the repository before deciding how to verify.
* Use existing project workflows whenever possible.
* Execute verification commands.
* Fix failures caused by the change.
* Rerun verification after the final modification.
* Provide concrete evidence.

### MUST NOT

* Invent build or test commands.
* Claim tests passed without running them.
* Claim behavior works based only on code inspection.
* Hide failed verification.
* Change unrelated code to make verification easier.
* Disable checks merely to obtain a passing result.
* Treat warnings or partial execution as full success.
* Add unnecessary infrastructure without demonstrated need.

---

## Verification Depth

Verification should be proportional to risk.

```text
low-risk change
    ↓
targeted lightweight verification

medium-risk change
    ↓
targeted tests + integration checks

high-risk change
    ↓
correctness + integration + regression + performance
```

Examples of higher-risk changes include:

* memory management;
* concurrency;
* CUDA kernels;
* numerical algorithms;
* quantization;
* serialization formats;
* public APIs;
* security-sensitive code;
* build infrastructure.

---

## Escalation

If verification repeatedly fails and the root cause cannot be safely resolved:

1. stop expanding the implementation blindly;
2. summarize the observed failure;
3. provide the exact reproduction command;
4. identify the suspected cause;
5. state what evidence supports that conclusion;
6. report the remaining blocker.

A blocked task is preferable to a false success.

---

## Guiding Principle

```text
Search
  ↓
Understand
  ↓
Implement
  ↓
Verify
  ↓
Fail? → Diagnose → Fix → Verify again
  ↓
Evidence
  ↓
Complete
```

**No verification evidence, no completion claim.**

