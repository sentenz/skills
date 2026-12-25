# GitLab Reports

- [1. Report Integration](#1-report-integration)
  - [1.1. Report Selection](#11-report-selection)
  - [1.2. Generation and Conversion](#12-generation-and-conversion)
  - [1.3. Report Validation](#13-report-validation)
  - [1.4. Artifact Publication and Lifecycle](#14-artifact-publication-and-lifecycle)
  - [1.5. Failure Propagation](#15-failure-propagation)
  - [1.6. Format-Specific Guidance](#16-format-specific-guidance)
  - [1.7. Code Quality Reports](#17-code-quality-reports)
  - [1.8. Execution Patterns](#18-execution-patterns)
    - [1.8.1. Supplementary Processing](#181-supplementary-processing)
    - [1.8.2. Mandatory Processing](#182-mandatory-processing)
    - [1.8.3. Independent Jobs](#183-independent-jobs)
  - [1.9. Unit Test Reports](#19-unit-test-reports)

## 1. Report Integration

### 1.1. Report Selection

Select a [testing and quality report](https://docs.gitlab.com/ci/testing/#testing-and-quality-reports) by the result GitLab should display. Individual views can have additional restrictions.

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

Check the [report type reference](https://docs.gitlab.com/ci/yaml/artifacts_reports/) for the target GitLab version and tier. Record the producer, accepted format, project-relative path, expected GitLab view, and behavior on failure or empty results. Keep unsupported diagnostics as ordinary artifacts.

### 1.2. Generation and Conversion

- Producer
  > Prefer the tool's native report, then a maintained reporter or converter. Use [custom scripts](job-design.md#13-scripts) only for remaining compatibility gaps. Keep logs separate from machine-readable data and avoid intermediate files unless needed for validation or diagnostics.

- Normalization
  > Preserve source meaning, including test outcomes, measurement units, locations, and classifications. Normalize only as the destination requires. Document mappings, keep identifiers stable, and use deterministic ordering where order has no meaning. Reject missing or ambiguous required values with an actionable diagnostic.

- Data Safety
  > Follow [Paths and Secrets](job-design.md#23-paths-and-secrets). Check embedded logs, assertion messages, URLs, and attachments for credentials and private workspace details. Redact sensitive values before publication.

### 1.3. Report Validation

1. File Integrity
    > Use a clean, job-specific output location. Confirm that each required path resolves to a fresh, readable file with the expected encoding and permitted size.

2. Report Structure
    > Parse the complete document or text stream. Validate against the supported schema version when available. Check required fields, types, and permitted values.

3. Semantic Validation
    > Check applicable invariants such as consistent test totals, resolvable source locations, or comparable measurement units. Confirm that GitLab supports the producer's format variant.

4. Empty Results
    > Accept only the format's documented representation after a successful operation. Treat absent, truncated, malformed, or incompatible required output as a failure. Never infer success from a zero-byte file.

### 1.4. Artifact Publication and Lifecycle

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

- Publication
  > Declare typed reports under `artifacts:reports`. Use `artifacts:expose_as` for a merge request link.

- Collection
  > Adding the same files to `paths` stores a second copy. Omit it unless needed. Here `when: always` controls the ordinary archive. Report upload is independent of that setting. Keep files until collection finishes and retain baselines long enough for comparison.

- Aggregation
  > Distinguish file selection within a job from combining results across jobs. Use lists or patterns only for keys that support them. Do not rely on a parent pipeline combining child report artifacts. Verify the resulting view separately from upload success.

### 1.5. Failure Propagation

Classify results using the producer's contract before choosing an [execution pattern](#18-execution-patterns).

| Outcome                                      | Response                                                                                                                    |
| -------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------- |
| Operational failure                          | Preserve the failure. Reject partial data even if a file exists.                                                            |
| Findings, policy violations, or failed tests | Process complete results only for documented statuses. Preserve the producer status and apply the declared blocking policy. |
| Conversion failure                           | Identify the rejected input or failed converter. Withhold partial output.                                                   |
| Validation failure                           | Identify the violated constraint. Keep invalid files outside artifact paths.                                                |
| Cleanup failure                              | Diagnose the affected resource and apply the [cleanup policy](job-design.md#24-failure-propagation).                                     |

> [!WARNING]
> If the producer and a required processing step both fail, record both outcomes. Use a distinct blocking status for processing failures so allowed finding codes cannot mask them. Supplementary failures require visible diagnostics even when the primary result stands. Never fabricate empty reports or suppress errors with a blanket success exit.

### 1.6. Format-Specific Guidance

- [Unit Testing](https://docs.gitlab.com/ci/testing/unit_test_reports/)
  > Use [JUnit XML paths and limits](#19-unit-test-reports). For split suites, `junit: [reports/unit.xml, reports/integration.xml]` collects both files. Check failed cases in the pipeline Tests tab and compare results against the target branch.

- [Code Coverage](https://docs.gitlab.com/ci/testing/code_coverage/coverage_visualization/)
  > Match `coverage_format` to `cobertura` or `jacoco`. A wildcard `path` merges matching reports. Verify paths against changed files for diff annotations. Keep each Cobertura file within 10 MiB and 100 `<source>` nodes. Use the separate `coverage` keyword for a percentage.

- [Code Quality](https://docs.gitlab.com/ci/testing/code_quality/)
  > Publish a JSON array through `artifacts:reports:codequality`. See [Code Quality Reports](#17-code-quality-reports) for field requirements and fingerprint rules.

- [Accessibility](https://docs.gitlab.com/ci/testing/accessibility_testing/)
  > Use the GitLab Pa11y integration's JSON output for the configured pages. The merge request can display results from multiple accessibility reports.

- [Browser Performance](https://docs.gitlab.com/ci/testing/browser_performance_testing/) and [Load Performance](https://docs.gitlab.com/ci/testing/load_performance_testing/)
  > Publish the sitespeed.io GitLab plugin report for browser measurements and the GitLab k6 summary for server load. Each merge request widget expects a single report of its type. Raw event streams are unsuitable.

- [Metrics](https://docs.gitlab.com/ci/testing/metrics_reports/)
  > Emit one sample per line, such as `build_seconds 12.5`, using compatible OpenMetrics text. Keep names and units consistent across branches. GitLab can display multiple reports and treats all metrics as new when the baseline has none.

- [License Scanning](https://docs.gitlab.com/user/compliance/license_scanning_of_cyclonedx_files/)
  > Supply CycloneDX SBOMs for supported ecosystems using GitLab's property taxonomy. Select files by name, list, pattern, or a combination of names and patterns. Directories are unsupported. Verify detected licenses on the target instance, including SPDX license expressions when used (GitLab 19.3 or later).

### 1.7. Code Quality Reports

```yaml
artifacts:
  reports:
    codequality: gl-code-quality-report.json
```

Use the [GitLab Code Quality format](https://docs.gitlab.com/ci/testing/code_quality/) directly. Avoid the deprecated CodeClimate-based CI/CD template. Write one UTF-8 JSON array without a byte order mark. A successful scan without findings produces `[]`.

| Field                  | Mapping and Validation                                                                                                                                                        |
| ---------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `description`          | Preserve useful finding and remediation text. Strip terminal control characters.                                                                                              |
| `check_name`           | Use a stable rule ID. Document a tool-level fallback only when no rule ID exists.                                                                                             |
| `fingerprint`          | Hash normalized rule, relative path, message, and stable source identity. Exclude timestamps, pipeline IDs, workspace prefixes, line-ending differences, and random ordering. |
| `severity`             | Map explicitly to `info`, `minor`, `major`, `critical`, or `blocker`. Reject unclassifiable values.                                                                           |
| `location.path`        | Remove known workspace prefixes and emit a repository-relative path without leading `./`.                                                                                     |
| `location.lines.begin` | Require a positive integer source line. GitLab also accepts `location.positions.begin.line`. Never invent a location.                                                        |

- Field Validation
  > Validate each finding against the field requirements above. Refer to the [Code Quality fixture](../assets/code-quality-report.json) for an example. Each entry must be an object with string values for the description, rule ID, fingerprint, severity, and path.

- Duplicate Findings
  > GitLab displays identical fingerprints from multiple reports as one finding. Verify that duplicates collapse and distinct findings remain visible.

### 1.8. Execution Patterns

#### 1.8.1. Supplementary Processing

Use `after_script` when the scanner determines job status. On success (`0`) or findings (`1`), the example `publish-quality` command converts the raw output and publishes the final file only after validation.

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

- Execution State
  > Read the scanner's exit code from the status file. Check the job ID to reject stale results. `CI_JOB_STATUS` alone cannot distinguish findings from execution errors.

- Failure Policy
  > Under the [default runner policy](job-design.md#24-failure-propagation), conversion or validation failures leave the scanner result intact. Verify that any runner overrides preserve the component contract.

> [!NOTE]
> Skip conversion after cancellation. The job token may no longer be valid.

#### 1.8.2. Mandatory Processing

Use `script` when the job must produce a valid report. Keep scanning and reporting in the same job.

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

- Exit Status
  > Return the scanner status after successful processing. Stop immediately on a scanner error that invalidates the output.

- Processing Failure
  > Log both statuses. In this example, a processing error takes precedence over findings. Ensure that processing failures remain blocking.

#### 1.8.3. Independent Jobs

Prefer a single job. Add a second job only when a documented requirement demands independent retries or an incompatible runtime. Account for scheduling, artifact transfer, permissions, and failure handling.

In this example, the processing job can retry conversion without repeating an expensive scan.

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

- Artifact Transfer
  > Only successful scans supply raw output. Retry processing while the artifact remains available. Use a clean workspace because GitLab restores artifacts before `before_script`.

- Access Control
  > Restrict access to raw data and check it for secrets before transfer.

- Failure Policy
  > Processing blocks the pipeline by default. Set `allow_failure: true` only on the processing job when its failure is advisory.

> [!NOTE]
> Prefer a single job when non-zero findings must yield a report. Setting `when: always` on ordinary artifacts does not guarantee that a downstream job runs after failure.

### 1.9. Unit Test Reports

Use `artifacts:reports:junit` for JUnit-compatible XML from a test runner. Specify a file, a glob, or an array of files and patterns. Each path must resolve to XML files.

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
