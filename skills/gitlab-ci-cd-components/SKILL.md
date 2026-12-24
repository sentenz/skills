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
    - [4.2.1. Execution Phases](#421-execution-phases)
  - [4.3. Handle Commands and Data Safely](#43-handle-commands-and-data-safely)
  - [4.4. Define Rules](#44-define-rules)
  - [4.5. Outputs and Artifacts](#45-outputs-and-artifacts)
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
  > Inspect available templates, documentation, pipeline configuration, and project tooling. Preserve compatible public names and behavior.

- Scope Requirements
  > Apply contract, isolation, security, and compatibility checks to every component. Add checks for the capabilities it implements. Treat sample input names, commands, and policies as examples.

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
  > Diagnose every failure. Propagate failures that the component contract makes blocking. Do not use broad `|| true`, empty exception handlers, or success-shaped empty reports to hide failures.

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

    Preserve the project documentation, pipeline configuration, and applicable license file. Follow repository naming conventions.

    ```plaintext
    templates/
    LICENSE.md
    README.md
    .gitlab-ci.yml
    ```

### 3.2. Component Specification

Define the specification first and the generated configuration second. This example requires a POSIX-compatible shell and a project checkout.

```yaml
---
spec:
  description: "Check that the project README exists and is nonempty."
  inputs:
    job:
      type: string
      default: check-readme
      description: "Name of the README check job."
---
"$[[ inputs.job ]]":
  script:
    - |
      if [ ! -s README.md ] || [ ! -f README.md ]; then
        echo "Expected a nonempty README.md in the project root" >&2
        exit 1
      fi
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
> Use the [input groups](references/component-authoring.md#33-common-input-groups) to identify meaningful choices. Omit groups the component does not need.

> [!WARNING]
> Do not expose passwords, tokens, or other secrets as component inputs. Keep sensitive values in masked, protected, or scoped CI/CD variables.

## 4. Job Design

### 4.1. Isolate Configuration

- Job Identity
  > Use a component-specific name or configurable prefix. When supporting repeated inclusion, give each instance distinct job names and isolate shared resources.

- Hidden Configuration
  > Namespace hidden jobs and `extends` targets. Keep settings local to component jobs.

- Execution Environment
  > Declare required runner capabilities. Use tags only for runner selection and pin images when the executor uses them. Document host dependencies and any exceptions to immutable pinning. See [Identity and Execution Environment](references/component-authoring.md#41-identity-and-execution-environment).

- Dependencies
  > Declare only necessary [dependencies](references/component-authoring.md#42-dependencies). Distinguish job order from artifact transfer and separate runtime requirements from development tooling.

### 4.2. Scripts

- Language Selection
  > Prefer Shell for environment setup, filesystem operations, and CLI orchestration. Prefer Python for structured data, report conversion, validation, complex control flow, and reusable logic. Weigh semantic complexity, portability, runtime availability, maintainability, and testability. Avoid line-count thresholds and require an operational benefit for another interpreter.

- Implementation
  > Keep simple sequential commands inline when easy to verify. Extract substantial or reusable logic, or logic that benefits from isolated tests, into independently executable scripts. Define inputs, outputs, dependencies, and exit statuses.

- Runtime
  > Declare interpreter versions, Shell dialects, and runtime dependencies. Prefer preinstalled, pinned tools and the Python standard library. Pin any packages installed at job runtime. Deliver the tested implementation in a versioned image or by immutable reference. Keep test and development tools outside the runtime unless required for the job.

#### 4.2.1. Execution Phases

Separate responsibilities by purpose. Choose execution boundaries by the effect each failure must have on the job and pipeline.

- `before_script`
  > Prepare the environment, resolve dependencies, initialize resources, and validate prerequisites. Stop on setup failures that prevent safe execution.

- `script`
  > Run the primary operation. Include mandatory processing when its failure must affect this job. Preserve the tool's status when processing succeeds.

- `after_script`
  > Prefer this phase for independent diagnostics, normalization, supplementary report conversion or validation, and cleanup when the primary result is authoritative. It runs in a fresh shell before artifact upload. By default, its failure leaves a successful job successful. Persist state in job-owned files and verify runner error settings.

Use a separate job when processing needs an independent status, retry policy, runtime, or resource allocation. See [Execution Patterns](references/component-authoring.md#68-execution-patterns) for the trade-offs.

### 4.3. Handle Commands and Data Safely

- Environment Variables
  > Map dynamic inputs to job variables. Validate external values and required resources before invoking tools. Never log credentials.

  ```yaml
  variables:
    TARGET: $[[ inputs.target ]]
  script:
    - test -f "$TARGET"
  ```

- Command Safety
  > Quote dynamic paths and values at the command boundary. Parse arrays as structured data and pass each resulting value as a distinct argument. Do not expand arbitrary inputs with `eval`, unquoted command substitution, or whitespace splitting.

- State and Integrity
  > Clear stale outputs before execution. Process only complete results from documented producer outcomes. Stage and validate output before publishing to an exact artifact path. Preserve validated files through collection. Follow [Failure Propagation](references/component-authoring.md#54-failure-propagation) for interruption and shell boundaries.

### 4.4. Define Rules

Define when the job participates and when it must be excluded. Order [job rules](https://docs.gitlab.com/ci/jobs/job_rules/) by intended precedence. The first matching rule decides the outcome. Document whether consumer rules can override defaults and test conflicting and unmatched conditions. See [Rules](references/component-authoring.md#44-rules).

### 4.5. Outputs and Artifacts

- Output Contract
  > Identify each consumer-visible result, including generated files, build products, packages, documentation, diagnostics, reports, and external changes. Document its destination, availability, integrity checks, and behavior on failure. A check may communicate its outcome through job status alone.

- Delivery
  > Use `artifacts:paths` for files needed after a job and [GitLab Reports](#5-gitlab-reports) for typed results. Identify downstream consumers and any transfer dependencies. For external publication, document the destination, version, required authority, and behavior on retry.

- Lifecycle
  > Choose collision-free names and project-relative artifact paths. Publish complete outputs, restrict access to intended readers, and set retention to cover downstream use. Set `artifacts:when` according to the purpose of the ordinary archive. Exclude secrets and stale files.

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
  > Generate fresh JUnit XML before collection. Preserve the test command's non-zero status independently of report generation and ingestion.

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

   Describe the outcome, side effects, and applicable tool or image sources. Link authoritative documentation at first material use.

4. Component Usage

   Organize usage around consumer decisions before listing examples. Describe the choices that affect execution and outputs. State supported values and command-specific limitations next to the input that controls them.

   ```yaml
   include:
     - component: $CI_SERVER_FQDN/path/to/component-project/component@1.0.0
   ```

   - Scenario Examples
     > Add complete, executable examples only for distinct consumer scenarios. Supply every required input and use the smallest example that demonstrates each behavior.

   - Repeated Inclusion
     > Show how supported instances avoid name and output collisions. Use repeated examples only when collision-free inclusion is meaningful.

   - Experimental Features
     > Put experimental requirements and limitations beside the affected usage example rather than in a distant general note.

   > [!TIP]
   > Keep custom examples synchronized with declared inputs, validate every snippet as YAML, and document how to retrieve results. Prefer an exact release or commit for consumers and `$CI_COMMIT_SHA` for self-inclusion.

5. Inputs

   Match each row to a declared input, including type, default or required status, constraints, and effect.

6. Outputs

   Document the [output contract](#45-outputs-and-artifacts), including externally visible side effects.

7. Prerequisites

    Document resources, runner capabilities, authentication, and least-privilege permissions. Do not render secret values in examples or logs.

8. Configuration

   Describe applicable configuration sources, discovery order, precedence, and safe overrides.

## 7. Workflow

Apply the relevant steps in order. Return to an earlier step when a quality gate exposes a defect.

1. Inspect

    Inspect the repository and discover its [validation commands](#8-commands). Record public names, inputs, rules, images, reports, and test conventions.

2. Define the Contract

    Identify consumers, required behavior, inputs, outputs, security boundaries, runner requirements, and versioning relationship.

3. Select the Layout

    Use `templates/<component>.yml` for YAML-only behavior. Use a directory only when supporting files belong with the component.

4. Implement the Specification

    Define descriptions, typed inputs, safe defaults, options, and required component context.

5. Implement the Job

    Define job identity and execution behavior. Configure runner selection, dependencies, and participation rules where needed. Apply the [script criteria](#42-scripts) and package extracted code from the revision under test.

6. Define Outputs

    Verify the expected outcome and failure semantics. For published outputs, document required and supplementary processing, then validate content, delivery, access, and retention.

7. Validate

    - Test Scripts
      > Follow the [testing strategy](references/component-authoring.md#8-testing-strategy). Check scripts independently, add regression cases for fixes, and exercise any packaged implementation in the production runtime.

    - Validate Locally
      > Use available checks to inspect the expanded configuration and job graph.

    - Validate Configuration and Fixtures
      > Parse YAML and check representative fixtures against each target format before running expensive jobs.

8. Self-Inclusion Coverage

    - `.gitlab-ci.yml`
      > Include the component from `$CI_COMMIT_SHA` in `.gitlab-ci.yml`. Supply required inputs. Exercise the applicable [testing matrix](references/component-authoring.md#9-testing-matrix).

      ```yaml
      include:
        - component: $CI_SERVER_FQDN/$CI_PROJECT_PATH/check-readme@$CI_COMMIT_SHA
      ```

9. Update Documentation

    Reconcile examples, defaults, inputs, outputs, prerequisites, authentication, permissions, and report behavior with the implementation.

10. Verify

    Run the smallest available validation commands that cover the change. Confirm runner compatibility, failure propagation, and promised results in an actual GitLab consumer pipeline.

## 8. Commands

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
  > Follow local naming conventions. Prefer lowercase kebab-case for new component names and stable, descriptive input names. Preserve public names after release unless a major-version migration is intended.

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
| Behavior      | Job outcomes and participation match the contract across supported scenarios.      |
| Scripts       | Static checks, unit tests, and regression cases pass for the affected logic.       |
| Distribution  | A clean consumer runs the tested package without a component checkout.             |
| Failures      | Script errors reach the job and pipeline under the documented failure policy.      |
| Outputs       | Consumers receive complete results through the declared channels.                  |
| Phases        | Setup, execution, processing, and cleanup honor the documented failure policy.     |
| Reports       | Only fresh, validated reports reach collection. Processing errors are visible.     |
| Documentation | README examples, inputs, outputs, prerequisites, and links match the template.     |
| Validation    | Applicable checks pass. Record unverified behavior and environment limitations.    |

Use [Release Readiness](references/component-authoring.md#10-release-readiness) before distributing a new version.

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
- GitLab [Job Execution](https://docs.gitlab.com/ci/jobs/job_execution/) documentation.
- GitLab [CI/CD YAML Syntax](https://docs.gitlab.com/ci/yaml/) reference.
- Agent Skills [Specification](https://agentskills.io/specification) specification.
