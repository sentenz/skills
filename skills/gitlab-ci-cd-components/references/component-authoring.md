# GitLab Component Authoring

Detailed implementation guidance for reusable GitLab CI/CD components.

> [!NOTE]
> Load this reference when creating a component, designing or testing scripts, changing its public input contract, converting tool output into a GitLab report, or checking catalog publication readiness.

- [1. Project Layout](#1-project-layout)
  - [1.1. Single-File Component](#11-single-file-component)
  - [1.2. Directory-Based Component](#12-directory-based-component)
  - [1.3. Repository Structure](#13-repository-structure)
- [2. Template Contract](#2-template-contract)
  - [2.1. Specification](#21-specification)
  - [2.2. Component Context](#22-component-context)
- [3. Input Contract](#3-input-contract)
  - [3.1. Types and Constraints](#31-types-and-constraints)
  - [3.2. Required Inputs](#32-required-inputs)
  - [3.3. Common Input Groups](#33-common-input-groups)
- [4. Job Contract](#4-job-contract)
  - [4.1. Identity and Execution Environment](#41-identity-and-execution-environment)
  - [4.2. Dependencies](#42-dependencies)
  - [4.3. Scripts](#43-scripts)
  - [4.4. Rules](#44-rules)
  - [4.5. Script Distribution](#45-script-distribution)
- [5. Shell and Data Safety](#5-shell-and-data-safety)
  - [5.1. Scalar Values](#51-scalar-values)
  - [5.2. Array Values](#52-array-values)
  - [5.3. Paths and Secrets](#53-paths-and-secrets)
  - [5.4. Failure Propagation](#54-failure-propagation)
- [6. Report Integration](#6-report-integration)
  - [6.1. Report Selection](#61-report-selection)
  - [6.2. Generation and Conversion](#62-generation-and-conversion)
  - [6.3. Report Validation](#63-report-validation)
  - [6.4. Artifact Publication and Lifecycle](#64-artifact-publication-and-lifecycle)
  - [6.5. Failure Propagation](#65-failure-propagation)
  - [6.6. Format-Specific Guidance](#66-format-specific-guidance)
  - [6.7. Code Quality Reports](#67-code-quality-reports)
  - [6.8. Execution Patterns](#68-execution-patterns)
    - [6.8.1. Supplementary Processing](#681-supplementary-processing)
    - [6.8.2. Mandatory Processing](#682-mandatory-processing)
    - [6.8.3. Independent Jobs](#683-independent-jobs)
- [7. README Contract](#7-readme-contract)
  - [7.1. Project Layout](#71-project-layout)
    - [7.1.1. Directory-Based Component](#711-directory-based-component)
    - [7.1.2. Single-File Component](#712-single-file-component)
  - [7.2. Details](#72-details)
  - [7.3. Component](#73-component)
    - [7.3.1. Usage](#731-usage)
    - [7.3.2. Inputs](#732-inputs)
    - [7.3.3. Outputs](#733-outputs)
  - [7.4. Prerequisites](#74-prerequisites)
    - [7.4.1. Resources](#741-resources)
    - [7.4.2. Authentication](#742-authentication)
    - [7.4.3. Permissions](#743-permissions)
- [8. Testing Strategy](#8-testing-strategy)
  - [8.1. Static Analysis](#81-static-analysis)
  - [8.2. Unit Testing](#82-unit-testing)
  - [8.3. Integration Testing](#83-integration-testing)
  - [8.4. Component Testing](#84-component-testing)
  - [8.5. Regression Testing](#85-regression-testing)
  - [8.6. Test Reports and Coverage](#86-test-reports-and-coverage)
- [9. Testing Matrix](#9-testing-matrix)
  - [9.1. Core Checks](#91-core-checks)
  - [9.2. Capability Checks](#92-capability-checks)
- [10. Release Readiness](#10-release-readiness)
  - [10.1. Versioning and Distribution](#101-versioning-and-distribution)
  - [10.2. CI/CD Catalog Publication](#102-cicd-catalog-publication)

## 1. Project Layout

Select the layout from the component's implementation requirements rather than directory
convention alone.

### 1.1. Single-File Component

Use one YAML file when the published component has no supporting implementation files accompanying it.

```plaintext
templates/
└── scanner.yml
```

Consumers address this component as `scanner`.

### 1.2. Directory-Based Component

Use a directory when tests, scripts, container definitions, configuration, or dedicated documentation belong with the component implementation.

```plaintext
templates/
└── scanner/
    ├── template.yml
    ├── Dockerfile
    ├── README.md
    ├── scripts/
    │   ├── run.sh
    │   └── convert_report.py
    └── tests/
        ├── test_run.bats
        ├── test_convert_report.py
        └── fixtures/
```

This example shows development sources. Follow repository conventions for shared modules, tests, fixtures, and image build contexts. Omit unused directories and languages.

> [!NOTE]
> GitLab publishes only `template.yml` from this directory as the consumer-facing configuration. Neighboring files remain available to the component project's own pipeline but are not bundled for consumer pipelines. See [Script Distribution](#45-script-distribution).

### 1.3. Repository Structure

A component project intended for catalog release should follow a clear structure to separate templates, documentation, and other supporting files.

- Component Layout
  > Organize the repository to clearly separate templates, documentation, and other supporting files.

  ```plaintext
  ├── templates/
  │   ├── scanner.yml
  │   └── publisher/
  │       ├── template.yml
  │       └── README.md
  ├── LICENSE.md
  ├── README.md
  └── .gitlab-ci.yml
  ```

- Component Name
  > GitLab permits letters, numbers, underscores, hyphens, and periods in component names.

- Naming Convention
  > Prefer lowercase kebab-case names for repository consistency.

- Release Lifecycle
  > A project can contain multiple components, but all of them share one release lifecycle. Create a separate project when independent versioning is required.

## 2. Template Contract

Start with the [minimal working component](../SKILL.md#32-component-specification). Describe the result consumers can observe. Keep the public specification separate from generated jobs. Add context fields only when execution depends on them.

### 2.1. Specification

- Self-Containment
  > Components cannot use `spec:include`. Declare public inputs directly in the first YAML document.

- Description
  > Explain the component's effect, not only the external tool it invokes.

- Interpolation
  > Use `$[[ inputs.<name> ]]` in generated configuration, not in the input contract that declares the input.

- Size
  > Keep the `spec` section below the GitLab catalog limit of 256 KiB.

- Global Configuration
  > Do not define global `default`, `workflow`, `include`, or other pipeline-wide configuration. Such keywords can affect the consumer's other jobs.

### 2.2. Component Context

- Component Context
  > Declare only the component metadata used by the job. A reference can be mutable. Use the component SHA for revision identity.

  ```yaml
  spec:
    component: [name, reference]
  ---
  component-metadata:
    variables:
      COMPONENT_NAME: $[[ component.name ]]
      COMPONENT_REF: $[[ component.reference ]]
    script:
      - printf '%s %s\n' "$COMPONENT_NAME" "$COMPONENT_REF"
  ```

- Version Fallback
  > `component.version` has a value for a published catalog version. Branch and commit references leave it empty. Use the following fallback for a display label when `version` and `reference` are declared.

  ```yaml
    variables:
      COMPONENT_ID: $[[ component.version | default(component.reference) ]]
  ```

## 3. Input Contract

Inputs form the public application programming interface.

> [!WARNING]
> Treat compatibility changes as release changes rather than local cleanup. Renaming an input, changing its type, narrowing its options, or changing a default can break consumers.

### 3.1. Types and Constraints

- Types
  > Define the types of inputs that the component accepts and any constraints on their values.

  | YAML Value              | Input Type | Example Default |
  | ----------------------- | ---------- | --------------- |
  | Text                    | `string`   | `test`          |
  | True or false           | `boolean`  | `false`         |
  | Whole or decimal number | `number`   | `5`             |
  | Ordered values          | `array`    | `[]`            |

- Constraints
  > Use `options` for a closed set of allowed values.

  ```yaml
      schedule:
        type: string
        options: ["never", "only", "always"]
        default: never
        description: "Controls whether the job runs in scheduled pipelines."
  ```

  > [!NOTE]
  > Do not constrain open values such as image references, project paths, file patterns, or tool arguments with `options`.

### 3.2. Required Inputs

An input without `default` is required by the component.

```yaml
    target:
      type: string
      description: "The repository-relative path to process."
```

> [!NOTE]
> Require an input when no safe universal value exists. Document its source and security
classification.

> [!WARNING]
> Never use this mechanism for a password or token. Credentials belong in masked, protected, or scoped CI/CD variables.

### 3.3. Common Input Groups

Select groups from the component's behavior. The names below are examples. Expose a setting only when a consumer needs to control it.

| Group          | Example Inputs            | Decision                                |
| -------------- | ------------------------- | --------------------------------------- |
| Identity       | `job`, `job_prefix`       | How are instances distinguished?        |
| Execution      | `stage`, `tags`, `image`  | Where and when can the job run?         |
| Configuration  | `config_file`             | Which settings apply and in what order? |
| Behavior       | `mode`, `dry_run`         | Which operation should run?             |
| Resources      | `target`, `service_url`   | Which files or services are used?       |
| Dependencies   | `needs` or `dependencies` | Which jobs or files are required?       |
| Outputs        | `output_path`, `format`   | What is delivered and where?            |
| Failure Policy | `allow_failure`           | Which failures block the pipeline?      |
| Participation  | `rules`, `schedule`       | Which pipeline events include the job?  |

## 4. Job Contract

### 4.1. Identity and Execution Environment

- Job Identity
  > Namespace jobs and hidden templates. If multiple instances can run together, provide a unique name or prefix for each and check output paths, cache keys, and external destinations for collisions.

- Runner Selection
  > Identify supported executors, operating systems, architectures, interpreters, network access, and required services. Use tags when needed to select eligible runners. Verify the actual runtime on each supported executor.

- Host Execution
  > For shell executors, document host prerequisites and check them before changing the workspace. Do not rely on a job image to provision the host.

- Container Execution
  > Pin the image by digest where supported. Verify platform, shell, entry point, installed tools, and filesystem permissions. Document exceptions to immutable pinning. Override an entry point only when necessary for the runner to execute the job.

### 4.2. Dependencies

Record each dependency's source, compatible version, permissions, availability, and failure behavior. Minimize coupling to other jobs and consumer infrastructure.

| Dependency     | Guidance                                                                                                                               |
| -------------- | -------------------------------------------------------------------------------------------------------------------------------------- |
| Component      | Prefer the same revision for local components. Pin external components to an exact release or SHA.                                     |
| Execution      | Use stage order when sufficient. Add `needs` for explicit ordering. Use `needs:optional` only when the job can run without the producer. |
| Artifact       | With `needs`, set `artifacts` for each upstream job. Otherwise use `dependencies` to restrict downloads from earlier stages. |
| Runtime        | Declare interpreters, tools, modules, and packages in the [runtime contract](#45-script-distribution).                                 |
| Infrastructure | Document runner capabilities, services, storage, and readiness checks.                                                                 |
| External       | Identify registry or API endpoints, authentication, timeouts, and safe retry behavior.                                                 |
| Development    | Isolate formatters, test frameworks, and build tools from the distributed runtime.                                                     |

Avoid combining `needs` and `dependencies` in one job. This example waits for two jobs but downloads artifacts only from `build`. Use these names only when the pipeline provides them.

```yaml
needs:
  - job: build
    artifacts: true
  - job: verify
    artifacts: false
```

### 4.3. Scripts

Start with the tool's native flags, output formats, and exit codes. Skip custom conversion when the native report meets the [target contract](#6-report-integration).

- Inline Commands
  > Keep straightforward setup and sequential CLI calls in the template when job tests cover the behavior. Choose [execution phases](../SKILL.md#421-execution-phases) according to the documented status policy.

- Shell
  > Use Shell to initialize the environment, prepare directories, invoke tools, and coordinate their statuses. For a reusable sequence, let `run.sh` validate arguments and call functions. Keep reusable functions in a sourceable file when sourcing the entry point would execute the job.

- Python
  > Prefer Python when correctness depends on parsing records, normalizing paths, computing fingerprints, validating schemas, or handling complex branches. In `convert_report.py`, separate a function such as `convert(records)` from `main(argv)`. Guard execution with `if __name__ == "__main__":` so tests can import the module without running the CLI.

- Extraction
  > Extract substantial, repeated, or independently testable behavior when a standalone interface simplifies verification. A small parser may warrant extraction even when a longer list of independent commands stays inline. Call a single executable directly when a wrapper adds no orchestration.

- Interface
  > Document required arguments, environment variables, working directory, files, standard streams, dependencies, and exit codes. Map GitLab settings to that interface in the job. Keep pipeline context out of reusable functions. Send diagnostics to standard error and reserve standard output for documented results.

### 4.4. Rules

1. Identify supported sources and conditions, such as merge requests, tags, branch pushes, schedules, or downstream pipelines. Omit custom rules when the default job behavior meets the contract.
2. Define inclusion, exclusion, manual execution, and blocking policy for each relevant case. Order narrow exceptions before broader matches. If no rule matches, GitLab omits the job.
3. If consumer rules are accepted, specify whether they replace or extend defaults. Prepend them only when consumers may override later conditions. Test overlaps and avoid introducing duplicate push and merge request pipelines.

For example, a job limited to scheduled runs and default-branch pushes can use the following rules.

```yaml
rules:
  - if: '$CI_PIPELINE_SOURCE == "schedule"'
  - if: '$CI_PIPELINE_SOURCE == "push" && $CI_COMMIT_BRANCH == $CI_DEFAULT_BRANCH'
```

For the optional [schedule input example](#31-types-and-constraints), `never` excludes schedules, `only` excludes other sources, and `always` adds schedules to the otherwise eligible sources. Test each supported mode against the documented fallback.

### 4.5. Script Distribution

- Runtime Contract
  > Declare supported interpreter versions, Shell dialect (POSIX `sh` or Bash), CLI versions, and libraries. Match local and test environments to the runner and image. Invoke Bash explicitly for Bash features. Prefer preinstalled, pinned dependencies and the Python standard library. Justify additional interpreters against portability and maintenance costs.

- Container Image
  > Copy only the runtime scripts, modules, and required resources into a versioned image. For example, install both scanner scripts under `/opt/scanner/` and invoke `sh /opt/scanner/run.sh` from the job. Resolve the converter from its installed location and write reports under the consumer checkout. Pin the tested digest where supported.

- Immutable Reference
  > When an image is unsuitable, fetch a versioned bundle from the component project by immutable identifier. Verify its digest against a trusted pinned value before execution. Document network access and minimum permissions. Fail on retrieval or integrity errors. Never assume the consumer's `$CI_COMMIT_SHA` identifies the component revision.

- Build and Promotion
  > Build from the same sources exercised by unit tests. Install test frameworks, linters, and coverage tools separately in a development environment or test stage unless the delivered job itself requires them. Test the final package without mounting development sources, then promote that exact artifact. Do not maintain a second inline copy.

## 5. Shell and Data Safety

GitLab resolves component inputs before the runner executes commands. Every configurable input is consumer-controlled, so unsafe interpolation must not become executable shell syntax.

### 5.1. Scalar Values

Map scalar inputs to job variables. Validate allowed values, required files, permissions, and executables before use. Reject unexpected options or use `--` before positional arguments where supported.

```yaml
  variables:
    TARGET: $[[ inputs.target ]]
  script:
    - test -f "$TARGET"
    - tool process -- "$TARGET"
```

> [!NOTE]
> Quote variables at the command boundary. Do not concatenate untrusted values into a command string or pass them to `eval`.

### 5.2. Array Values

Keep native arrays in array-valued YAML fields. For a CLI that needs repeated flags, use a documented serialization. This example assumes a string input containing JSON and a runtime with `jq`. It rejects line breaks and null bytes that cannot survive the line-oriented argument loop.

```yaml
variables:
  EXCLUDE_JSON: $[[ inputs.exclude_json ]]
script:
  - |
    exclude_file="$(mktemp)" || exit $?
    trap 'rm -f "$exclude_file"' EXIT
    printf '%s\n' "$EXCLUDE_JSON" | jq -rs '
      if length == 1 and (.[0] | type == "array" and
        all(.[]; type == "string" and (test("[\r\n\u0000]") | not)))
      then .[0][] else error("Expected one array of single-line strings") end
    ' > "$exclude_file" || exit $?
    set -- scan
    while IFS= read -r pattern; do
      set -- "$@" --exclude "$pattern"
    done < "$exclude_file"
    tool "$@" -- "$CONTEXT_PATH"
```

Prefer a native tool option when available. For more complex validation, use a Python module and pass an argument list to [subprocess.run](https://docs.python.org/3/library/subprocess.html) with `shell=False`. Check the return code explicitly or use `check=True` when every non-zero status is an error.

### 5.3. Paths and Secrets

- Paths
  > Quote paths and check the required file type, readability, and destination permissions.

- Create Parent Directories
  > Create required directories before writing outputs.

- Normalize or Reject Paths
  > Normalize or reject paths that escape the repository when output must be repository-relative.

- Prevent Overwrites
  > Prevent output paths from overwriting credentials, executables, or unrelated project files.

- Credential Management
  > Keep credentials in masked and protected CI/CD variables.

- Secret Handling
  > Do not declare secrets as inputs, print environment dumps, enable command tracing for secret arguments, or copy credentials into artifacts.

- Principle of Least Privilege
  > Grant only the roles and token scopes needed for the documented operation.

### 5.4. Failure Propagation

- Setup and Execution
  > GitLab runs `before_script` and `script` together in one shell. Check prerequisites before starting the producer. Capture its status immediately. Name the failing step and resource in diagnostics without exposing sensitive data.

- Shell Boundaries
  > [Job execution](https://docs.gitlab.com/ci/jobs/job_execution/) starts `after_script` in a new shell with the working directory reset. Reestablish paths from `$CI_PROJECT_DIR`. Do not rely on prior exports, functions, aliases, directory changes, or installations outside the workspace. Persist only necessary state as data in job-owned files. Never source a status file.

- Error Policy
  > By default, a failing or timed-out [after_script](https://docs.gitlab.com/ci/yaml/#after_script) leaves a successful job successful. Check [runner configuration](https://docs.gitlab.com/ci/runners/configure_runners/) for `AFTER_SCRIPT_IGNORE_ERRORS=false`, which can make errors blocking. Verify the effective policy before relying on supplementary processing.

- Interruption
  > Expect `after_script` on normal completion and `script_failure`. Other failures can bypass it. Cancellation during setup or execution can trigger it on supported versions. Check `CI_JOB_STATUS` for cancellation and require a completed handoff before processing. A job timeout normally skips this phase. Budget `RUNNER_SCRIPT_TIMEOUT` and `RUNNER_AFTER_SCRIPT_TIMEOUT` within the job timeout, leaving time for uploads.

- Cleanup
  > Diagnose cleanup failures separately. Remove only owned scratch files and retain validated outputs until collection. If cleanup must affect success, check it in the main execution path. Provide independent recovery for resources that can outlive an interrupted job.

## 6. Report Integration

### 6.1. Report Selection

Use the [GitLab Reports table](../SKILL.md#5-gitlab-reports) to choose the consumer-facing result. Check the [report type reference](https://docs.gitlab.com/ci/yaml/artifacts_reports/) for the target GitLab version and tier. Record the producer, accepted format, project-relative path, expected GitLab view, and behavior on failure or empty results. Keep unsupported diagnostics as ordinary artifacts.

### 6.2. Generation and Conversion

- Producer
  > Prefer the tool's native report, then a maintained reporter or converter. Use [custom scripts](#43-scripts) only for remaining compatibility gaps. Keep logs separate from machine-readable data and avoid intermediate files unless needed for validation or diagnostics.

- Normalization
  > Preserve source meaning, including test outcomes, measurement units, locations, and classifications. Normalize only as the destination requires. Document mappings, keep identifiers stable, and use deterministic ordering where order has no meaning. Reject missing or ambiguous required values with an actionable diagnostic.

- Data Safety
  > Follow [Paths and Secrets](#53-paths-and-secrets). Check embedded logs, assertion messages, URLs, and attachments for credentials and private workspace details. Redact sensitive values before publication.

### 6.3. Report Validation

1. **File** — Use a clean, job-specific output location. Confirm that each required path resolves to a fresh, readable file with the expected encoding and permitted size.
2. **Structure** — Parse the complete document or text stream. Validate against the supported schema version when available. Check required fields, types, and permitted values.
3. **Meaning** — Check applicable invariants such as consistent test totals, resolvable source locations, or comparable measurement units. Confirm that GitLab supports the producer's format variant.
4. **Empty results** — Accept only the format's documented representation after a successful operation. Treat absent, truncated, malformed, or incompatible required output as a failure. Never infer success from a zero-byte file.

### 6.4. Artifact Publication and Lifecycle

Publish validated files from the producing job. Keep incomplete output outside the declared paths and globs. For example, a test job can publish XML for GitLab and retain the same files for download on failure.

```yaml
artifacts:
  name: "tests-$CI_JOB_ID"
  access: developer
  expire_in: 1 week
  when: always
  paths:
    - reports/junit/*.xml
  reports:
    junit: reports/junit/*.xml
```

- Collection
  > Adding the same files to `paths` stores a second copy. Omit it unless needed. Here `when: always` controls the ordinary archive. Report upload is independent of that setting. Keep files until collection finishes and retain baselines long enough for comparison.

- Aggregation
  > Distinguish file selection within a job from combining results across jobs. Use lists or patterns only for keys that support them. Do not rely on a parent pipeline combining child report artifacts. Verify the resulting view separately from upload success.

### 6.5. Failure Propagation

Classify results using the producer's contract before choosing an [execution pattern](#68-execution-patterns).

| Outcome                                      | Response                                                                                                                    |
| -------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------- |
| Operational failure                          | Preserve the failure. Reject partial data even if a file exists.                                                            |
| Findings, policy violations, or failed tests | Process complete results only for documented statuses. Preserve the producer status and apply the declared blocking policy. |
| Conversion failure                           | Identify the rejected input or failed converter. Withhold partial output.                                                   |
| Validation failure                           | Identify the violated constraint. Keep invalid files outside artifact paths.                                                |
| Cleanup failure                              | Diagnose the affected resource and apply the [cleanup policy](#54-failure-propagation).                                     |

When both production and required processing fail, record both outcomes. Use a distinct blocking status for processing failures so allowed finding codes cannot mask them. Supplementary failures require visible diagnostics even when the primary result stands. Never fabricate empty reports or suppress errors with a blanket success exit.

### 6.6. Format-Specific Guidance

- [Unit Testing](https://docs.gitlab.com/ci/testing/unit_test_reports/)
  > Use [JUnit XML paths and limits](../SKILL.md#51-unit-test-reports). For split suites, `junit: [reports/unit.xml, reports/integration.xml]` collects both files. Check failed cases in the pipeline Tests tab and compare results against the target branch.

- [Code Coverage](https://docs.gitlab.com/ci/testing/code_coverage/coverage_visualization/)
  > Match `coverage_format` to `cobertura` or `jacoco`. A wildcard `path` merges matching reports. Verify paths against changed files for diff annotations. Keep each Cobertura file within 10 MiB and 100 `<source>` nodes. Use the separate `coverage` keyword for a percentage.

- [Code Quality](https://docs.gitlab.com/ci/testing/code_quality/)
  > Publish a JSON array through `artifacts:reports:codequality`. This example shows one finding. See [Code Quality Reports](#67-code-quality-reports) for field requirements and fingerprint rules.

  ```json
  [
    {
      "description": "'unused' is assigned a value but never used.",
      "check_name": "no-unused-vars",
      "fingerprint": "7815696ecbf1c96e6894b779456d330e",
      "severity": "minor",
      "location": {
        "path": "lib/index.js",
        "lines": {
          "begin": 42
        }
      }
    }
  ]
  ```

- [Accessibility](https://docs.gitlab.com/ci/testing/accessibility_testing/)
  > Use the GitLab Pa11y integration's JSON output for the configured pages. The merge request can display results from multiple accessibility reports.

- [Browser Performance](https://docs.gitlab.com/ci/testing/browser_performance_testing/) and [Load Performance](https://docs.gitlab.com/ci/testing/load_performance_testing/)
  > Publish the sitespeed.io GitLab plugin report for browser measurements and the GitLab k6 summary for server load. Each merge request widget expects a single report of its type. Raw event streams are unsuitable.

- [Metrics](https://docs.gitlab.com/ci/testing/metrics_reports/)
  > Emit one sample per line, such as `build_seconds 12.5`, using compatible OpenMetrics text. Keep names and units consistent across branches. GitLab can display multiple reports and treats all metrics as new when the baseline has none.

- [License Scanning](https://docs.gitlab.com/user/compliance/license_scanning_of_cyclonedx_files/)
  > Supply CycloneDX SBOMs for supported ecosystems using GitLab's property taxonomy. Select files by name, list, pattern, or a combination of names and patterns. Directories are unsupported. Verify detected licenses on the target instance, including SPDX license expressions when used (GitLab 19.3 or later).

### 6.7. Code Quality Reports

Use the [GitLab Code Quality format](https://docs.gitlab.com/ci/testing/code_quality/) directly. Avoid the deprecated CodeClimate-based CI/CD template. Write one UTF-8 JSON array without a byte order mark. A successful scan without findings produces `[]`.

| Field                  | Mapping and Validation                                                                                                                                                        |
| ---------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `description`          | Preserve useful finding and remediation text. Strip terminal control characters.                                                                                              |
| `check_name`           | Use a stable rule ID. Document a tool-level fallback only when no rule ID exists.                                                                                             |
| `fingerprint`          | Hash normalized rule, relative path, message, and stable source identity. Exclude timestamps, pipeline IDs, workspace prefixes, line-ending differences, and random ordering. |
| `severity`             | Map explicitly to `info`, `minor`, `major`, `critical`, or `blocker`. Reject unclassifiable values.                                                                           |
| `location.path`        | Remove known workspace prefixes and emit a repository-relative path without leading `./`.                                                                                     |
| `location.lines.begin` | Require an actual positive integer line. GitLab also accepts `location.positions.begin.line`. Never invent a location.                                                        |

Require each entry to be an object with string values for the description, rule ID, fingerprint, severity, and path. Validate every finding against the field contract. Use the [Code Quality fixture](../assets/code-quality-report.json) as a representative example. GitLab displays identical fingerprints from multiple reports as one finding. Test both duplicate suppression and preservation of distinct findings.

### 6.8. Execution Patterns

Keep scanning and reporting in one job by default. Prefer native output. When conversion is necessary, use `after_script` for supplementary reports or `script` for required reports. Extract complex logic into a tested script before considering another job.

The examples assume a POSIX shell and a scanner that writes complete JSON on success (0) or findings (1). Other codes indicate execution errors. The scanner writes diagnostics to standard error. Adapt the codes and paths to the actual tool. Reserve the `quality-*` files below for one instance in a clean checkout. Exclude them from caches, unrelated downloads, and broad artifact globs.

The examples share one illustrative `publish-quality` executable to show the publication boundary. Use existing tools where available and [package extracted logic](#45-script-distribution) with the processing runtime. Use a converter that rejects malformed or incomplete input. The validator checks the [Code Quality contract](#67-code-quality-reports).

```sh
#!/bin/sh
[ -s quality-raw.json ] || { echo "Missing or empty scanner output" >&2; exit 2; }
convert-report quality-raw.json > quality-pending.json ||
  { echo "Scanner report conversion failed" >&2; exit 2; }
validate-codequality quality-pending.json ||
  { echo "Code Quality validation failed" >&2; exit 3; }
mv quality-pending.json quality-final.json ||
  { echo "Cannot publish validated report" >&2; exit 4; }
```

Keep the staging file on the same filesystem as the final path. Only the final name is collected as a typed report. GitLab can collect it even when the primary command fails. Verify ingestion separately.

#### 6.8.1. Supplementary Processing

Use this pattern when the scanner determines success and the report adds context. The scanner records its exact result only after returning. A failed handoff is diagnosed without replacing the scanner status.

```yaml
quality-scan:
  before_script:
    - rm -f quality-status quality-raw.json quality-pending.json quality-final.json
    - command -v analysis-tool || { echo "Missing analysis-tool" >&2; exit 2; }
  script:
    - |
      status=0
      analysis-tool scan > quality-raw.json || status=$?
      printf '%s %s\n' "$CI_JOB_ID" "$status" > quality-status ||
        echo "Cannot record scanner result for job $CI_JOB_ID" >&2
      exit "$status"
  after_script:
    - |
      cd "$CI_PROJECT_DIR" || exit 2
      if [ "$CI_JOB_STATUS" = canceled ]; then
        echo "Canceled job: skipping conversion" >&2
      elif ! read -r job status < quality-status || [ "$job" != "$CI_JOB_ID" ]; then
        echo "Missing or stale scanner status for job $CI_JOB_ID" >&2
      else
        case "$status" in
          0|1) publish-quality ;;
          *) echo "No usable report for scanner status $status" >&2 ;;
        esac
      fi
  artifacts:
    reports:
      codequality: quality-final.json
```

`CI_JOB_STATUS` alone cannot distinguish findings from a tool error. The job ID rejects a stale handoff. Do not rely on a job token remaining valid after cancellation. Under the [default runner policy](#54-failure-propagation), a failed converter or validator leaves the scanner result intact. If the runner makes such failures blocking, verify that the effective policy meets the component contract.

#### 6.8.2. Mandatory Processing

Use one job when a valid report is a required output. A processing error takes precedence over findings in this example. Log both statuses and ensure processing codes remain blocking.

```yaml
quality-check:
  before_script:
    - rm -f quality-raw.json quality-pending.json quality-final.json
  script:
    - |
      status=0
      analysis-tool scan > quality-raw.json || status=$?
      case "$status" in
        0|1) ;;
        *) echo "Scanner failed with status $status" >&2; exit "$status" ;;
      esac
      publish-quality || {
        processing=$?
        echo "Scanner status $status, reporting status $processing" >&2
        exit "$processing"
      }
      exit "$status"
  artifacts:
    reports:
      codequality: quality-final.json
```

#### 6.8.3. Independent Jobs

Use a second job only when one job cannot satisfy a documented requirement, such as retrying conversion without repeating an expensive scan or using an incompatible runtime. Account for the extra scheduling, artifact transfer, permissions, and failure handling.

In this example, independent retries are required. Only successful scans supply raw output. The processing job can retry while the artifact remains available.

```yaml
quality-produce:
  before_script:
    - rm -f quality-raw.json
  script:
    - analysis-tool scan > quality-raw.json
  artifacts:
    expire_in: 1 hour
    paths:
      - quality-raw.json

quality-process:
  needs:
    - job: quality-produce
      artifacts: true
  before_script:
    - rm -f quality-pending.json quality-final.json
  script:
    - publish-quality
  artifacts:
    reports:
      codequality: quality-final.json
```

Use a clean receiving workspace because GitLab restores artifacts before `before_script`. Restrict access to raw data and review it for secrets before transfer. Processing blocks the pipeline by default. Set `allow_failure: true` only on the processing job when its failure is advisory. If non-zero findings must yield a report, prefer a same-job pattern. Uploading ordinary artifacts with `when: always` alone does not ensure a downstream job runs after failure.

## 7. README Contract

Document the component in a clear and structured manner, providing all necessary details for consumers to understand and use it effectively.

- Structured Sections
  > Describe the outcome and smallest valid use. Include only supported inputs, dependencies, configuration, outputs, and side effects.

- Conditional Prerequisites
  > Include only the resources, authentication, and permissions required by the documented operations.

- Admonitions
  > Use admonitions such as `[!NOTE]`, `[!TIP]`, and `[!WARNING]` to highlight important information, tips, and warnings for the component consumers.

### 7.1. Project Layout

#### 7.1.1. Directory-Based Component

Use a consumer-oriented README with deterministic structure under a designated component directory for directory-based components.

> [!NOTE]
> Apply directory-based component documentation from the [Component README Template](../assets/component-readme-template.md), then replace all placeholders and remove inapplicable sections.

```markdown
# Component Directory

Component directory summary.

- [1. Details](#1-details)
- [2. Component](#2-component)
  - [2.1. Usage](#21-usage)
  - [2.2. Inputs](#22-inputs)
  - [2.3. Outputs](#23-outputs)
- [3. Prerequisites](#3-prerequisites)
  - [3.1. Resources](#31-resources)
  - [3.2. Authentication](#32-authentication)
  - [3.3. Permissions](#33-permissions)

## 1. Details
```

#### 7.1.2. Single-File Component

Use a consumer-oriented README with deterministic structure under the component project root for single-file components.

Use a consumer-oriented README with deterministic structure under the component project root for single-file components.

```markdown
# Component Project

Component project summary.

- [1. Components](#1-components)
  - [1.1. Component Name](#11-component-name)
    - [1.1.1. Details](#111-details)
    - [1.1.2. Component](#112-component)
      - [1.1.2.1. Usage](#1121-usage)
      - [1.1.2.2. Inputs](#1122-inputs)
      - [1.1.2.3. Outputs](#1123-outputs)
    - [1.1.3. Prerequisites](#113-prerequisites)
      - [1.1.3.1. Resources](#1131-resources)
      - [1.1.3.2. Authentication](#1132-authentication)
      - [1.1.3.3. Permissions](#1133-permissions)
  - [1.2. Component Name](#12-component-name)
    - [1.2.1. Details](#121-details)
    - [1.2.2. Component](#122-component)
      - [1.2.2.1. Usage](#1221-usage)
      - [1.2.2.2. Inputs](#1222-inputs)
    - [1.2.3. Prerequisites](#123-prerequisites)
      - [1.2.3.1. Resources](#1231-resources)

## 1. Components
```

### 7.2. Details

Describe what the component reads, changes, and produces. Link relevant tools, images, and services at first use.

> [!NOTE]
> State experimental limitations adjacent to the affected behavior rather than burying them in a general note.

### 7.3. Component

- Fully Qualified Domain Name (FQDN)
  > The complete reference for including the component in a pipeline.

  ```plaintext
  <fully-qualified-domain-name>/<project-path>/<component-name>@<specific-version>
  ```

- Include Statement
  > Show the smallest valid include. Supply required inputs when present.

  ```yaml
  include:
    - component: $CI_SERVER_FQDN/path/to/component-project/check-readme@1.0.0
  ```

#### 7.3.1. Usage

- Scenario Examples
  > Add one complete `include:component` example per meaningful consumer scenario, such as validating a file, building a package, publishing documentation, or deploying to a test environment. Keep snippets minimal, executable, and limited to declared inputs with real expected value shapes.

- Report Paths
  > Show the typed report declaration or ordinary artifact path appropriate to the example. Do not imply that an output is published merely because the job writes it into the workspace.

- Repeated Inclusion
  > Show distinct names and isolated destinations when repeated inclusion is supported. Document any upstream job or artifact relationship using the [dependency guidance](#42-dependencies).

- Feature Boundaries
  > Document runner, network, credential, and platform prerequisites where the affected example is introduced. Place experimental limitations beside that example instead of burying them in a general note.

> [!TIP]
> Add a custom input example only when it clarifies a meaningful consumer choice. Use an exact release or commit for normal consumption and `$CI_COMMIT_SHA` for self-inclusion. Do not present `~latest` as a stable production pin. Validate each usage snippet as YAML and test representative scenarios in the component project's self-inclusion pipeline. An example is part of the public contract when it exercises a declared input or output.

#### 7.3.2. Inputs

Synchronize each README input row with `spec:inputs` in the component specification.

For example, the [README check](../SKILL.md#32-component-specification) accepts one optional input. For an input without a default, mark it required and omit the default value.

| Input | Type   | Default        | Required | Description                   |
| ----- | ------ | -------------- | -------- | ----------------------------- |
| `job` | string | `check-readme` | `false`  | Name of the README check job. |

- Accepted Options
  > List the accepted values for the input, whether it is required, and any constraints on its format or units. Include accepted options, required status, and unit or format constraints when relevant.

#### 7.3.3. Outputs

Document each result and its retrieval method, lifetime, and availability. For an external change, identify the destination and retry behavior. For a status-only check, describe success and failure. The following rows illustrate file outputs.

| Output     | Access Method             | Paths              | Expiry   | Conditions     | Description                                  |
| ---------- | ------------------------- | ------------------ | -------- | -------------- | -------------------------------------------- |
| `artifact` | `artifacts:paths`         | `path/to/artifact` | `1 week` | `on_success`   | The main build artifact produced by the job. |
| `report`   | `artifacts:reports:junit` | `reports/unit.xml` | `1 week` | When generated | Test results, including failed cases.        |

- Conditions
  > Describe the conditions under which outputs are generated, including success, failure, or manual triggers. Distinguish ordinary artifact `when` settings from typed report collection.

### 7.4. Prerequisites

Use `Prerequisites` to distinguish required consumer state from component behavior. Include only
subsections that apply, and keep heading numbers sequential. Group environment, credential, and
access requirements by the effect they have on the consumer.

#### 7.4.1. Resources

- Resources
  > Identify required files, formats, runner tags, container runtimes, package managers, network access, and external services.

- Configuration
  > Explain required or optional configuration discovery, precedence, and safe override behavior.

- Supporting Assets
  > Link repository-local policies, rules, scripts, and sample files with relative paths.

> [!NOTE]
> Do not describe optional customization as a required resource.

#### 7.4.2. Authentication

Document how the component obtains identity. Identify a predefined token or consumer-managed CI/CD variable by name, never by value. State masking, protection, scope, and environment restrictions.

- No Additional Authentication
  > Omit this subsection or state that no extra credentials are needed.

- GitLab Job Token
  > For `CI_JOB_TOKEN`, identify the resource, supported operation, and any cross-project access requirements.

- External Identity
  > Identify the issuer or variable name, destination, minimum scope, validity period, and restrictions. Keep secrets out of component inputs, examples, logs, and outputs.

#### 7.4.3. Permissions

Document the minimum roles, scopes, and platform permissions required by each identity. Keep only applicable rows and distinguish runner privileges from job credentials.

| Resource                | Access | Purpose                                       |
| ----------------------- | ------ | --------------------------------------------- |
| Project checkout        | Read   | Read files needed by the job.                 |
| Execution image         | Pull   | Start the pinned component job image.         |
| GitLab job artifacts    | Read   | Fetch declared upstream artifacts.            |
| GitLab job artifacts    | Write  | Publish configured output and reports.        |
| `<external-resource>`   | Read   | Perform the documented external operation.    |

> [!NOTE]
> Separate component runtime permissions from permissions needed by release or catalog-maintenance jobs to avoid over-privileged tokens.

> [!TIP]
> Do not request write, administrative, owner, or token-wide access without a documented operation that requires that level of access.

## 8. Testing Strategy

Use the repository's existing tools when they cover the required behavior. Select one framework per purpose based on supported environments and isolation needs. Simple inline commands can be covered by job tests.

### 8.1. Static Analysis

| Language | Check           | Recommended Tooling                                                |
| -------- | --------------- | ------------------------------------------------------------------ |
| Shell    | Syntax          | `sh -n` for POSIX scripts or `bash -n` for Bash scripts.           |
| Shell    | Static analysis | [ShellCheck](https://www.shellcheck.net/) with the target dialect. |
| Shell    | Formatting      | [shfmt](https://github.com/mvdan/sh) with the matching language.   |
| Python   | Static analysis | [Ruff](https://docs.astral.sh/ruff/) with `ruff check`.            |
| Python   | Formatting      | `ruff format --check` or `black --check`.                          |
| Python   | Type checking   | mypy or Pyright where applicable.                                  |

### 8.2. Unit Testing

Run extracted scripts independently of GitLab. Exercise functions directly and invoke entry points as subprocesses to check arguments, standard streams, and exit codes.

| Language | Framework                                                   | Applicability                                            |
| -------- | ----------------------------------------------------------- | -------------------------------------------------------- |
| Shell    | [Bats-core](https://bats-core.readthedocs.io/en/stable/)    | Functions, CLI arguments, output, and status.            |
| Shell    | [ShellSpec](https://shellspec.info/)                        | Functions, mocks, and compatibility across shells.       |
| Python   | [pytest](https://docs.pytest.org/en/stable/)                | Parametrization, fixtures, mocks, and integration tests. |
| Python   | [unittest](https://docs.python.org/3/library/unittest.html) | Standard-library tests without additional dependencies.  |

Use deterministic fixtures and temporary directories. Isolate environment variables, filesystem state, network calls, subprocesses, and external services where practical. Cover success, boundaries, invalid arguments, missing dependencies, malformed data, and propagated failures.

### 8.3. Integration Testing

Exercise applicable job commands, scripts, services, and tools in a clean workspace using the supported runtime. Verify executable paths, permissions, argument boundaries, environment mappings, file creation, and exit codes. Apply [Report Validation](#63-report-validation) to the generated files, including repeated runs in the same workspace. Run setup and execution together, then launch a fresh shell for supplementary work with only job variables and workspace files. Exercise local GitLab CI execution where supported. Record differences from GitLab Runner.

### 8.4. Component Testing

Self-include the component at `$CI_COMMIT_SHA` in `.gitlab-ci.yml`. Run the [testing matrix](#9-testing-matrix) in GitLab. Also use a representative consumer project on supported runners to detect accidental reliance on the component checkout. On supported GitLab and Runner versions, verify pipeline status, runner error settings, cancellation, timeout, authentication, artifact collection, and ingestion as applicable. Exercise blocking failures in an isolated pipeline using the supported failure policy and verify non-blocking behavior separately where supported.

### 8.5. Regression Testing

For each defect, add a reproducer at the lowest layer that exposes it. Retain representative input and expected output fixtures for conversion, normalization, and validation. Compare repeated runs for deterministic output and stable identifiers where applicable. Protect existing inputs, defaults, report formats, and exit semantics.

### 8.6. Test Reports and Coverage

Prefer native JUnit XML or a maintained reporter. For Python, `pytest --junitxml=junit.xml` can be combined with `--cov=scripts --cov-report=xml:coverage.xml` using [pytest-cov](https://pytest-cov.readthedocs.io/en/latest/reporting.html) when running from the example component directory. Alternatively, use [coverage.py](https://coverage.readthedocs.io/en/latest/commands/cmd_xml.html) to export Cobertura XML.

Publish supported JUnit and meaningful coverage outputs with [GitLab report declarations](../SKILL.md#51-unit-test-reports) using paths relative to the project root. Preserve the test result and apply the [report failure policy](#65-failure-propagation) independently. Use uncovered branches to guide new cases.

## 9. Testing Matrix

### 9.1. Core Checks

| Scenario      | Required Assertion                                                              |
| ------------- | ------------------------------------------------------------------------------- |
| Configuration | The smallest valid include resolves to the intended jobs and settings.          |
| Execution     | Success and failure produce the documented results and pipeline status.         |
| Isolation     | Unrelated consumer jobs, variables, and defaults retain their behavior.         |
| Compatibility | Supported GitLab versions and runners execute the component as documented.      |
| Security      | Access is limited to declared operations and sensitive data stays private.      |
| Regression    | Existing supported uses retain their behavior and fixes have reproducing tests. |

### 9.2. Capability Checks

Select rows from the implemented contract. Test external writes against isolated destinations.

| Capability         | Required Assertion                                                                                                     |
| ------------------ | ---------------------------------------------------------------------------------------------------------------------- |
| Inputs             | Test defaults, overrides, boundaries, missing required values, and invalid combinations.                               |
| Repeated inclusion | Distinct instances avoid job, cache, output, and destination collisions.                                               |
| Rules              | Exercise eligible, excluded, overlapping, and unmatched cases for each supported mode.                                 |
| Dependencies       | Verify job order, artifact selection, unavailable services, and optional producers.                                    |
| Scripts            | Preserve argument boundaries and propagate failures under the declared policy.                                         |
| Distribution       | A clean consumer resolves the exact tested package without a component checkout.                                       |
| Outputs            | Verify paths, content, integrity, and absence of stale or partial results.                                             |
| Artifacts          | Verify publication conditions, access, retention, and downstream retrieval.                                            |
| External changes   | Confirm the intended destination, permissions, retry behavior, and failure handling.                                   |
| Reports            | Verify ingestion of valid and empty results. Reject missing, malformed, truncated, or incompatible required output.    |
| Producer status    | Exercise success, findings, failed tests, and operational errors. Check the original status and report eligibility.    |
| Phase handoff      | Reject missing, stale, malformed, or incomplete state after setup failure, cancellation, or interruption.              |
| Processing         | Fail conversion and validation separately. Check diagnostics, blocking policy, and absence of invalid typed artifacts. |
| Collection         | Verify collection after a failed test or findings. Cleanup preserves valid files and reports its own errors.           |
| Independent jobs   | Check producer failure, missing transfers, retries, and blocking versus advisory processing failures.                  |
| Report views       | Check supported aggregation, baseline comparisons, failed tests, and diff annotations.                                 |

## 10. Release Readiness

### 10.1. Versioning and Distribution

1. Verify the release revision against the [testing matrix](#9-testing-matrix) and confirm a clean consumer can resolve it.
2. Compare public inputs, defaults, job behavior, permissions, outputs, and exit semantics with the previous version. Document migrations and use a major version for breaking changes under semantic versioning.
3. Verify that pinned dependencies and any distributed images or bundles match the tested artifacts. Check availability with consumer permissions.
4. Synchronize usage examples, supported versions, release notes, and applicable license and contribution information. Follow the repository's release process. Project components can be consumed by exact tag or SHA without catalog publication.

### 10.2. CI/CD Catalog Publication

For [catalog publication](https://docs.gitlab.com/ci/components/), verify that the project is enabled as a catalog resource and has a description. Check the tagged commit for a root `README.md`, at least one valid component under `templates/`, and complete component and input descriptions.

Test the semantic version tag before publishing. Use a CI job with the `release` keyword or, where supported, publish an existing release through the CI/CD Catalog API. Confirm the intended version appears in the catalog and resolves from a consumer project.
