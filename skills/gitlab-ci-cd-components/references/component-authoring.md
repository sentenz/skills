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
  - [4.1. Identity and Images](#41-identity-and-images)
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
  - [6.1. Code Quality Shape](#61-code-quality-shape)
  - [6.2. Conversion Rules](#62-conversion-rules)
  - [6.3. Artifact Lifecycle](#63-artifact-lifecycle)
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
- [10. Release Readiness](#10-release-readiness)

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

Start an optional license comment, then define the specification and generated configuration.

```yaml
# SPDX-License-Identifier: Apache-2.0
---
spec:
  description: "Run the scanner and publish a GitLab Code Quality report."
  inputs:
    stage:
      type: string
      default: test
      description: "The pipeline stage in which the scanner job runs."
    job:
      type: string
      default: analysis-scanner
      description: "The name of the scanner job."
---
"$[[ inputs.job ]]":
  stage: $[[ inputs.stage ]]
```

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
    component: [name, version, reference]
  ---
  "$[[ inputs.job ]]":
    variables:
      COMPONENT_NAME: $[[ component.name ]]
      COMPONENT_REF: $[[ component.reference ]]
    script:
      - printf '%s %s\n' "$COMPONENT_NAME" "$COMPONENT_REF"
  ```

- Version Fallback
  > `component.version` has a value for a published catalog version. Branch and commit references leave it empty. Use the following fallback for a display label when both fields are declared.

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
      description: "The repository-relative path that the component analyzes."
```

> [!NOTE]
> Require an input when no safe universal value exists. Document its source and security
classification.

> [!WARNING]
> Never use this mechanism for a password or token. Credentials belong in masked, protected, or scoped CI/CD variables.

### 3.3. Common Input Groups

| Group        | Typical Inputs                                                  | Purpose                                    |
| ------------ | --------------------------------------------------------------- | ------------------------------------------ |
| Identity     | `job`, `stage`                                                  | Integrate without merge collisions.        |
| Runner       | `image`, `tags`                                                 | Select the execution environment.          |
| Failure      | `allow_failure`, `rules`                                        | Control participation and blocking policy. |
| Schedule     | `schedule`                                                      | Control scheduled pipeline behavior.       |
| Artifacts    | `artifacts_access`, `artifacts_paths`, `artifacts_expire_in`    | Control ordinary artifact publication.     |
| Tool         | `context_path`, `config_filepath`, `report_filepath`, `exclude` | Configure scanning scope and output.       |
| Dependencies | `needs`, `dependencies`                                         | Declare upstream job relationships.        |

> [!TIP]
> Do not add an input because another component exposes the same name. The input must alter this component's observable contract.

## 4. Job Contract

### 4.1. Identity and Images

- Job Identity
  > Use an input-driven job name for traceability and collisions avoidance with other jobs.

  ```yaml
  "$[[ inputs.job ]]":
  ```

  > [!NOTE]
  > Expose distinct names or one common prefix for multiple jobs. Hidden `extends` definitions must use a component-specific namespace. Avoid `.base`, `.scanner`, and `.default`.

- Image
  > Prefer an immutable image for reproducibility and security.

  ```yaml
    image:
      name: registry.example.com/tool:v1.2.3@sha256:<digest>
      entrypoint: [""]
  ```

  > [!TIP]
  > Use an image digest when the registry and release process support stable manifests. Record an authoritative reason when a tool uses mutable analyzer tags that cannot be digest-pinned reliably.

- Runner
  > Configure runner tags to select the appropriate execution environment.

### 4.2. Dependencies

Declare job dependencies explicitly. Use `needs` for job ordering and artifact selection. Avoid combining `needs` and `dependencies` in the same job.

```yaml
  needs: $[[ inputs.needs ]]
```

- Dependency Management
  > Minimize dependencies on other components.

- External Catalog Components
  > Pin an external catalog component to a published release instead of a moving branch or `~latest`.

- Repository-Local Dependencies
  > Prefer a repository-local dependency at the same revision when the design supports it. Review each dependency's required permissions and data flow.

### 4.3. Scripts

Start with the tool's native flags, output formats, and exit codes. A scanner that already emits valid GitLab JSON needs no converter.

- Inline Commands
  > Keep straightforward setup and sequential CLI calls in the template when job tests cover the behavior. Use `before_script` for deterministic setup and `script` for all operations that determine success.

- Shell
  > Use Shell to initialize the environment, prepare directories, invoke tools, and coordinate their statuses. For a reusable sequence, let `run.sh` validate arguments and call functions. Keep reusable functions in a sourceable file when sourcing the entry point would execute the job.

- Python
  > Prefer Python when correctness depends on parsing records, normalizing paths, computing fingerprints, validating schemas, or handling complex branches. In `convert_report.py`, separate a function such as `convert(records)` from `main(argv)`. Guard execution with `if __name__ == "__main__":` so tests can import the module without running the CLI.

- Extraction
  > Extract substantial, repeated, or independently testable behavior when a standalone interface simplifies verification. A small parser may warrant extraction even when a longer list of independent commands stays inline. Call a single executable directly when a wrapper adds no orchestration.

- Interface
  > Document required arguments, environment variables, working directory, files, standard streams, dependencies, and exit codes. Map GitLab settings to that interface in the job. Keep pipeline context out of reusable functions. Send diagnostics to standard error and reserve standard output for documented results.

### 4.4. Rules

Preserve a deliberate pipeline-source matrix to ensure that all relevant scenarios are covered and tested.

1. Consumer-provided Rules
2. Scheduled Modes
3. Merge Request Behavior
4. Branch Behavior
5. Final Exclusion

> [!NOTE]
> Do not retain inherited rules without evaluating them. Add or remove branches according to the component's documented participation policy, and test the full matrix.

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
    CONTEXT_PATH: $[[ inputs.context_path ]]
  script:
    - tool scan "$CONTEXT_PATH"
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
  > Quote every path variable.

- Create Parent Directories
  > Create parent directories before writing reports.

- Normalize or Reject Paths
  > Normalize or reject paths that escape the repository when output must be repository-relative.

- Prevent Overwrites
  > Prevent report paths from overwriting credentials, executables, or unrelated project files.

- Credential Management
  > Keep credentials in masked and protected CI/CD variables.

- Secret Handling
  > Do not declare secrets as inputs, print environment dumps, enable command tracing for secret arguments, or copy credentials into artifacts.

- Principle of Least Privilege
  > Grant only the roles and token scopes needed for the documented operation.

### 5.4. Failure Propagation

- Exit Status
  > Distinguish documented findings from execution errors. Stop on fatal errors. When findings still produce usable output, save the status, convert and validate the fresh report, then return the saved status. Fail visibly on conversion or validation errors. Identify the failing operation and resource without printing sensitive values.

- Cleanup
  > Use `after_script` only for optional work. It runs in a separate shell before artifact upload and its failure cannot turn a successful `script` into a failed job. Preserve report files until upload.

- Failure Visibility
  > Do not hide a tool failure with an empty report or broad catch.

- No-Finding Scan
  > A converter may emit `[]` for a successful no-finding scan, but absent required output, malformed JSON, invalid fields, parser errors, and conversion errors must remain visible failures.

## 6. Report Integration

### 6.1. Code Quality Shape

GitLab Code Quality accepts one JSON array. Each entry requires these fields.

- `gl-code-quality-report.json`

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

> [!NOTE]
> Accepted severity values are `info`, `minor`, `major`, `critical`, and `blocker`. The required line can also use `location.positions.begin.line`.

### 6.2. Conversion Rules

- Description
  > Preserve useful rule and remediation text without secrets, terminal control characters, or absolute workspace paths.

- Check Name
  > Use the scanner's stable rule identifier. Fall back to a documented tool-level identifier only when the source has no rule identity.

- Fingerprint
  > Hash normalized semantic fields. Exclude timestamps, pipeline IDs, line-ending differences, absolute paths, and random ordering.

- Path
  > Emit a repository-relative path without `./`. Remove known container workspace prefixes.

- Line
  > Require a positive integer. Do not silently invent a line when the tool reports no meaningful source location.

- Severity
  > Map every scanner severity explicitly. Fail when an unknown value cannot be classified safely.

### 6.3. Artifact Lifecycle

Generate `[]` after a successful scan with no findings. Write the file as UTF-8 JSON without a byte order mark.

- Validation
  > Validate the report structure and content.

  1. The root is an array.
  2. Every entry is an object.
  3. Required fields and primitive types are present.
  4. Every severity is allowed.
  5. Every path is relative.
  6. Every line is a positive integer.

- Artifacts
  > Declare the completed report.

  ```yaml
    artifacts:
      reports:
        codequality: gl-code-quality-report.json
  ```

> [!NOTE]
>
> - The `artifacts` section ensures that the code quality report is uploaded and available for review.
> - Report artifacts are uploaded regardless of the ordinary `artifacts:when` condition.
> - The [`Code Quality Report`](../assets/code-quality-report.json) provides a schema check fixture.

## 7. README Contract

Document the component in a clear and structured manner, providing all necessary details for consumers to understand and use it effectively.

- Structured Sections
  > The structured dependency, input, output, permission, usage, and configuration sections are recommended for all components.

- Conditional Prerequisites
  > The prerequisite subsections are conditional. Include only the prerequisite subsections that are relevant to the component.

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

Define the component and underlying tool in neutral technical language. Link to the tool, official documentation, and image source at first material use.

> [!NOTE]
> State experimental limitations adjacent to the affected behavior rather than burying them in a general note.

### 7.3. Component

- Fully Qualified Domain Name (FQDN)
  > The complete reference for including the component in a pipeline.

  ```plaintext
  <fully-qualified-domain-name>/<project-path>/<component-name>@<specific-version>
  ```

- Include Statement
  > Show a complete default include for the component in a pipeline.

  ```yaml
  include:
    - component: $CI_SERVER_FQDN/path/to/component-project/scanner@1.0.0
  ```

#### 7.3.1. Usage

- Scenario Examples
  > Add one complete `include:component` example per meaningful consumer scenario, such as filesystem, image, repository, configuration, SBOM, custom output, filtering, or caching. Keep snippets minimal, executable, and limited to declared inputs with real expected value shapes.

- Report Paths
  > When an example writes a file, show the matching `artifacts_paths` entry. Do not imply that an output is published merely because the scanner writes it into the workspace.

- Repeated Inclusion
  > Explain that independent modes or policies should be included repeatedly with distinct `job` inputs. Document the upstream `needs` and `dependencies` relationship when one scenario consumes another scenario's report or generated target.

- Feature Boundaries
  > Document runner, network, credential, and platform prerequisites where the affected example is introduced. Place experimental limitations beside that example instead of burying them in a general note.

> [!TIP]
> Add a custom input example only when it clarifies a meaningful consumer choice. Use a published semantic version for normal consumption and `$CI_COMMIT_SHA` for self-inclusion. Do not present `~latest` as a stable production pin. Validate each usage snippet as YAML and test representative scenarios in the component project's self-inclusion pipeline. An example is part of the public contract when it exercises a declared input or output.

#### 7.3.2. Inputs

Synchronize each README input row with `spec:inputs` in the component specification.

| Input   | Default | Required | Description                                         |
| ------- | ------- | -------- | --------------------------------------------------- |
| `stage` | `test`  | `true`   | The pipeline stage in which the component job runs. |
| `job`   | `unit`  | `true`   | The name of the job that produces the output.       |

- Accepted Options
  > List the accepted values for the input, whether it is required, and any constraints on its format or units. Include accepted options, required status, and unit or format constraints when relevant.

#### 7.3.3. Outputs

Document each output produced by the component, including its name, access method, paths, expiry, and conditions under which it is generated.

| Output     | Access Method | Paths              | Expiry   | Conditions   | Description                                  |
| ---------- | ------------- | ------------------ | -------- | ------------ | -------------------------------------------- |
| `artifact` | `job`         | `path/to/artifact` | `1 week` | `on_success` | The main build artifact produced by the job. |
| `report`   | `job`         | `path/to/report`   | `1 week` | `on_success` | The test report generated by the job.        |

- Conditions
  > Describe the conditions under which outputs are generated, including success, failure, or manual triggers. Include typical `when` values such as `on_success`, `on_failure`, and `always`.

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

- No External Credential
  > The component requires no additional authentication beyond the identity supplied by GitLab CI/CD.

  | Resource | Access | Purpose                                         |
  | -------- | ------ | ----------------------------------------------- |
  | API      | Read   | Access the GitLab API for component operations. |

- `<CI/CD Variable or Token Name>`
  > Identify where the masked and protected consumer-managed credential is used, its required scope, and the external destination that receives it. Do not expose the value in logs or examples.

  | Resource          | Access | Purpose                             |
  | ----------------- | ------ | ----------------------------------- |
  | Packages registry | Read   | Pull the component's scanner image. |
  | Source repository | Read   | Analyze tracked project files.      |

- `CI_JOB_TOKEN`
  > State the exact GitLab resource and operation for which the job token is used, including the destination and minimum scope.

> [!NOTE]
> Never require secrets as component inputs or provide examples that render secret values in logs. When the component uses no external credential, state that no additional authentication is required or omit the subsection when the absence is evident from the public contract.

#### 7.4.3. Permissions

Document the minimum roles, scopes, and platform permissions required by the authenticated identity to perform the component's operations.

| Resource                | Access | Purpose                                       |
| ----------------------- | ------ | --------------------------------------------- |
| Project checkout        | Read   | Analyze or package the tracked project files. |
| Component scanner image | Pull   | Start the pinned component job image.         |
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

Run the template commands with the declared production interpreter, packaged scripts, and real tools in a clean workspace. Verify executable paths, permissions, argument boundaries, environment mappings, file creation, report contents, and exit codes across representative inputs, modes, and failures. Exercise local GitLab CI execution where supported. Record differences from GitLab Runner.

### 8.4. Component Testing

Self-include the component at `$CI_COMMIT_SHA` in `.gitlab-ci.yml`. Run the [testing matrix](#9-testing-matrix) in GitLab. Also use a representative consumer project on supported runners to detect accidental reliance on the component checkout. Check authentication, artifact upload, report ingestion, and pipeline status. Exercise blocking failures with `allow_failure: false` in an isolated pipeline and verify any supported non-blocking policy separately.

### 8.5. Regression Testing

For each defect, add a reproducer at the lowest layer that exposes it. Retain representative input and expected output fixtures for conversion, normalization, and validation. Compare repeated runs for deterministic output and stable fingerprints. Protect existing inputs, defaults, report formats, and exit semantics.

### 8.6. Test Reports and Coverage

Prefer native JUnit XML or a maintained reporter. For Python, `pytest --junitxml=junit.xml` can be combined with `--cov=scripts --cov-report=xml:coverage.xml` using [pytest-cov](https://pytest-cov.readthedocs.io/en/latest/reporting.html) when running from the example component directory. Alternatively, use [coverage.py](https://coverage.readthedocs.io/en/latest/commands/cmd_xml.html) to export Cobertura XML.

Publish supported JUnit and meaningful coverage outputs with [GitLab report declarations](../SKILL.md#51-unit-test-reports) using paths relative to the project root. If reporting runs separately, save the test status first. Return it on test failure and fail the job if tests pass but required reporting fails. Use uncovered branches to guide new cases.

## 9. Testing Matrix

Apply the scenarios supported by the component contract.

| Scenario              | Required Assertion                                                             |
| --------------------- | ------------------------------------------------------------------------------ |
| Default include       | The expected component job exists and uses documented defaults.                |
| Custom job and stage  | The renamed job appears in the configured stage without collisions.            |
| Valid rules           | Consumer rules and component fallback produce the intended job matrix.         |
| Scheduling `never`    | The component skips scheduled pipelines.                                       |
| Scheduling `only`     | The component runs only in scheduled pipelines.                                |
| Scheduling `always`   | The component retains scheduled and non-scheduled behavior.                    |
| Successful clean scan | The job succeeds and report artifacts contain no findings.                     |
| Findings              | Expected findings use the valid report schema and trigger documented behavior. |
| Tool failure          | The job fails and does not present an empty report as a successful result.     |
| Conversion failure    | Invalid or missing tool output fails visibly.                                  |
| Package availability  | A clean consumer resolves the tested scripts and dependencies.                 |
| Argument boundaries   | Spaces and metacharacters remain data and invalid options fail safely.         |
| Script failure        | A failing script fails the blocking job and pipeline even with valid reports.  |
| Test reports          | GitLab displays expected test failures and annotates covered changed lines.    |
| Repeated include      | Distinct configured names allow independent component instances.               |
| Artifacts             | Paths, access, expiry, ordinary artifacts, and reports match the README.       |

## 10. Release Readiness

Criteria before publishing to the CI/CD Catalog.

1. Project Structure and README
    > The project has an organized structure and clear description and root `README.md`.
2. Valid Component Structure
    > At least one valid component exists under `templates/`.
3. Component Tests
    > Applicable static, unit, integration, regression, and GitLab component checks pass on the release commit.
4. Release Job
    > A release job uses the GitLab `release` keyword after successful tests.
5. Release Tag
    > The release tag follows semantic versioning.
6. Documentation
    > Catalog descriptions and input documentation are complete.
7. License and Contribution
    > License and contribution information are appropriate for distribution.
8. Breaking Changes
    > Breaking input, output, or default changes use a major version.
9. External Dependencies
    > External component and image dependencies do not use moving references unintentionally.
10. Reproducibility
    > Verify the released template resolves the exact image digest or immutable bundle tested without development dependencies.
