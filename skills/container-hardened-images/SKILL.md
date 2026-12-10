---
name: container-hardened-images
description: Create, harden, or audit Linux container images and release pipelines across programming languages, frameworks, runtimes, build systems, and technology stacks, including unspecified or mixed stacks. Use for Container Hardened Images (CHI), Dockerfile, Containerfile or other image construction reviews, base image selection, non-root execution and permissions, build secrets, multi-platform digest pinning, read-only runtime failures, and verifying image SBOMs, provenance, signatures or admission policies.
---

# Container Hardened Images (CHI)

Container Hardened Images (CHI) are Linux container images that reduce executable content, restrict privileges, and establish traceability to approved inputs while preserving required workload behavior. The review distinguishes image defaults, deployment enforcement, and registry evidence. The scope is Linux container images and their release pipelines, independent of application technologies and compatible image construction mechanisms.

- [1. Principles](#1-principles)
- [2. Establish the Workload Contract](#2-establish-the-workload-contract)
- [3. Choose and Pin Inputs](#3-choose-and-pin-inputs)
- [4. Isolate the Build](#4-isolate-the-build)
- [5. Set Runtime Defaults](#5-set-runtime-defaults)
- [6. Verify the Candidate and Release](#6-verify-the-candidate-and-release)
- [7. Report the Result](#7-report-the-result)
- [8. References](#8-references)

## 1. Principles

Hardening decisions derive from the workload's functional requirements, operational constraints, deployment environment, and applicable security policies.

- Technology Independence
  > Apply security objectives independently of programming languages, frameworks, runtimes, package managers, build systems, image tooling, and technology stacks. Select equivalent implementation mechanisms compatible with the established environment. Preserve existing tooling unless a change is required, justified, and within scope.

- Workload-Driven Adaptation
  > Derive decisions from the workload's actual dependencies, artifact formats, execution model, target platforms, and operational and security constraints. Account for mixed-language and multi-toolchain builds, including dependencies between components. Preserve required functionality and validate the resulting behavior.

- Evidence-Based Discovery
  > Establish the stack from explicit requirements, repository contents, dependency and build definitions, artifacts, and deployment specifications. Distinguish observed facts from inferences and unresolved requirements. Reconcile conflicting evidence before making consequential implementation choices.

- Unspecified Technologies
  > Do not infer a language, framework, runtime, build system, base image, or technology stack from an illustrative example or from missing information. When evidence is incomplete, inspect available inputs and provide technology-independent guidance or conditional alternatives. Request only material missing requirements when necessary for a compatible implementation or reliable verification. If selection is explicitly delegated, evaluate candidates against known requirements and disclose the rationale and remaining assumptions. Do not invent deployable inputs or claim verification without evidence.

- Illustrative Examples
  > Treat technology-specific commands, configurations, base images, toolchains, and implementation patterns in this skill and its references as non-normative illustrations, not defaults or prerequisites. Apply them only when their assumptions match the workload; adapt or replace them with equivalent mechanisms otherwise.

- Security Objectives
  > Distinguish mandatory policy outcomes from technology-specific mechanisms and recommended defaults. Do not bypass an applicable security requirement to accommodate a workload. Identify incompatible constraints, evaluate alternatives, and document unresolved controls or authorized exceptions with verification evidence.

## 2. Establish the Workload Contract

The workload contract establishes the scope of the review and the compatibility requirements of the released image.

- Review Scope
  > Identify the requested outcome. For an audit, report findings without changing files. For implementation, make the smallest compatible change and run the relevant checks. Keep release, signing and deployment operations within the authorized scope.

- Build and Deployment Configuration
  > Inspect available source, project and workspace manifests, build definitions, dependency manifests and locks, artifact metadata, image construction configuration, continuous integration (CI) targets, and deployment configuration. Identify all programming languages, frameworks, runtimes, package managers, build systems, and image tooling in use, including combinations and interdependencies. Trace each released target, stage or equivalent build phase, inherited defaults, resolved inputs, and runtime overrides.

- Workload Requirements
  > Record target platforms, executable or artifact formats, application binary interfaces (ABIs), native and managed runtimes, libc and loaders where applicable, transitive dependencies, trust stores, account lookups, writable paths, ports, probes, startup arguments, and shutdown behavior. Identify the execution model, state and storage needs, resource constraints, hardware or device access, identity mappings, and security policy. Account for services, batch jobs, command-line tools, multi-process workloads, and other execution models as applicable.

## 3. Choose and Pin Inputs

Input selection and digest pinning establish workload compatibility and traceability to approved build inputs. The [Runtime Selection and Build Patterns](references/build-patterns.md) reference provides a runtime selection matrix, a representative multi-stage build example in Go, alternative final stages, and private dependency guidance. The underlying security objectives apply independently of programming language and toolchain; the concrete mechanisms and example configurations depend on the workload.

- Base Image Selection
  > Select a supported base or explicitly assembled root filesystem that satisfies the established workload contract with the fewest unnecessary components. Image size alone does not reliably indicate attack surface. For example, when considering Alpine, Distroless, or `scratch`, verify musl compatibility, the specific runtime variant, or all required assets, respectively. Consider other supported bases when required; do not select a base solely because it appears in an example. Justify retained shells, package managers, and diagnostic tools.

- Digest Pinning
  > Pin external image inputs, including builders and runtime images, to approved immutable digests such as `@sha256:`. Verify resolved inputs and permitted overrides, including those introduced by an image construction system. For non-image inputs, use approved immutable identifiers or integrity checks appropriate to their format. Exempt `scratch` and local stage aliases from external image digest pinning. Tags are mutable, and a digest alone does not authenticate the publisher.

- Multi-Platform Compatibility
  > Verify an approved immutable image reference for each target platform. For a shared image index, record its digest and map each required platform to its child manifest digest. For independently released platforms, record and verify each platform’s manifest digest. Build the corresponding artifact for each target platform. Report unresolved inputs when approved digests are unavailable. Restrict placeholders to explicitly identified templates and exclude them from deployable files.

## 4. Isolate the Build

Build isolation limits the inputs, dependencies, and credentials accessible during image construction.

- Build Context and Stages
  > Restrict build inputs to required files and artifacts using the selected build system's context, allowlist, or input declaration mechanisms. For Dockerfile-compatible builds, `.dockerignore` and explicit `COPY` paths are examples. Exclude source history, local credentials, development settings, and unrelated outputs. Separate build tools and tests from released contents using stages or equivalent build and assembly boundaries. Transfer only required artifacts and data into the final image.

- Dependency and Build Integrity
  > Use the project's dependency locking, immutable input references, checksums, or equivalent integrity controls. Verify downloads and restrict network access after dependency resolution where compatible with the build. Prevent unnecessary package indexes and caches from entering released layers; clean them in the layer that creates them when applicable. Control toolchains, timestamps (for example, `SOURCE_DATE_EPOCH` where supported), and embedded build paths. Compare independent builds before claiming reproducibility.

- Build Secrets
  > Inject build credentials temporarily and only into trusted steps using the selected builder's secure mechanism, for example [BuildKit secret or SSH mounts](https://docs.docker.com/build/building/secrets/). Avoid credentials in persistent build arguments, environment defaults, copied inputs, command text, logs, caches, and metadata. Deletion in a later layer leaves earlier bytes recoverable. If exposure is plausible, redact the value, identify affected artifacts, recommend prompt revocation or rotation and rebuild from clean inputs.

## 5. Set Runtime Defaults

Runtime defaults define the image identity, access permissions, writable state, and process configuration before deployment overrides are applied.

- Runtime Identity
  > Establish non-root execution and least privilege for every released image. Where compatible with the deployment policy, set a fixed, non-zero numeric user and group in the image configuration (for example, `USER UID:GID`). Where deployment assigns an arbitrary non-root identity, configure the image and file access for the permitted identity range or group model and verify enforcement; retain a compatible non-root image default where possible. Inspect inherited defaults, since an empty image user defaults to root unless overridden. Prevent identity inputs from selecting root, and check supplementary groups, user namespace mappings, bind mounts, and deployment overrides. Document and verify any policy-authorized exception rather than silently weakening the control.

- File Ownership and Permissions
  > Protect immutable code and configuration from modification by the effective runtime identities, including dynamically assigned identities. A file owner can change its mode, and a writable parent permits replacement. For example, use root-owned `0555` executables and `0444` public configuration, or `0550` and `0440` with an authorized group when compatible. Check access to each directory along the path. Remove unnecessary setuid/setgid bits and file capabilities.

- Writable State
  > Isolate writable state in dedicated paths with the required ownership. Account for mount permissions hiding image-layer ownership. Restrict write access to the intended user or group. Verify read-only root filesystem support with only the required volumes or temporary mounts. If a workload cannot meet a required restriction, identify the incompatible behavior, evaluate compatible alternatives, and report any exception for policy approval.

- Process Configuration and Metadata
  > Configure an absolute working directory, explicit startup executable and arguments, and non-sensitive environment defaults as appropriate for the workload and image format. In Dockerfile-compatible builds, use `WORKDIR` and JSON exec-form `ENTRYPOINT` and `CMD` where applicable. Preserve framework initialization, argument forwarding, probes, and signal handling, including required process supervisors or launchers. Record safe `org.opencontainers.image.*` metadata such as `source`, `revision`, `version`, `created`, and `licenses`. Distinguish image config labels from manifest or index annotations.

## 6. Verify the Candidate and Release

Follow [verification and release evidence](references/verification.md) for shell-free inspection, workload tests, admission checks, and lifecycle decisions. Select verification mechanisms supported by the actual tooling and policy. Choose checks that answer the request and cover all required artifacts, platforms, and execution modes.

| Evidence | Evaluation Criteria |
| --- | --- |
| Source and resolved build inputs | Conformance of release stages, overrides, and dependencies to approved policy. |
| Per-platform image configuration, filesystem, and layers | Correct identity, access modes, and runtime contents; absence of sensitive material in layers and metadata. |
| Observed process behavior | Startup, useful work, and shutdown under intended restrictions. |
| Registry and admission records | Trusted signatures, matching software bill of materials (SBOM) and provenance, and an acceptable vulnerability assessment for the actual deployment digest. |

Separate findings by enforcement point. Dropping capabilities, applying seccomp, preventing privilege escalation and mounting the root filesystem read-only require runtime or orchestrator support. Verify the image defaults before testing those overrides. A source-only review cannot establish runtime behavior or release integrity.

For lifecycle reviews, check recurring scans, vulnerability dispositions and rebuild triggers. Track support deadlines, superseded digests, rollback requirements and retention of signed evidence.

## 7. Report the Result

Lead with the most consequential finding or change. For each issue, cite the affected path and line, stage or digest, explain the impact and give a concrete fix and verification step. For example, `COPY --chown=10001:10001 --chmod=0550` followed by `USER 10001:10001` allows the process to restore write permission. Change ownership to `0:10001`, retain `0550` and verify the parent directory is protected.

List checks as passed, failed or unverified with the command or evidence, platform and remaining blockers. Distinguish observed facts, inferred or assumed properties, unverified checks, unresolved inputs, and policy exceptions. State which affect implementation or promotion. Keep secrets out of reports.

## 8. References

- NIST [Application Container Security Guide](https://csrc.nist.gov/publications/detail/sp/800-190/final) publication.
- OCI [Image Format](https://github.com/opencontainers/image-spec) specification.
- OCI [Distribution](https://github.com/opencontainers/distribution-spec) specification.
- Docker [Dockerfile reference](https://docs.docker.com/reference/dockerfile/) documentation.
- Docker [Build best practices](https://docs.docker.com/build/building/best-practices/) documentation.
- Docker [Reproducible builds](https://docs.docker.com/build/ci/github-actions/reproducible-builds/) documentation.
- Docker [Build secrets](https://docs.docker.com/build/building/secrets/) documentation.
- Kubernetes [Security contexts](https://kubernetes.io/docs/tasks/configure-pod-container/security-context/) documentation.
- Sigstore [Policy Controller](https://docs.sigstore.dev/policy-controller/overview/) documentation.
