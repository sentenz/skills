# Component Documentation

- [1. README Contract](#1-readme-contract)
  - [1.1. Project Layout](#11-project-layout)
    - [1.1.1. Directory-Based Component](#111-directory-based-component)
    - [1.1.2. Single-File Component](#112-single-file-component)
  - [1.2. Details](#12-details)
  - [1.3. Component](#13-component)
    - [1.3.1. Usage](#131-usage)
    - [1.3.2. Inputs](#132-inputs)
    - [1.3.3. Outputs](#133-outputs)
  - [1.4. Prerequisites](#14-prerequisites)
    - [1.4.1. Resources](#141-resources)
    - [1.4.2. Authentication](#142-authentication)
    - [1.4.3. Permissions](#143-permissions)

## 1. README Contract

- Markdown
  > Use one H1, numbered H2 and H3 sections, a manual table of contents, formal impersonal language, term-definition lists, compact tables, valid code fences, and source-qualified references.

- Examples
  > Keep examples minimal, complete, valid, and synchronized with real input names and defaults. Use `yaml`, `json`, `bash`, `python`, and `plaintext` fences accurately.

- References
  > Prefer official GitLab, tool, and specification documentation. Use repository-relative links for files in the skill.

- Configuration
  > Describe applicable configuration sources, discovery order, precedence, and safe overrides.


- Structured Sections
  > Describe the outcome and smallest valid use. Include only supported inputs, dependencies, configuration, outputs, and side effects.

- Conditional Prerequisites
  > Include only the resources, authentication, and permissions required by the documented operations.

- Admonitions
  > Use `[!NOTE]`, `[!TIP]`, and `[!WARNING]` to highlight information relevant to consumers.

### 1.1. Project Layout

#### 1.1.1. Directory-Based Component

Place the component README beside `template.yml` in the component directory.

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

#### 1.1.2. Single-File Component

Document single-file components in the project's root `README.md`.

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

### 1.2. Details

Describe what the component reads, changes, and produces. Link relevant tools, images, and services at first use.

> [!NOTE]
> State experimental limitations adjacent to the affected behavior rather than burying them in a general note.

### 1.3. Component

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

#### 1.3.1. Usage

- Scenario Examples
  > Add one complete `include:component` example per meaningful consumer scenario, such as validating a file, building a package, publishing documentation, or deploying to a test environment. Keep examples executable and use only declared inputs with values of the expected type.

- Report Paths
  > Show the typed report declaration or ordinary artifact path appropriate to the example. Do not imply that an output is published merely because the job writes it into the workspace.

- Repeated Inclusion
  > Show distinct names and isolated destinations when repeated inclusion is supported. Document any upstream job or artifact relationship using the [dependency guidance](job-design.md#12-dependencies).

- Feature Boundaries
  > Document runner, network, credential, and platform prerequisites alongside the relevant example. Include any experimental limitations.

> [!TIP]
> Add a custom input example only when it clarifies a meaningful consumer choice. Use an exact release or commit for normal consumption and `$CI_COMMIT_SHA` for self-inclusion. Do not present `~latest` as a stable production pin. Validate each usage snippet as YAML and test representative scenarios in the component project's self-inclusion pipeline. An example is part of the public contract when it exercises a declared input or output.

#### 1.3.2. Inputs

Synchronize each README input row with `spec:inputs` in the component specification.

For example, the [README check](component-contract.md#21-specification) accepts one optional input. For an input without a default, mark it required and omit the default value.

| Input | Type   | Default        | Required | Description                   |
| ----- | ------ | -------------- | -------- | ----------------------------- |
| `job` | string | `check-readme` | `false`  | Name of the README check job. |

- Accepted Options
  > List accepted values and any constraints on format or units.

#### 1.3.3. Outputs

Document each result and its retrieval method, lifetime, and availability. For an external change, identify the destination and retry behavior. For a status-only check, describe success and failure. The following rows illustrate file outputs.

| Output     | Access Method             | Paths              | Expiry   | Conditions     | Description                                  |
| ---------- | ------------------------- | ------------------ | -------- | -------------- | -------------------------------------------- |
| `artifact` | `artifacts:paths`         | `path/to/artifact` | `1 week` | `on_success`   | The main build artifact produced by the job. |
| `report`   | `artifacts:reports:junit` | `reports/unit.xml` | `1 week` | When generated | Test results, including failed cases.        |

- Conditions
  > Describe the conditions under which outputs are generated, including success, failure, or manual triggers. Distinguish ordinary artifact `when` settings from typed report collection.

### 1.4. Prerequisites

Use `Prerequisites` to distinguish required consumer state from component behavior. Include only
subsections that apply, and keep heading numbers sequential. Group environment, credential, and
access requirements by the effect they have on the consumer.

#### 1.4.1. Resources

- Resources
  > Identify required files, formats, runner tags, container runtimes, package managers, network access, and external services.

- Configuration
  > Explain required or optional configuration discovery, precedence, and safe override behavior.

- Supporting Assets
  > Link repository-local policies, rules, scripts, and sample files with relative paths.

> [!NOTE]
> Do not describe optional customization as a required resource.

#### 1.4.2. Authentication

Document how the component obtains identity. Identify a predefined token or consumer-managed CI/CD variable by name, never by value. State masking, protection, scope, and environment restrictions.

- No Additional Authentication
  > Omit this subsection or state that no extra credentials are needed.

- GitLab Job Token
  > For `CI_JOB_TOKEN`, identify the resource, supported operation, and any cross-project access requirements.

- External Identity
  > Identify the issuer or variable name, destination, minimum scope, validity period, and restrictions. Keep secrets out of component inputs, examples, logs, and outputs.

#### 1.4.3. Permissions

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
