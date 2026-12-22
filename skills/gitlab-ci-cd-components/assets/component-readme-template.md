# COMPONENT_NAME

<!-- markdownlint-disable MD013 MD060 -->

<!-- Replace this summary with the component's consumer-facing scope and outcome. -->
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

- [TOOL_NAME](TOOL_DOCUMENTATION_URL)
  > Explain the underlying tool and the behavior exposed by this component in neutral technical language.

- [CONTAINER_IMAGE](CONTAINER_IMAGE_URL)
  > Identify the pinned image and explain why the component uses it.

- [GitLab CI/CD Components](https://docs.gitlab.com/ci/components/)
  > The component is consumed through an `include:component` reference and is versioned with the component project.

## 2. Component

Add the component to a consumer project's `.gitlab-ci.yml` with a fully qualified component reference:

```plaintext
$CI_SERVER_FQDN/<project-path>/<component-name>@<version>
```

### 2.1. Usage

<!-- Explain selection inputs before listing scenarios. Remove notes and scenarios that do not apply. -->

- Default Usage
  > Runs the component with its documented defaults.

  ```yaml
  include:
    - component: $CI_SERVER_FQDN/<project-path>/<component-name>@1.0.0
  ```

- `REPRESENTATIVE_CONSUMER_SCENARIO`
  > Describe when consumers should select this scenario and any runner, network, credential, or platform requirement.

  ```yaml
  include:
    - component: $CI_SERVER_FQDN/<project-path>/<component-name>@1.0.0
      inputs:
        <mode-input>: <mode-value>
        <target-input>: <target-value>
        <output-input>: logs/<component-name>/<report-name>.json
        artifacts_paths:
          - logs/<component-name>/<report-name>.json
  ```

- `REPEATED_OR_DEPENDENT_SCENARIO`
  > Use a distinct `job` value. Document `needs` and `dependencies` when this instance consumes an upstream artifact.

  ```yaml
  include:
    - component: $CI_SERVER_FQDN/<project-path>/<component-name>@1.0.0
      inputs:
        job: <unique-job-name>
        needs:
          - <upstream-job>
        dependencies:
          - <upstream-job>
  ```

### 2.2. Inputs

<!-- Keep every row synchronized with spec:inputs, including actual types, defaults, options, and constraints. -->

| Input                 | Type    | Default                     | Description                                                                  |
| --------------------- | ------- | --------------------------- | ---------------------------------------------------------------------------- |
| `stage`               | string  | `test`                      | Pipeline stage in which the component job runs.                              |
| `job`                 | string  | `<component-job-name>`      | Name of the job; set a distinct value for repeated inclusion.                |
| `image`               | string  | `<pinned-image-reference>`  | Immutable image used to run the component.                                   |
| `tags`                | array   | `[<runner>, <runner-tags>]` | Runner tags required to execute the component.                               |
| `artifacts_paths`     | array   | `[]`                        | Additional files and directories attached as ordinary artifacts.             |
| `artifacts_expire_in` | string  | `1 day`                     | Retention period for ordinary artifacts.                                     |
| `artifacts_access`    | string  | `developer`                 | Artifact access level; supported values are `all`, `developer`, and `none`.  |
| `needs`               | array   | `[]`                        | Upstream jobs that must finish before this job starts.                       |
| `dependencies`        | array   | `[]`                        | Upstream jobs whose artifacts are fetched for this job.                      |
| `allow_failure`       | boolean | `false`                     | Allows the job to fail without failing the pipeline.                         |
| `schedule`            | string  | `never`                     | Scheduled-pipeline mode; supported values are `never`, `only`, and `always`. |
| `rules`               | array   | `[]`                        | Consumer rules inserted before the component's fallback rules.               |
| `<component-input>`   | string  | `<safe-default>`            | Purpose, accepted values, precedence, and operational effect.                |
| `<required-input>`    | string  | required                    | Required value with its format, source, and operational effect.              |

> [!NOTE]
> An input without a `default` in `spec:inputs` is required. Do not mark secret values as component inputs.

### 2.3. Outputs

<!-- List each ordinary artifact and typed GitLab report separately. Remove entries the component does not produce. -->

| Output                 | Access Method                    | Path                      | Expiry                | Conditions                   | Description                                        |
| ---------------------- | -------------------------------- | ------------------------- | --------------------- | ---------------------------- | -------------------------------------------------- |
| `requested output`     | `artifacts:paths`                | `<output-path>`           | `artifacts_expire_in` | Path is in `artifacts_paths` | Requested component output in the selected format. |
| `additional artifacts` | `artifacts:paths`                | `<artifacts_paths>`       | `artifacts_expire_in` | `when: always`               | Additional files selected by the consumer.         |
| `<gitlab-report>`      | `artifacts:reports:<report-key>` | `<generated-report-path>` | GitLab report expiry  | Valid report is available    | Typed report ingested by GitLab.                   |

> [!NOTE]
> State whether typed reports upload independently of the ordinary artifact `when` condition. Describe success, failure, and no-finding behavior without claiming a failed conversion produced valid output.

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

<!-- Retain one applicable credential model. Never include a secret value. -->

- No External Credential
  > The component requires no additional authentication beyond the identity supplied by GitLab CI/CD.

  | Resource       | Access         | Purpose                                       |
  | -------------- | -------------- | --------------------------------------------- |
  | `<GitLab API>` | `<Read/Write>` | `<Documented operation requiring API access>` |

- `<CI/CD Variable or Token Name>`
  > Identify where the masked and protected consumer-managed credential is used, its required scope, and the external destination that receives it. Do not expose the value in logs or examples.

  | Resource       | Access         | Purpose                                       |
  | -------------- | -------------- | --------------------------------------------- |
  | `<GitLab API>` | `<Read/Write>` | `<Documented operation requiring API access>` |
  | `<GitLab API>` | `<Read/Write>` | `<Documented operation requiring API access>` |

- `CI_JOB_TOKEN`
  > State the exact GitLab resource and operation for which the job token is used, including the destination and minimum scope.

### 3.3. Permissions

<!-- Separate runtime permissions from release or catalog-maintenance permissions. -->

| Resource                | Access | Purpose                                       |
| ----------------------- | ------ | --------------------------------------------- |
| Project checkout        | Read   | Analyze or package the tracked project files. |
| Component scanner image | Pull   | Start the pinned component job image.         |
| GitLab job artifacts    | Read   | Fetch declared upstream artifacts.            |
| GitLab job artifacts    | Write  | Publish configured output and reports.        |
| `<external-resource>`   | Read   | Perform the documented external operation.    |

> [!NOTE]
> Grant only the roles, scopes, and platform permissions required by the documented operations. Do not request administrative access without a concrete requirement.
