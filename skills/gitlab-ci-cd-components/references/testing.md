# Component Testing

- [1. Testing Strategy](#1-testing-strategy)
  - [1.1. Static Analysis](#11-static-analysis)
  - [1.2. Unit Testing](#12-unit-testing)
  - [1.3. Integration Testing](#13-integration-testing)
  - [1.4. Component Testing](#14-component-testing)
  - [1.5. Regression Testing](#15-regression-testing)
  - [1.6. Test Reports and Coverage](#16-test-reports-and-coverage)
- [2. Testing Matrix](#2-testing-matrix)
  - [2.1. Core Checks](#21-core-checks)
  - [2.2. Capability Checks](#22-capability-checks)
- [3. Commands](#3-commands)

## 1. Testing Strategy

Use the repository's existing tools when they cover the required behavior. Select one framework per purpose based on supported environments and isolation needs. Simple inline commands can be covered by job tests.

### 1.1. Static Analysis

| Language | Check           | Recommended Tooling                                                |
| -------- | --------------- | ------------------------------------------------------------------ |
| Shell    | Syntax          | `sh -n` for POSIX scripts or `bash -n` for Bash scripts.           |
| Shell    | Static analysis | [ShellCheck](https://www.shellcheck.net/) with the target dialect. |
| Shell    | Formatting      | [shfmt](https://github.com/mvdan/sh) with the matching language.   |
| Python   | Static analysis | [Ruff](https://docs.astral.sh/ruff/) with `ruff check`.            |
| Python   | Formatting      | `ruff format --check` or `black --check`.                          |
| Python   | Type checking   | mypy or Pyright where applicable.                                  |

### 1.2. Unit Testing

Run extracted scripts independently of GitLab. Exercise functions directly and invoke entry points as subprocesses to check arguments, standard streams, and exit codes.

| Language | Framework                                                   | Applicability                                            |
| -------- | ----------------------------------------------------------- | -------------------------------------------------------- |
| Shell    | [Bats-core](https://bats-core.readthedocs.io/en/stable/)    | Functions, CLI arguments, output, and status.            |
| Shell    | [ShellSpec](https://shellspec.info/)                        | Functions, mocks, and compatibility across shells.       |
| Python   | [pytest](https://docs.pytest.org/en/stable/)                | Parametrization, fixtures, mocks, and integration tests. |
| Python   | [unittest](https://docs.python.org/3/library/unittest.html) | Standard-library tests without additional dependencies.  |

Use deterministic fixtures and temporary directories. Isolate environment variables, filesystem state, network calls, subprocesses, and external services where practical. Cover success, boundaries, invalid arguments, missing dependencies, malformed data, and propagated failures.

### 1.3. Integration Testing

- Runtime Environment
  > Run the job commands, scripts, services, and tools in a clean workspace using the supported runtime. Verify executable paths, permissions, argument boundaries, environment variables, and exit codes.

- Execution Phases
  > Run setup and primary execution in the same shell. Start a fresh shell for supplementary work with only job variables and workspace files.

- Output Validation
  > Check file creation and apply [Report Validation](reports.md#13-report-validation). Repeat the run in the same workspace to detect stale output.

- Local Execution
  > Exercise local GitLab CI execution where supported. Record differences from GitLab Runner.

### 1.4. Component Testing

- Self-Inclusion
  > Include the component at `$CI_COMMIT_SHA` in `.gitlab-ci.yml`. Run the [testing matrix](#2-testing-matrix) in GitLab. Supply every required input.

  ```yaml
  include:
    - component: $CI_SERVER_FQDN/$CI_PROJECT_PATH/check-readme@$CI_COMMIT_SHA
  ```

- Consumer Compatibility
  > Use a representative consumer project on supported runners to detect accidental reliance on the component checkout. Verify authentication, artifact collection, and report ingestion where applicable.

- Pipeline Behavior
  > Check pipeline status, runner error settings, cancellation, and timeouts on supported GitLab and Runner versions. Exercise blocking failures in an isolated pipeline. Test supported non-blocking policies separately.

### 1.5. Regression Testing

- Defect Reproduction
  > Add a regression test at the lowest layer that reproduces each defect.

- Fixtures
  > Retain representative inputs and expected outputs for conversion, normalization, and validation. Compare repeated runs for deterministic output and stable identifiers where applicable.

- Backward Compatibility
  > Verify that existing inputs, defaults, report formats, and exit semantics retain their documented behavior.

### 1.6. Test Reports and Coverage

- Test Results
  > Prefer native JUnit XML or a maintained reporter. For Python, use `pytest --junitxml=junit.xml` to generate test results.

- Coverage
  > From the example component directory, add `--cov=scripts --cov-report=xml:coverage.xml` with [pytest-cov](https://pytest-cov.readthedocs.io/en/latest/reporting.html) or export Cobertura XML with [coverage.py](https://coverage.readthedocs.io/en/latest/commands/cmd_xml.html). Use uncovered branches to guide new test cases.

- Publication
  > Publish supported JUnit and meaningful coverage outputs through [GitLab report declarations](reports.md#19-unit-test-reports). Use project-relative paths. Preserve the test result and apply the [report failure policy](reports.md#15-failure-propagation) independently.

## 2. Testing Matrix

### 2.1. Core Checks

| Scenario      | Required Assertion                                                              |
| ------------- | ------------------------------------------------------------------------------- |
| Configuration | The smallest valid include resolves to the intended jobs and settings.          |
| Execution     | Success and failure produce the documented results and pipeline status.         |
| Isolation     | Unrelated consumer jobs, variables, and defaults retain their behavior.         |
| Compatibility | Supported GitLab versions and runners execute the component as documented.      |
| Security      | Access is limited to declared operations and sensitive data stays private.      |
| Regression    | Existing behavior is preserved and each fix has a regression test. |

### 2.2. Capability Checks

Apply the checks for each supported capability. Test external writes against isolated destinations.

| Capability         | Required Assertion                                                                                                       |
| ------------------ | ------------------------------------------------------------------------------------------------------------------------ |
| Inputs             | Defaults, overrides, and boundary values behave as documented. Missing required inputs and invalid combinations fail.    |
| Repeated inclusion | Distinct instances avoid job, cache, output, and destination collisions.                                                 |
| Rules              | Eligible, excluded, overlapping, and unmatched cases follow the policy for each mode.                                    |
| Dependencies       | Job order, artifact transfers, unavailable services, and optional producers follow the contract.                         |
| Scripts            | Argument boundaries are preserved and failures propagate according to policy.                                            |
| Distribution       | A clean consumer resolves the tested package without a component checkout.                                               |
| Outputs            | Files have the expected paths, content, and integrity. No stale or partial output remains.                               |
| Artifacts          | Publication, access, retention, and downstream retrieval match the documentation.                                        |
| External changes   | Writes reach the intended destination with the required permissions. Retries and failures behave as documented.          |
| Reports            | GitLab ingests valid and empty results. Missing, malformed, truncated, or incompatible required reports fail validation. |
| Producer status    | Success, findings, failed tests, and operational errors yield the expected status and report eligibility.                |
| Phase handoff      | Missing, stale, malformed, or incomplete state is rejected after setup failure, cancellation, or interruption.           |
| Processing         | Conversion and validation failures each produce diagnostics, respect blocking policy, and withhold invalid reports.      |
| Collection         | Valid reports survive failed tests, findings, and cleanup. Cleanup errors remain visible.                                |
| Independent jobs   | Producer failures, missing transfers, retries, and blocking or advisory processing follow the declared policy.           |
| Report views       | Supported views show expected aggregation, baseline comparisons, failed tests, and diff annotations.                     |

## 3. Commands

Discover commands in contributor documentation, CI jobs, task definitions, and package scripts. Prefer the repository's pinned tools and documented working directory. Select checks by purpose.

| Purpose        | Validation                                                                                                                                          |
| -------------- | --------------------------------------------------------------------------------------------------------------------------------------------------- |
| Syntax         | Parse YAML and run applicable language checks.                                                                                                      |
| Configuration  | Use [GitLab CI Lint](https://docs.gitlab.com/ci/yaml/lint/) on a consuming configuration. Inspect resolved includes, jobs, rules, and dependencies. |
| Implementation | Run isolated script tests and applicable regression fixtures.                                                                                       |
| Runtime        | Exercise the packaged implementation on the supported host or container runtime.                                                                    |
| Local pipeline | Preview and run representative jobs with a supported local runner when available.                                                                   |
| GitLab         | Verify self-inclusion, consumer behavior, permissions, and delivery in real pipelines.                                                              |
| Release        | Check the versioned reference and distribution path. Verify catalog publication when applicable.                                                    |

- Optional Make Integration
  > If the repository wraps `gitlab-ci-local`, confirm the targets exist before using them. For example, run `make cicd-gcl-list`, `make cicd-gcl-validate`, and `make cicd-gcl-preview` before `make cicd-gcl-run`. Use the project's equivalents elsewhere.

> [!NOTE]
> The CI Lint interface simulates a default-branch push. Test other supported pipeline sources separately. Local simulation cannot verify GitLab permissions, report ingestion, or release publication.
