---
name: gitlab-ci-cd-components
description: Create, revise, review, test, or document reusable GitLab CI/CD components. Use for templates/*.yml, templates/*/template.yml, spec:inputs, include:component, component jobs and Shell or Python scripts, GitLab reports, component READMEs, and CI/CD Catalog releases.
metadata:
  version: "1.1.1"
  category: "ci-cd"
  domain: "gitlab"
---

# GitLab CI/CD Components

Use this workflow for reusable [GitLab CI/CD components](https://docs.gitlab.com/ci/components/) and their consumers.

- [1. Workflow](#1-workflow)
- [2. Task Resources](#2-task-resources)
- [3. Mandatory Constraints](#3-mandatory-constraints)
- [4. Quality Gates](#4-quality-gates)

## 1. Workflow

1. Inspect

    Inspect the requested change, existing templates, README, pipeline, and repository tooling. Identify supported GitLab versions, runners, and consumer expectations.

2. Define the Contract

    Define the affected contract. Record public names, inputs, defaults, rules, permissions, outputs, and failure behavior. For reviews, compare the proposed behavior with the current contract and report findings with supporting evidence.

3. Select Resources

    Select only the resources needed for the current decision. For implementation, define the specification before the jobs. Keep the template, self-inclusion tests, and consumer documentation synchronized.

4. Validate

    Run the smallest checks that cover the change. Parse YAML and validate fixtures before expensive jobs. For component changes, exercise self-inclusion at `$CI_COMMIT_SHA` with required inputs and verify behavior in a clean consumer pipeline.

5. Verify

    Check the applicable quality gates. Correct defects and repeat affected checks. Report evidence, skipped checks, and any remaining uncertainty.

## 2. Task Resources

Open a resource only when its condition applies. Combine rows for changes that span multiple concerns.

| Task | Resource |
| --- | --- |
| Choose a layout, define a specification, or change inputs or component context | [Component contract](references/component-contract.md) |
| Design jobs, rules, dependencies, execution phases, scripts, or artifact delivery | [Job design and safety](references/job-design.md) |
| Select, generate, validate, or publish a typed GitLab report | [Report integration](references/reports.md) |
| Test a Code Quality converter against a sample finding | [Code Quality fixture](assets/code-quality-report.json) |
| Write or review consumer examples, inputs, outputs, or prerequisites | [README contract](references/documentation.md) |
| Start a README for a directory-based component | [README template](assets/component-readme-template.md) |
| Select validation commands, design tests, or investigate pipeline behavior | [Testing strategy and matrix](references/testing.md) |
| Assess compatibility, version distribution, or publish to the CI/CD Catalog | [Release readiness](references/release.md) |

## 3. Mandatory Constraints

- Component Layout and Distribution
  > Use `templates/<component>.yml` for standalone YAML or `templates/<component>/template.yml` for a component with supporting files. GitLab publishes only the template. Deliver scripts in a versioned image or by immutable reference.

- Public Contract
  > Declare the full contract in `spec`. Expose only meaningful, typed consumer choices with safe defaults where possible. Preserve released names and behavior unless a breaking change and migration are intentional.

- Portability and Isolation
  > Use GitLab predefined variables for portability. Keep configuration job-local. Avoid pipeline-wide keywords and namespace jobs, hidden templates, caches, and outputs to prevent collisions across inclusions.

- Dependencies and Credentials
  > Pin dependencies and images where practical. Minimize privileges. Keep secrets in protected, masked CI/CD variables and out of inputs, logs, examples, and artifacts.

- Input Handling
  > Map dynamic inputs to job variables. Validate values, quote arguments, and parse arrays structurally. Never evaluate arbitrary input as shell code.

- Failure Propagation and Output Integrity
  > Propagate failures according to the contract. Never suppress errors indiscriminately or fabricate reports. Publish only fresh, complete, validated outputs to declared destinations.

## 4. Quality Gates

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
