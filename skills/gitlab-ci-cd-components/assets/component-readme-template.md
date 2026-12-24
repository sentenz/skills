# COMPONENT_NAME

<!-- markdownlint-disable MD013 MD060 -->

<!-- Describe the outcome and side effects. Replace placeholders, remove unsupported capabilities, and synchronize heading numbers and links. -->
Reusable `COMPONENT_PURPOSE` for `SUPPORTED_TARGETS`.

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

<!-- Link authoritative sources at the first material use. Remove irrelevant items. -->

- Behavior
  > Identify the operation, resources it reads or changes, and expected outcome. Link relevant tools and services.

- Execution Environment
  > Describe supported runners and host requirements. Link the pinned image only for container execution.

- [GitLab CI/CD Components](https://docs.gitlab.com/ci/components/)
  > The component is consumed through an `include:component` reference and is versioned with the component project.

## 2. Component

Add the component to a consumer project's `.gitlab-ci.yml` with a fully qualified component reference:

```plaintext
$CI_SERVER_FQDN/<project-path>/<component-name>@<version>
```

### 2.1. Usage

<!-- Supply every required input. Omit the inputs block when none are required. Replace the sample version with an available release or commit. -->

- Minimal Usage
  > Describe the expected result and prerequisites.

  ```yaml
  include:
    - component: $CI_SERVER_FQDN/<project-path>/<component-name>@1.0.0
      inputs:
        <required-input>: <value>
  ```

- Optional Scenario
  > Explain the effect of the override. Retain the identity input only for components that support custom job names.

  ```yaml
  include:
    - component: $CI_SERVER_FQDN/<project-path>/<component-name>@1.0.0
      inputs:
        <required-input>: <value>
        <optional-input>: <override>
        <identity-input>: <unique-job-name>
  ```

<!-- For repeated inclusion, show both instances and distinct destinations. For dependent jobs, show supported ordering and artifact transfers. -->

### 2.2. Inputs

<!-- Include only declared inputs. Match spec:inputs exactly. Replace sample types and defaults. -->

| Input              | Type   | Default      | Required | Description                                           |
| ------------------ | ------ | ------------ | -------- | ----------------------------------------------------- |
| `<required-input>` | string | —            | `true`   | Required value, source, and constraints.              |
| `<optional-input>` | string | `<default>`  | `false`  | Supported values, precedence, and operational effect. |
| `<identity-input>` | string | `<job-name>` | `false`  | Job name for independent instances.                   |

> [!NOTE]
> Inputs without a default are required. Keep credentials outside the input contract.

### 2.3. Outputs

<!-- For a status-only check, describe the exit policy and remove the table. Include only results the component provides. -->

| Output      | Access Method             | Location             | Lifetime        | Availability                         |
| ----------- | ------------------------- | -------------------- | --------------- | ------------------------------------ |
| `<file>`    | `artifacts:paths`         | `<path>`             | `<expiry>`      | `<upload-condition>`                 |
| `<report>`  | `artifacts:reports:<key>` | `<report-path>`      | `<expiry>`      | When generated, including on failure |
| `<package>` | Package registry          | `<name-and-version>` | Registry policy | After successful publication         |

<!-- Identify the authoritative job status. For each report, state whether processing is required or supplementary, which job or phase performs it, and how failures affect availability and pipeline status. -->
<!-- Describe integrity checks, downstream retrieval, external side effects, and retries where applicable. Distinguish typed report upload from GitLab ingestion and ordinary artifact conditions. -->

## 3. Prerequisites

<!-- Keep only applicable subsections and renumber the remaining headings. -->

### 3.1. Resources

- `<Configuration File>`
  > State whether the file is required or optional, how it is discovered, and how component inputs and environment variables take precedence.

  ```yaml
  <configuration-key>: <configuration-value>
  ```

- Runner Environment
  > List required operating systems, architectures, runner tags, container runtimes, executors, network access, package managers, or external services.

- Network and Storage
  > Identify external endpoints, artifact storage, and cache behavior needed during the job.

- Supporting Assets
  > Link repository-local policies, rules, scripts, and fixtures with relative links when consumers can supply or override them.

### 3.2. Authentication

<!-- Keep only applicable identities. Omit this section when no additional authentication is required. -->

- `<identity-or-variable-name>`
  > Document the source, destination, required scope, and restrictions. Never include secret values.

### 3.3. Permissions

<!-- List actual operations. Separate runner access, job credentials, and release permissions. -->

| Identity     | Resource     | Minimum Access    | Purpose       |
| ------------ | ------------ | ----------------- | ------------- |
| `<identity>` | `<resource>` | `<role-or-scope>` | `<operation>` |

> [!NOTE]
> Grant only the roles, scopes, and platform permissions required by the documented operations. Do not request administrative access without a concrete requirement.
