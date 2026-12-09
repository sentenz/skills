---
name: container-hardened-images
description: Create, harden, or audit Linux container images and their release pipelines. Use for Container Hardened Images (CHI), Dockerfile or Containerfile security reviews, choosing Alpine, Distroless or scratch, non-root UID/GID and file permissions, build secrets, multi-platform digest pinning, read-only runtime failures, and verifying image SBOMs, provenance, signatures or admission policies.
---

# Container Hardened Images (CHI)

Container Hardened Images (CHI) are Linux container images that reduce executable content, restrict privileges, and establish traceability to approved inputs while preserving required workload behavior. The review distinguishes image defaults, deployment enforcement, and registry evidence.

- [1. Establish the Workload Contract](#1-establish-the-workload-contract)
- [2. Choose and Pin Inputs](#2-choose-and-pin-inputs)
- [3. Isolate the Build](#3-isolate-the-build)
- [4. Set Runtime Defaults](#4-set-runtime-defaults)
- [5. Verify the Candidate and Release](#5-verify-the-candidate-and-release)
- [6. Report the Result](#6-report-the-result)
- [7. References](#7-references)

## 1. Establish the Workload Contract

The workload contract establishes the scope of the review and the compatibility requirements of the released image.

- Review Scope
  > Identify the requested outcome. For an audit, report findings without changing files. For implementation, make the smallest compatible change and run the relevant checks. Keep release, signing and deployment operations within the authorized scope.

- Build and Deployment Configuration
  > Inspect the build context, ignore rules, Dockerfile or Containerfile, dependency locks, CI targets and deployment configuration. Trace each shipped stage, including inherited defaults, build arguments and runtime overrides.

- Workload Requirements
  > Record target platforms, binary format, libc and loader, language runtime, CA certificates, account lookups, writable paths, ports, probes, startup arguments and shutdown behavior. Identify project rules for trusted inputs, release evidence and vulnerability exceptions. Flag missing facts that could change the decision.

## 2. Choose and Pin Inputs

Input selection and digest pinning establish workload compatibility and traceability to approved build inputs. The [Runtime Selection and Build Patterns](references/build-patterns.md) reference provides a runtime selection matrix, a representative multi-stage build example in Go, alternative final stages, and private dependency guidance. The build patterns apply independently of programming language and toolchain.

- Base Image Selection
  > Select a supported base image with the fewest unnecessary components. Image size alone does not reliably indicate attack surface. Verify musl compatibility for Alpine, the specific Distroless variant for dynamic or language runtimes, and all required assets for `scratch`. Justify the retention of any shell, package manager, or diagnostic tool.

- Digest Pinning
  > Pin each external builder, runtime, and image source to an approved `@sha256:` digest. Exempt `scratch` and local stage aliases. Verify resolved values and permitted overrides. Tags are mutable, and a digest alone does not authenticate the publisher.

- Multi-Platform Compatibility
  > For multiple architectures, select an approved image index that covers the required platforms and map its child manifests. Build the corresponding artifact for each target platform. Report unresolved inputs when approved digests are unavailable. Restrict placeholders to explicitly identified templates and exclude them from deployable files.

## 3. Isolate the Build

Build isolation limits the inputs, dependencies, and credentials accessible during image construction.

- Build Context and Stages
  > Allow only required inputs through `.dockerignore` and explicit `COPY` paths. Keep source history, local credentials, development settings and unrelated outputs outside the context. Keep build tools and tests in separate stages. Transfer only required artifacts and data into the final image.

- Dependency and Build Integrity
  > Use project lockfiles and checksums, verify downloads, and restrict network access after dependency resolution. Clean package indexes in the layer that creates them. Control toolchains, timestamps (for example, `SOURCE_DATE_EPOCH`) and embedded build paths where supported. Compare independent builds before claiming reproducibility.

- Build Secrets
  > Use temporary [BuildKit secret or SSH mounts](https://docs.docker.com/build/building/secrets/) only in trusted steps. Avoid credentials in `ARG`, `ENV`, `ADD`, `COPY`, command text and logs. Deletion in a later layer leaves earlier bytes recoverable. If exposure is plausible, redact the value, identify affected artifacts, recommend prompt revocation or rotation and rebuild from clean inputs.

## 4. Set Runtime Defaults

Runtime defaults define the image identity, access permissions, writable state, and process configuration before deployment overrides are applied.

- Runtime Identity
  > Set a fixed, non-zero numeric `USER UID:GID` in each released Linux stage. Inspect the final configuration because the base may supply a user. An empty image user defaults to root unless overridden at runtime. Prevent build arguments from selecting zero. Check supplementary groups, user namespace mappings, bind mounts and orchestrator overrides.

- File Ownership and Permissions
  > Give immutable code and configuration to a different owner from the process. A file owner can change its mode, and a writable parent permits replacement. For example, use root-owned `0555` executables and `0444` public configuration, or `0550` and `0440` with an authorized group. Check access to each directory along the path. Remove unnecessary setuid/setgid bits and file capabilities.

- Writable State
  > Isolate writable state in dedicated paths with the required ownership. Account for mount permissions hiding image-layer ownership. Restrict write access to the intended user or group. Verify read-only root filesystem support with only the required volumes or temporary mounts.

- Process Configuration and Metadata
  > Set an absolute `WORKDIR` and JSON exec-form `ENTRYPOINT` and `CMD` as appropriate. Preserve argument forwarding, probes and signal handling. Keep `ENV` defaults non-sensitive. Record safe `org.opencontainers.image.*` metadata such as `source`, `revision`, `version`, `created`, and `licenses`. Distinguish image config labels from manifest or index annotations.

## 5. Verify the Candidate and Release

Follow [verification and release evidence](references/verification.md) for shell-free inspection, smoke tests, admission checks and lifecycle decisions. Choose checks that answer the request.

| Evidence | Evaluation Criteria |
| --- | --- |
| Source and resolved build inputs | Conformance of release stages, overrides, and dependencies to approved policy. |
| Per-platform image configuration, filesystem, and layers | Correct identity, access modes, and runtime contents; absence of sensitive material in layers and metadata. |
| Observed process behavior | Startup, useful work, and shutdown under intended restrictions. |
| Registry and admission records | Trusted signatures, matching software bill of materials (SBOM) and provenance, and an acceptable vulnerability assessment for the actual deployment digest. |

Separate findings by enforcement point. Dropping capabilities, applying seccomp, preventing privilege escalation and mounting the root filesystem read-only require runtime or orchestrator support. Verify the image defaults before testing those overrides. A source-only review cannot establish runtime behavior or release integrity.

For lifecycle reviews, check recurring scans, vulnerability dispositions and rebuild triggers. Track support deadlines, superseded digests, rollback requirements and retention of signed evidence.

## 6. Report the Result

Lead with the most consequential finding or change. For each issue, cite the affected path and line, stage or digest, explain the impact and give a concrete fix and verification step. For example, `COPY --chown=10001:10001 --chmod=0550` followed by `USER 10001:10001` allows the process to restore write permission. Change ownership to `0:10001`, retain `0550` and verify the parent directory is protected.

List checks as passed, failed or unverified with the command or evidence, platform and remaining blockers. State which compatibility assumptions, policy exceptions or missing evidence affect promotion. Keep secrets out of reports.

## 7. References

- NIST [Application Container Security Guide](https://csrc.nist.gov/publications/detail/sp/800-190/final) publication.
- OCI [Image Format](https://github.com/opencontainers/image-spec) specification.
- OCI [Distribution](https://github.com/opencontainers/distribution-spec) specification.
- Docker [Dockerfile reference](https://docs.docker.com/reference/dockerfile/) documentation.
- Docker [Build best practices](https://docs.docker.com/build/building/best-practices/) documentation.
- Docker [Reproducible builds](https://docs.docker.com/build/ci/github-actions/reproducible-builds/) documentation.
- Docker [Build secrets](https://docs.docker.com/build/building/secrets/) documentation.
- Kubernetes [Security contexts](https://kubernetes.io/docs/tasks/configure-pod-container/security-context/) documentation.
- Sigstore [Policy Controller](https://docs.sigstore.dev/policy-controller/overview/) documentation.
