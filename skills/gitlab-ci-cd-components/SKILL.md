---
name: gitlab-ci-cd-components
description: Creates, revises, reviews, tests, and documents reusable GitLab CI/CD components. Use when working with templates/*.yml, templates/*/template.yml, component specifications and inputs, include:component usage, CI/CD Catalog projects, component scripts in Shell or Python, GitLab testing and quality reports, or component README documentation.
metadata:
  version: "1.1.0"
  category: "ci-cd"
  domain: "gitlab"
---

# GitLab CI/CD Components

Instructions for AI coding agents that create, modify, review, test, and document reusable
[GitLab CI/CD components](https://docs.gitlab.com/ci/components/) and CI/CD Catalog projects.

- [1. Benefits](#1-benefits)
- [2. Principles](#2-principles)
- [3. Component Contract](#3-component-contract)
  - [3.1. Directory Structure](#31-directory-structure)
  - [3.2. Component Specification](#32-component-specification)
  - [3.3. Design Inputs](#33-design-inputs)
- [4. Job Design](#4-job-design)
  - [4.1. Isolate Configuration](#41-isolate-configuration)
  - [4.2. Scripts](#42-scripts)
  - [4.3. Handle Commands and Data Safely](#43-handle-commands-and-data-safely)
  - [4.4. Define Rules](#44-define-rules)
  - [4.5. Publish Artifacts](#45-publish-artifacts)
- [5. GitLab Reports](#5-gitlab-reports)
  - [5.1. Unit Test Reports](#51-unit-test-reports)
  - [5.2. Code Quality Reports](#52-code-quality-reports)
- [6. Documentation](#6-documentation)
- [7. Workflow](#7-workflow)
- [8. Commands](#8-commands)
- [9. Style Guide](#9-style-guide)
- [10. Quality Gates](#10-quality-gates)
- [11. Resources](#11-resources)
- [12. References](#12-references)

## 1. Benefits

- Reuse
  > A component isolates pipeline behavior behind a versioned input contract that multiple projects can consume.

- Isolation
  > Configurable job names and job-local configuration reduce merge conflicts in consumer pipelines.

- Reproducibility
  > Pinned images, explicit inputs, stable reports, and immutable references make executions traceable.

- Discoverability
  > A structured root README and complete input descriptions expose capabilities and supported configuration in the repository and CI/CD Catalog.

## 2. Principles

- Inspect Local Conventions
  > Read neighboring component templates, the root `README.md`, `.gitlab-ci.yml` before designing a change. Preserve compatible public names and behavior.

- Portability
  > Use GitLab predefined variables and inputs instead of hard-coded instance URLs, project paths, registries, or consumer-specific stages.

- Expose a Minimal Public Contract
  > Add a typed input only when it represents a meaningful consumer choice. Use CI/CD variables for
  > context supplied by GitLab and secrets managed outside the component.

- Avoid Pipeline Collisions
  > Make job names configurable or prefixed. Do not reuse generic hidden-job names, caches,
  > variables, or `extends` names that consumer configuration can override.

- Avoid Global Keywords
  > Do not use pipeline-wide `default`, `workflow`, `include`, `stages`, or other global
  > configuration. Apply settings directly to jobs or uniquely named hidden templates.

- Use Secure Defaults
  > Pin external images and dependencies where practical. Use least-privilege identities, keep credentials in protected and masked CI/CD variables, and never log secrets.

- Separate Responsibilities
  > Keep pipeline configuration declarative. Prefer native tool capabilities, isolate orchestration from program logic, and supply execution-specific settings at the job boundary.

- Preserve Failures
  > A tool, parser, converter, or missing required resource must fail visibly. Do not use broad `|| true`, empty exception handlers, or success-shaped empty reports to hide failures.

- Synchronize the Contract
  > Treat the template, root README, per-component documentation, and self-inclusion tests as one public contract. Update all affected surfaces together.

## 3. Component Contract

A component is a self-contained pipeline configuration unit located under `templates/`. A component project can contain multiple components, but all components in that project share the same repository version and release lifecycle.

> [!TIP]
> Refer to [Component Authoring](references/component-authoring.md) for the complete component contract and templates.

### 3.1. Directory Structure

1. Select the Layout

    Choose between a single-file layout for simple components and a directory-based layout for components with supporting files.

    > [!NOTE]
    > Only `templates/component.yml` or `templates/component/template.yml` is published as component
    configuration. Files beside a directory-based `template.yml` support development but are not
    bundled for consumers.

    - Single-File Layout
      > Use a single file when the published component requires no supporting files.

      ```plaintext
      templates/
      └── component.yml
      ```

    - Directory-Based Layout
      > Use a component directory when a Dockerfile, script, test fixture, or dedicated documentation must live beside the template:

      ```plaintext
      templates/
      └── component/
          ├── template.yml
          ├── Dockerfile
          ├── README.md
          ├── scripts/
          └── tests/
      ```

      Adapt the [source layout](references/component-authoring.md#12-directory-based-component) to repository conventions. Plan [script distribution](references/component-authoring.md#45-script-distribution) separately.

2. Repository-Level Files

    Keep the repository-level `README.md`, `.gitlab-ci.yml`, and applicable license file. Component
    names should follow the repository's lowercase kebab-case convention.

    ```plaintext
    templates/
    LICENSE.md
    README.md
    .gitlab-ci.yml
    ```

### 3.2. Component Specification

Use the first YAML document for the `spec` and the second document for generated configuration:

```yaml
# SPDX-License-Identifier: Apache-2.0
---
spec:
  description: "Run the analysis tool and publish its report."
  component: [name, reference]
  inputs:
    stage:
      type: string
      default: test
      description: "The pipeline stage in which the analysis job runs."
    job:
      type: string
      default: analysis-tool
      description: "The name of the analysis job."
---
"$[[ inputs.job ]]":
  stage: $[[ inputs.stage ]]
```

- Delimiter
  > Use the first `---` to start the specification document and the second `---` to separate it from executable configuration.

- Self-Containment
  > Do not use `spec:include`. Declare the complete public input contract directly in the template.

- Declare Component Context Deliberately
  > Request only required `spec:component` fields (`name`, `sha`, `version`, or `reference`) and reference them with `$[[ component.<field> ]]`.

- Limit the Specification
  > Keep the `spec` section below GitLab's 256 KiB catalog limit.

> [!NOTE]
> `component.version` is empty for unpublished branch or commit references. Use `$[[ component.version | default(component.reference) ]]` when a released version and a test reference must both produce useful output.

### 3.3. Design Inputs

Treat inputs as a public application programming interface. Expose observable behavior. Keep the implementation language and internal script paths private.

> [!WARNING]
> Renaming an input, changing its type, removing an option, or changing a default can break consumers.

| Property      | Requirement                                                                           |
| ------------- | ------------------------------------------------------------------------------------- |
| `description` | Explain the purpose, accepted values, and operational effect in one precise sentence. |
| `type`        | Declare `string`, `boolean`, `number`, or `array` explicitly when supported.          |
| `default`     | Provide a safe operational default whenever a universal value exists.                 |
| `options`     | Constrain a closed set, for example scheduling or artifact-access modes.              |

> [!NOTE]
> An input without `default` is required. Require it only when the component cannot operate safely without consumer intent.

> [!TIP]
> Group inputs by observable effect: identity, runner, behavior, artifacts, tool configuration, or dependencies. Refer to [Component Authoring](references/component-authoring.md#3-input-contract) matrix of **Input Contract** when designing a new contract.

> [!WARNING]
> Do not expose passwords, tokens, or other secrets as component inputs. Keep sensitive values in masked, protected, or scoped CI/CD variables.

## 4. Job Design

### 4.1. Isolate Configuration

Apply configuration to component-owned jobs:

```yaml
"$[[ inputs.job ]]":
  stage: $[[ inputs.stage ]]
  image: $[[ inputs.image ]]
  tags: $[[ inputs.tags ]]
  before_script:
    - | # Setup Environment or Define ARG Variables
      mkdir -p "$REPORT_DIR"
  script:
    - | # Run Analysis
      analysis-tool scan "$CONTEXT_PATH" --report "$report_dir/raw.json"
```

- Job Identity
  > Use an input-driven job name. For multiple jobs, expose a common `job_prefix` or distinct input names.

- Hidden Configuration
  > Prefix hidden `extends` definitions with a component-specific namespace. Never use names such as `.base`, `.job`, or `.default`.

- Images
  > Use immutable image references when the registry and tool release model support them. Document a verified exception for a mutable analyzer image.

### 4.2. Scripts

- Language Selection
  > Prefer Shell for environment setup, filesystem operations, and CLI orchestration. Prefer Python for structured data, report conversion, validation, complex control flow, and reusable logic. Weigh semantic complexity, portability, runtime availability, maintainability, and testability. Avoid line-count thresholds and require an operational benefit for another interpreter.

- Implementation
  > Keep simple sequential commands inline when easy to verify. Extract substantial or reusable logic, or logic that benefits from isolated tests, into independently executable scripts. Define inputs, outputs, dependencies, and exit statuses. Keep required conversion and validation in `script`. Reserve `after_script` for optional cleanup.

- Runtime
  > Declare interpreter versions, Shell dialects, and runtime dependencies. Prefer preinstalled, pinned tools and the Python standard library. Pin any packages installed at job runtime. Deliver the tested implementation in a versioned image or by immutable reference. Keep test and development tools outside the runtime unless required for the job.

### 4.3. Handle Commands and Data Safely

- Environment Variables
  > Map dynamic inputs to job variables. Validate external values and required resources before invoking tools. Never log credentials.

  ```yaml
  variables:
    CONTEXT_PATH: $[[ inputs.context_path ]]
  script:
    - analysis-tool scan "$CONTEXT_PATH"
  ```

- Command Safety
  > Quote dynamic paths and values at the command boundary. Parse arrays as structured data and pass each resulting value as a distinct argument. Do not expand arbitrary inputs with `eval`, unquoted command substitution, or whitespace splitting.

- Command Separation
  > Separate setup, the primary command, report conversion, and validation. Convert only after a status that promises fresh output. This example assumes a validated, job-owned output path with an existing parent directory and exit code 1 for findings. Adapt the accepted codes to the tool contract.

  ```yaml
  script:
    - |
      rm -f -- "$CODEQUALITY_REPORT" || exit $?
      report_dir="$(mktemp -d "$(dirname "$CODEQUALITY_REPORT")/.pending.XXXXXX")" || exit $?
      trap 'rm -rf "$report_dir"' EXIT
      tool_status=0
      analysis-tool scan "$CONTEXT_PATH" --report "$report_dir/raw.json" || tool_status=$?
      case "$tool_status" in
        0|1) ;;
        *) exit "$tool_status" ;;
      esac
      convert-report "$report_dir/raw.json" > "$report_dir/report.json" || exit $?
      validate-codequality "$report_dir/report.json" || exit $?
      mv -- "$report_dir/report.json" "$CODEQUALITY_REPORT" || exit $?
      exit "$tool_status"
  ```

> [!NOTE]
> Use an exact artifact path that excludes temporary files. The converter or validator failure must remain visible. Do not rely on `after_script` state to preserve `script` variables or status. GitLab starts `after_script` in a separate shell.

### 4.4. Define Rules

Place consumer-provided rules first, then define the component's documented fallback matrix. The existing analysis components use this order:

1. Consumer rules.
2. Scheduled pipeline modes.
3. Merge request behavior.
4. Branch behavior.
5. Final exclusion rule.

Store the schedule input in a job-local variable, insert consumer rules first, and preserve the repository's supported fallbacks. Adapt the matrix when the component contract differs. The [Component Authoring](references/component-authoring.md) reference contains the complete pattern. Test every supported mode.

### 4.5. Publish Artifacts

Declare typed reports in the producing job. Add ordinary artifacts when consumers need downloadable files. Document paths, access, expiry, and upload conditions.

- Access
  > Use the least exposure required; `developer` is the local default for private diagnostic artifacts.

- Retention
  > Set an explicit, short lifetime for diagnostic artifacts unless retention has a documented requirement.

## 5. GitLab Reports

Select a [testing and quality report](https://docs.gitlab.com/ci/testing/#testing-and-quality-reports) by the result GitLab should display. Check the target instance version and tier. Individual views can have additional restrictions.

| Feature             | `artifacts:reports` Key | Expected Output                              | Tier              |
| ------------------- | ----------------------- | -------------------------------------------- | ----------------- |
| Accessibility       | `accessibility`         | GitLab Pa11y JSON report                     | All               |
| Browser Performance | `browser_performance`   | sitespeed.io GitLab plugin JSON              | Premium, Ultimate |
| Code Coverage       | `coverage_report`       | Cobertura or JaCoCo XML                      | All               |
| Code Quality        | `codequality`           | GitLab Code Quality JSON                     | All               |
| License Scanning    | `cyclonedx`             | Compatible CycloneDX JSON SBOM               | Ultimate          |
| Load Performance    | `load_performance`      | GitLab k6 load performance JSON              | Premium, Ultimate |
| Metrics             | `metrics`               | Text with one `<name> <value>` pair per line | Premium, Ultimate |
| Unit Testing        | `junit`                 | JUnit XML                                    | All               |

- Generation
  > Prefer native output. Follow [Report Integration](references/component-authoring.md#6-report-integration) for conversion, validation, and format-specific constraints. Publish only fresh, valid results. Never substitute empty output for an error.

- Publication
  > Declare typed reports under `artifacts:reports`. GitLab uploads available report artifacts regardless of `artifacts:when`. Use `artifacts:paths` for downloadable files and `artifacts:expose_as` for a merge request link. Fail-fast execution controls pipeline behavior independently of reporting.

- Verification
  > Preserve test and tool failures. Fail visibly when required reporting fails. Verify ingestion in the intended GitLab view and provide comparable target-branch results when a baseline is required.

### 5.1. Unit Test Reports

Use `artifacts:reports:junit` for JUnit-compatible XML produced by a test
runner. The path value may be a single file, a glob, or an array of files and
patterns; it must resolve to XML files rather than a directory.

```yaml
artifacts:
  when: always
  paths:
    - screenshots/
  reports:
    junit: logs/test/unit/**/junit.xml
    coverage_report:
      path: logs/test/coverage/**/coverage.xml
      coverage_format: cobertura
```

- Required Output
  > Generate fresh JUnit XML before the test command exits. The report records failures for GitLab, but the test command's non-zero exit status is still what fails the CI/CD job.

- Coverage
  > Publish meaningful Cobertura XML through `artifacts:reports:coverage_report`. Configure `coverage` separately for a percentage in GitLab. Use coverage to identify untested behavior and apply thresholds only under repository policy.

- Structure and Size
  > Keep each JUnit file below 30 MB and the total report set below 100 MB per job. Prefer unique testcase class and name combinations because GitLab ignores duplicate test names after the first.

- Failure Details
  > Include `testcase` attributes such as `classname`, `name`, `file`, and `time`, plus `failure`, `error`, or `skipped` content when applicable. These values determine what GitLab can display and link.

- Attachments
  > Reference screenshots or other attachments from testcase `system-out` using paths relative to `$CI_PROJECT_DIR`, and upload those files through `artifacts:paths`.

> [!NOTE]
> Expose separate report paths and formats only when consumers need those choices. For example, a task component can use `coverage_report_path` with `coverage_report_format`, and a separate `junit_report_path`.

### 5.2. Code Quality Reports

Publish the existing analysis job's findings through `artifacts:reports:codequality`. Follow the [Code Quality contract](references/component-authoring.md#67-code-quality-reports) for field mapping, stable fingerprints, and successful scans without findings.

```yaml
artifacts:
  reports:
    codequality: gl-code-quality-report.json
```

## 6. Documentation

Write the root `README.md` for component consumers and the CI/CD Catalog.

> [!NOTE]
> Use the [Component README Template](assets/component-readme-template.md) as the starting point for a directory-based component, then remove sections and examples that do not apply.

1. Introduction

   Define the component project's scope in one concise paragraph.

2. Table of Contents

   Maintain a manual numbered hierarchy for every component and material subsection.

3. Details

   Describe each component, underlying tool, image source, and external behavior. Link authoritative documentation at first material use.

4. Component Usage

   Organize usage around consumer decisions before listing examples. Explain mode, target, scanner, format, and output-selection inputs when the tool distinguishes those concerns. State supported values and command-specific limitations next to the input that controls them.

   ```yaml
   include:
     - component: $CI_SERVER_FQDN/path/to/component-project/component@1.0.0
   ```

   - Scenario Examples
     > Add complete, executable examples only for distinct consumer scenarios. Do not present scanner, policy, or output selectors as standalone tool commands when the underlying CLI exposes them as flags.

   - Repeated Inclusion
     > State that separate modes or policies require distinct `job` inputs. Use repeated examples only when collision-free inclusion is meaningful.

   - Experimental Features
     > Put experimental requirements and limitations beside the affected usage example rather than in a distant general note.

   > [!TIP]
   > Keep custom examples synchronized with declared inputs, validate every snippet as YAML, and show required artifact paths for generated reports. Use published semantic versions for normal consumption, reserve `$CI_COMMIT_SHA` for self-inclusion.

5. Inputs

   Synchronize the table with `spec:inputs` entry with its actual default, type constraints, options, and effect.

6. Outputs

   List ordinary artifacts, report artifacts, report paths, and their upload and failure conditions.

7. Prerequisites

    Document resources, runner capabilities, authentication, and least-privilege permissions. Do not render secret values in examples or logs.

8. Configuration

    - Internal Configuration
      > Document supported internal and external configuration files, discovery behavior, and safe override rules. Include dependency and permission tables when the component requires them.

    - External Configuration
      > Document supported external configuration files, discovery behavior, and safe override rules. Include dependency and permission tables when the component requires them.

## 7. Workflow

Execute these steps in order. Return to an earlier step when a quality gate exposes a defect.

1. Inspect

    Read the templates, README, pipeline, Makefile, and supporting implementation. Record public names, inputs, rules, images, reports, and test conventions.

2. Define the Contract

    Identify consumers, required behavior, inputs, outputs, security boundaries, runner requirements, and versioning relationship.

3. Select the Layout

    Use `templates/<component>.yml` for YAML-only behavior. Use a directory only when supporting files belong with the component.

4. Implement the Specification

    Define descriptions, typed inputs, safe defaults, options, and required component context.

5. Implement the Job

    Configure image, job name, stage, runner tags, commands, rules, and artifacts. Apply the [script criteria](#42-scripts) and package extracted code from the revision under test.

6. Integrate Reports

    Select the report contract, validate fresh output, and declare its publication path. Define how findings, empty results, and operational errors affect the job.

7. Validate

    - Test Scripts
      > Follow the [testing strategy](references/component-authoring.md#8-testing-strategy). Run language checks and independent unit tests, add regression cases for fixes, then exercise the packaged implementation in the production runtime.

    - Validate Locally
      > Use the repository's **Make Tasks** to list, validate, and preview the expanded configuration.

    - Validate Configuration and Fixtures
      > Parse YAML and check representative fixtures against each target format before running expensive jobs.

8. Self-Inclusion Coverage

    - `.gitlab-ci.yml`
      > Include the component from `$CI_COMMIT_SHA` in `.gitlab-ci.yml`. Exercise representative defaults, custom inputs, reports, failures, schedules, and repeated inclusion with distinct job names.

      ```yaml
      include:
      - component: $CI_SERVER_FQDN/$CI_PROJECT_PATH/component@$CI_COMMIT_SHA
        inputs:
          allow_failure: false
      ```

9. Update Documentation

    Reconcile examples, defaults, inputs, outputs, prerequisites, authentication, permissions, and report behavior with the implementation.

10. Verify

    Run the smallest available validation commands that cover the change. Verify runner compatibility, failure propagation, artifact publication, and report ingestion in an actual GitLab consumer pipeline.

## 8. Commands

Run CI/CD commands from the repository root. Verify that each Make Task exists before using it. Reuse the pinned `gitlab-ci-local` version supplied by the Makefile rather than choosing another runner version.

| Command                                          | Purpose                                            |
| ------------------------------------------------ | -------------------------------------------------- |
| `make cicd-gcl-help`                             | Display GitLab CI Local help.                      |
| `make cicd-gcl-list`                             | List jobs active under the current pipeline rules. |
| `make cicd-gcl-list-all`                         | List all jobs, including rule-excluded jobs.       |
| `make cicd-gcl-validate`                         | Validate the job dependency chain.                 |
| `make cicd-gcl-preview`                          | Preview the expanded CI/CD configuration.          |
| `make cicd-gcl-run`                              | Run the local GitLab CI pipeline.                  |
| `make cicd-gcl-run-job CICD_GCL_JOB=<job>`       | Run one named local job.                           |
| `make cicd-gcl-run-stage CICD_GCL_STAGE=<stage>` | Run all local jobs in one stage.                   |

> [!NOTE]
> The Makefile exposes `CICD_GCL_VERSION`, `CICD_GCL_FILE`, and `CICD_GCL_ARGS`. Use
`CICD_GCL_FILE` to select another pipeline file and append only supported GitLab CI Local flags through `CICD_GCL_ARGS`. Run `list`, `validate`, and `preview` before `run`. Prefer a named job or stage while iterating, then run the complete pipeline when integration depends on multiple jobs.
>
> A local success does not replace self-inclusion, report ingestion, authentication, permission, or release checks in an actual GitLab pipeline.

## 9. Style Guide

- Markdown
  > Use one H1, numbered H2 and H3 sections, a manual table of contents, formal impersonal language, term-definition lists, compact tables, valid code fences, and source-qualified references.

- YAML
  > Use two-space indentation, quoted human-readable descriptions, explicit input types, and comments only for non-obvious behavior.

- Shell
  > Use lowercase local variable names, quote dynamic file paths, check required commands and files, preserve the primary command's exit status, and emit actionable errors.

- Python
  > Keep argument parsing and file access at the entry point. Use importable functions with explicit parameters and return values. Follow repository formatting and typing conventions.

- Naming
  > Use lowercase kebab-case component names and stable, descriptive input names. Preserve public names after release unless a major-version migration is intended.

- Examples
  > Keep examples minimal, complete, valid, and synchronized with real input names and defaults. Use `yaml`, `json`, `bash`, `python`, and `plaintext` fences accurately.

- References
  > Prefer official GitLab, tool, and specification documentation. Use repository-relative links for files in the skill.

## 10. Quality Gates

A component change is complete only when every applicable gate passes.

| Gate          | Required Result                                                                    |
| ------------- | ---------------------------------------------------------------------------------- |
| Layout        | The component uses an allowed `templates/` form.                                   |
| Syntax        | The template contains valid `spec` and generated YAML documents.                   |
| Inputs        | Every interpolation resolves to a declared, correctly typed input.                 |
| Portability   | No instance URL, project path, or consumer-specific configuration is hard-coded.   |
| Isolation     | No global keyword or collision-prone hidden name leaks into the consumer pipeline. |
| Security      | Images, arguments, credentials, permissions, and artifacts follow least privilege. |
| Behavior      | Success, findings, command failure, schedules, rules, and repeated includes match. |
| Scripts       | Static checks, unit tests, and regression cases pass for the affected logic.       |
| Distribution  | A clean consumer runs the tested package without a component checkout.             |
| Failures      | Script errors reach the job and pipeline under the documented failure policy.      |
| Reports       | GitLab displays valid results. Invalid reports and producer failures stay visible. |
| Documentation | README examples, inputs, outputs, prerequisites, and links match the template.     |
| Validation    | Available parser, linter, local pipeline, and real GitLab checks pass.             |

## 11. Resources

- [Component Authoring](references/component-authoring.md)
  > Covers script distribution, report integration, README structure, layered tests, and release checks.

- [Component README Template](assets/component-readme-template.md)
  > Provides a generic, copy-ready README structure for a directory-based component.

- [Code Quality Report Fixture](assets/code-quality-report.json)
  > Provides a sample finding for Code Quality conversion and validation tests.

## 12. References

- GitLab [CI/CD Components](https://docs.gitlab.com/ci/components/) documentation.
- GitLab [CI/CD Inputs](https://docs.gitlab.com/ci/inputs/) documentation.
- GitLab [Report Artifact Types](https://docs.gitlab.com/ci/yaml/artifacts_reports/) reference.
- GitLab [Unit Test Reports](https://docs.gitlab.com/ci/testing/unit_test_reports/) documentation.
- GitLab [Coverage Visualization](https://docs.gitlab.com/ci/testing/code_coverage/coverage_visualization/) documentation.
- GitLab [CI/CD YAML Syntax](https://docs.gitlab.com/ci/yaml/) reference.
- Agent Skills [Specification](https://agentskills.io/specification) specification.
