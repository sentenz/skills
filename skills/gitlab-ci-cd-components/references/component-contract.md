# Component Contract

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

## 1. Project Layout

Choose the layout that supports the component implementation and follows repository conventions.

### 1.1. Single-File Component

Use one YAML file when the component requires no supporting implementation files.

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
> GitLab publishes only `template.yml` from this directory as the consumer-facing configuration. Neighboring files remain available to the component project's own pipeline but are not bundled for consumer pipelines. See [Script Distribution](job-design.md#15-script-distribution).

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

Describe the result consumers can observe. Keep the public specification separate from generated jobs. Add context fields only when execution depends on them.

### 2.1. Specification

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

- YAML
  > Use two-space indentation, quoted human-readable descriptions, explicit input types, and comments only for non-obvious behavior.

- Self-Containment
  > Components cannot use `spec:include`. Declare public inputs directly in the first YAML document.

- Description
  > Describe the observable result of running the component.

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

Describe the purpose, accepted values, and operational effect of each [input](https://docs.gitlab.com/ci/inputs/). Keep implementation details private.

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
> Require an input when no safe universal value exists. Document its source and security classification.

> [!WARNING]
> Never use this mechanism for a password or token. Credentials belong in masked, protected, or scoped CI/CD variables.

### 3.3. Common Input Groups

Group inputs by their effect on component behavior. Expose a setting only when consumers need to control it.

| Group          | Example Inputs            | Purpose                                        |
| -------------- | ------------------------- | ---------------------------------------------- |
| Identity       | `job`, `job_prefix`       | Distinguish component instances.               |
| Execution      | `stage`, `tags`, `image`  | Select the stage and execution environment.    |
| Configuration  | `config_file`             | Define configuration sources and precedence.   |
| Behavior       | `mode`, `dry_run`         | Select the operation or execution mode.        |
| Resources      | `target`, `service_url`   | Identify required files or services.           |
| Dependencies   | `needs` or `dependencies` | Specify upstream jobs or artifacts.            |
| Outputs        | `output_path`, `format`   | Select the result, format, and destination.    |
| Failure Policy | `allow_failure`           | Define which failures block the pipeline.      |
| Participation  | `rules`, `schedule`       | Control which pipeline events include the job. |
