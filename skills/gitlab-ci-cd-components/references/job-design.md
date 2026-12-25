# Job Design and Safety

- [1. Job Contract](#1-job-contract)
  - [1.1. Identity and Execution Environment](#11-identity-and-execution-environment)
  - [1.2. Dependencies](#12-dependencies)
  - [1.3. Scripts](#13-scripts)
  - [1.4. Rules](#14-rules)
  - [1.5. Script Distribution](#15-script-distribution)
  - [1.6. Execution Phases](#16-execution-phases)
  - [1.7. Outputs and Artifacts](#17-outputs-and-artifacts)
- [2. Shell and Data Safety](#2-shell-and-data-safety)
  - [2.1. Scalar Values](#21-scalar-values)
  - [2.2. Array Values](#22-array-values)
  - [2.3. Paths and Secrets](#23-paths-and-secrets)
  - [2.4. Failure Propagation](#24-failure-propagation)

## 1. Job Contract

### 1.1. Identity and Execution Environment

- Job Identity
  > Namespace jobs and hidden templates. If multiple instances can run together, provide a unique name or prefix for each and check output paths, cache keys, and external destinations for collisions.

- Runner Selection
  > Identify supported executors, operating systems, architectures, interpreters, network access, and required services. Use tags when needed to select eligible runners. Verify the actual runtime on each supported executor.

- Host Execution
  > For shell executors, document host prerequisites and check them before changing the workspace. Do not rely on a job image to provision the host.

- Container Execution
  > Pin the image by digest where supported. Verify platform, shell, entry point, installed tools, and filesystem permissions. Document exceptions to immutable pinning. Override an entry point only when necessary for the runner to execute the job.

### 1.2. Dependencies

Record each dependency's source, compatible version, permissions, availability, and failure behavior. Minimize coupling to other jobs and consumer infrastructure.

| Dependency     | Guidance                                                                                                                               |
| -------------- | -------------------------------------------------------------------------------------------------------------------------------------- |
| Component      | Prefer the same revision for local components. Pin external components to an exact release or SHA.                                     |
| Execution      | Use stage order when sufficient. Add `needs` for explicit ordering. Use `needs:optional` only when the job can run without the producer. |
| Artifact       | With `needs`, set `artifacts` for each upstream job. Otherwise use `dependencies` to restrict downloads from earlier stages. |
| Runtime        | Declare interpreters, tools, modules, and packages in the [runtime contract](#15-script-distribution).                                 |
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

### 1.3. Scripts

- Shell Style
  > Use lowercase local variable names, quote dynamic file paths, check required commands and files, preserve the primary command's exit status, and emit actionable errors.

- Python Style
  > Keep argument parsing and file access at the entry point. Use importable functions with explicit parameters and return values. Follow repository formatting and typing conventions.

Start with the tool's native flags, output formats, and exit codes. Skip custom conversion when the native report meets the [target contract](reports.md#1-report-integration).

- Inline Commands
  > Keep straightforward setup and sequential CLI calls in the template when job tests cover the behavior. Choose [execution phases](#16-execution-phases) according to the documented status policy.

- Shell
  > Use Shell to initialize the environment, prepare directories, invoke tools, and coordinate their statuses. For a reusable sequence, let `run.sh` validate arguments and call functions. Keep reusable functions in a sourceable file when sourcing the entry point would execute the job.

- Python
  > Prefer Python when correctness depends on parsing records, normalizing paths, computing fingerprints, validating schemas, or handling complex branches. In `convert_report.py`, separate a function such as `convert(records)` from `main(argv)`. Guard execution with `if __name__ == "__main__":` so tests can import the module without running the CLI.

- Extraction
  > Extract substantial, repeated, or independently testable behavior when a standalone interface simplifies verification. A small parser may warrant extraction even when a longer list of independent commands stays inline. Call a single executable directly when a wrapper adds no orchestration.

- Interface
  > Document required arguments, environment variables, working directory, files, standard streams, dependencies, and exit codes. Map GitLab settings to that interface in the job. Keep pipeline context out of reusable functions. Send diagnostics to standard error and reserve standard output for documented results.

### 1.4. Rules

1. Pipeline Sources
    > Identify supported sources and conditions, including merge requests, tags, branch pushes, schedules, and downstream pipelines. Omit custom rules when the default behavior meets the contract.

2. Rule Precedence
    > Define inclusion, exclusion, manual execution, and blocking behavior for each case. Place specific exceptions before broader matches. GitLab omits the job when no rule matches.

3. Consumer Overrides
    > Specify whether consumer rules replace or extend defaults. Prepend them only when consumers may override later conditions. Test overlapping rules and avoid duplicate push and merge request pipelines.

The following example limits execution to scheduled pipelines and pushes to the default branch.

```yaml
rules:
  - if: '$CI_PIPELINE_SOURCE == "schedule"'
  - if: '$CI_PIPELINE_SOURCE == "push" && $CI_COMMIT_BRANCH == $CI_DEFAULT_BRANCH'
```

> [!NOTE]
> In the optional [schedule input example](component-contract.md#31-types-and-constraints), `never` excludes schedules, `only` excludes other sources, and `always` adds schedules to the otherwise eligible sources. Test each supported mode against the documented fallback.

### 1.5. Script Distribution

- Runtime Contract
  > Declare supported interpreter versions, Shell dialect (POSIX `sh` or Bash), CLI versions, and libraries. Match local and test environments to the runner and image. Invoke Bash explicitly for Bash features. Prefer preinstalled, pinned dependencies and the Python standard library. Pin packages installed at runtime. Justify additional interpreters against portability and maintenance costs.

- Container Image
  > Copy only the runtime scripts, modules, and required resources into a versioned image. For example, install both scanner scripts under `/opt/scanner/` and invoke `sh /opt/scanner/run.sh` from the job. Resolve the converter from its installed location and write reports under the consumer checkout. Pin the tested digest where supported.

- Immutable Reference
  > When an image is unsuitable, fetch a versioned bundle from the component project by immutable identifier. Verify its digest against a trusted pinned value before execution. Document network access and minimum permissions. Fail on retrieval or integrity errors. Never assume the consumer's `$CI_COMMIT_SHA` identifies the component revision.

- Build and Promotion
  > Build from the same sources exercised by unit tests. Install test frameworks, linters, and coverage tools separately in a development environment or test stage unless the delivered job itself requires them. Test the final package without mounting development sources, then promote that exact artifact. Do not maintain a second inline copy.

### 1.6. Execution Phases

Prefer a single job per component. Separate responsibilities through execution phases and testable scripts. Choose each phase by how its failure should affect the job and pipeline.

- `before_script`
  > Prepare the environment, resolve dependencies, initialize resources, and validate prerequisites. Stop on setup failures that prevent safe execution.

- `script`
  > Run the primary operation. Include mandatory processing when its failure must affect this job. Preserve the tool's status when processing succeeds.

- `after_script`
  > Prefer this phase for independent diagnostics, normalization, supplementary report conversion or validation, and cleanup when the primary result is authoritative. It runs in a fresh shell before artifact upload. By default, failures in this phase do not change the job status. Persist state in job-owned files and verify runner error settings.

> [!NOTE]
> Add a second job only when a documented requirement prevents single-job execution. See [Execution Patterns](reports.md#18-execution-patterns).

### 1.7. Outputs and Artifacts

- Output Contract
  > Identify each consumer-visible result, including generated files, build products, packages, documentation, diagnostics, reports, and external changes. Document its destination, availability, integrity checks, and behavior on failure. A check may communicate its outcome through job status alone.

- Delivery
  > Use `artifacts:paths` for files needed after a job and [GitLab Reports](reports.md) for typed results. Identify downstream consumers and any transfer dependencies. For external publication, document the destination, version, required permissions, and behavior on retry.

- Lifecycle
  > Choose collision-free names and project-relative artifact paths. Publish complete outputs, restrict access to intended readers, and set retention to cover downstream use. Set `artifacts:when` according to the purpose of the ordinary archive. Exclude secrets and stale files.

## 2. Shell and Data Safety

GitLab resolves component inputs before the runner executes commands. Every configurable input is consumer-controlled, so unsafe interpolation must not become executable shell syntax.

### 2.1. Scalar Values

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

### 2.2. Array Values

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

### 2.3. Paths and Secrets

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

### 2.4. Failure Propagation

- Setup and Execution
  > GitLab runs `before_script` and `script` together in one shell. Check prerequisites before starting the producer. Capture its status immediately. Name the failing step and resource in diagnostics without exposing sensitive data.

- Shell Boundaries
  > [Job execution](https://docs.gitlab.com/ci/jobs/job_execution/) starts `after_script` in a new shell with the working directory reset. Reestablish paths from `$CI_PROJECT_DIR`. Do not rely on prior exports, functions, aliases, directory changes, or installations outside the workspace.

- Execution State
  > Persist only the required data in job-owned files. Never source a status file.

- Error Policy
  > By default, a failure or timeout in [`after_script`](https://docs.gitlab.com/ci/yaml/#after_script) does not change the job status. Check [runner configuration](https://docs.gitlab.com/ci/runners/configure_runners/) for `AFTER_SCRIPT_IGNORE_ERRORS=false`, which can make errors blocking. Verify the effective policy before relying on supplementary processing.

- Interruption
  > Expect `after_script` on normal completion and `script_failure`. Other failures can bypass it. Cancellation during setup or execution can trigger it on supported versions. Check `CI_JOB_STATUS` for cancellation and verify that the producer recorded its result before processing.

- Timeouts
  > A job timeout normally skips `after_script`. Budget `RUNNER_SCRIPT_TIMEOUT` and `RUNNER_AFTER_SCRIPT_TIMEOUT` within the job timeout, leaving time for uploads.

- Cleanup
  > Diagnose cleanup failures separately. Remove only owned scratch files and retain validated outputs until collection. If cleanup must affect success, check it in the main execution path. Provide independent recovery for resources that can outlive an interrupted job.
