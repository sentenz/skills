---
name: container-hardened-images
description: Create, harden, or audit Linux container images and assess release readiness across languages and build systems. Use for Container Hardened Images (CHI), Dockerfile or Containerfile security reviews, direct image assembly, base selection, multi-platform digest pinning, build secrets, non-root or read-only runtime failures, and verification of image signatures, SBOMs, provenance, or admission policies. Apply even when the technology stack is mixed or unspecified.
---

# Container Hardened Images (CHI)

Container Hardened Images (CHI) are container images configured to limit executable content, restrict process privileges, and trace released artifacts to approved inputs. Hardening preserves the dependencies and behavior required by the workload.

This skill covers Linux image construction, runtime verification, and release decisions. Image configuration establishes defaults. Deployment policies govern effective access, and registry evidence identifies the artifact that passed verification.

- [1. Principles](#1-principles)
- [2. Workload Assessment](#2-workload-assessment)
  - [2.1. Scope](#21-scope)
  - [2.2. Dependency Discovery](#22-dependency-discovery)
- [3. Image Construction](#3-image-construction)
  - [3.1. Base Images and Digests](#31-base-images-and-digests)
  - [3.2. Build Isolation](#32-build-isolation)
- [4. Runtime Configuration](#4-runtime-configuration)
  - [4.1. Process Identity](#41-process-identity)
  - [4.2. Filesystem Access](#42-filesystem-access)
  - [4.3. Startup and Metadata](#43-startup-and-metadata)
- [5. Verification and Reporting](#5-verification-and-reporting)
  - [5.1. Quality Gates](#51-quality-gates)
  - [5.2. Findings and Decisions](#52-findings-and-decisions)
- [6. References](#6-references)

## 1. Principles

Hardening decisions depend on the workload, the deployment environment, and the applicable security policy.

- Compatibility
  > Preserve the existing build system, runtime, and release tooling where they meet policy. Apply equivalent controls to staged builds, buildpacks, and direct image assembly. The examples illustrate specific workloads.

- Least Privilege
  > Limit each build step and runtime process to the files, credentials, devices, and operations it requires. Evaluate access after mounts and identity overrides take effect.

- Traceability
  > Associate each claim with a source location, observed process, or immutable artifact. A source review alone cannot establish runtime behavior or release integrity.

## 2. Workload Assessment

The assessment identifies the artifacts that reach production and the conditions under which they operate.

### 2.1. Scope

- Review
  > Inspect the supplied evidence and report findings without changing files. For a release decision, identify the required checks and the exact deployment target.

- Implementation
  > Make the smallest compatible change and run the relevant checks. Keep publication, signing, and deployment within the authorized scope.

### 2.2. Dependency Discovery

1. Trace the Build

    Follow each release target through source and workspace manifests, dependency locks, build definitions, continuous integration (CI) overrides, and image assembly. Identify which components generate assets, run during construction, or execute in production.

2. Trace the Process

    Record target platforms, executable formats, application binary interfaces (ABIs), interpreters, libraries, plugins, trust stores, and account lookups. Inspect inherited startup commands, launchers, arguments, ports, probes, and shutdown behavior.

3. Trace the Deployment

    Identify permitted identities, writable paths, storage persistence, resource limits, device access, and deployment overrides. Compare these requirements with the image defaults.

4. Resolve Uncertainty

    Distinguish observed facts from inferences. Reconcile conflicting evidence and request only missing information that changes the implementation or decision. If selection is delegated, compare compatible options and state the assumptions behind the recommendation.

> [!NOTE]
> The presence of `package.json` and `pom.xml` establishes two possible build inputs. Trace the resulting artifacts before requiring both runtimes in the image. When the stack is unknown, provide conditional guidance and leave deployable configuration unresolved.

## 3. Image Construction

Construction controls govern the origin of inputs, the isolation of build steps, and the contents of the final filesystem. Consult [Runtime Selection and Build Patterns](references/build-patterns.md) for base selection, platform constraints, and implementation examples.

### 3.1. Base Images and Digests

- Runtime Selection
  > Select a supported base or assemble a filesystem that satisfies the established dependencies. Justify retained shells, package managers, and diagnostic tools by their runtime function. Image size alone provides insufficient evidence of attack surface.

- Immutable Inputs
  > Pin external image inputs, including builders and runtime bases, to approved digests. Check publisher trust separately. Resolve overrides and external sources in [Dockerfile](https://docs.docker.com/reference/dockerfile/) instructions such as `FROM` and `COPY --from`. Local stage aliases and `scratch` require no registry digest.

- Platform Coverage
  > Map each required platform to a child manifest in the approved [Open Container Initiative (OCI) image index](https://github.com/opencontainers/image-spec/blob/main/image-index.md). For independent releases, verify the manifest deployed on each platform. Record missing approvals and confine digest placeholders to labeled templates.

### 3.2. Build Isolation

- Input Selection
  > Declare required files explicitly. Exclude source history, local credentials, development settings, and unrelated outputs. Separate compilation and testing from runtime assembly. Transfer only verified artifacts and required runtime data.

- Dependency Integrity
  > Enforce dependency locks, verify downloads, and restrict network access after resolution where feasible. Remove package indexes and caches in the layer that creates them. Control toolchain versions, embedded paths, and timestamps, including `SOURCE_DATE_EPOCH` where supported. Compare independent builds before claiming reproducibility.

- Credential Handling
  > Restrict temporary credentials to trusted steps through mechanisms such as [BuildKit secret mounts](https://docs.docker.com/build/building/secrets/). Exclude secrets from build arguments, environment defaults, copied inputs, command text, logs, caches, and metadata. Deliver runtime credentials through managed mounts or a secret manager.

> [!WARNING]
> Deleting a secret in a later layer leaves the original bytes recoverable. If exposure is plausible, redact the value, identify affected artifacts, and recommend revocation or rotation followed by a clean rebuild.

## 4. Runtime Configuration

The effective process identity and filesystem permissions determine whether the application can modify its own executable or access persistent state.

### 4.1. Process Identity

- Fixed Identity
  > Set a nonzero numeric user identifier (UID) and group identifier (GID), for example `USER 10001:10001`. Inspect the final inherited user. An empty user defaults to root. Reject build overrides that permit a zero UID or GID under this policy.

- Assigned Identity
  > Where the platform assigns non-root identities, support its permitted range and authorized groups. Retain a compatible non-root image default where possible. Test supplementary groups, user namespace mappings, bind mounts, and deployment overrides.

### 4.2. Filesystem Access

The examples assume an application group with GID `10001` and an unprivileged process. Adapt group access to the deployment policy.

| Resource | Example Ownership and Mode | Verification |
| :--- | :--- | :--- |
| Executable | `0:10001` with `0550` | The application group can execute the file and cannot replace it through a writable parent. |
| Static Configuration | `0:10001` with `0440` | The application group can read the file and cannot change its mode. |
| Public Assets | `0:0` with `0444` | Every permitted identity can read the files. |
| Mutable State | Dedicated volume or temporary mount | Only authorized identities can modify the required state. |

Check traversal and replacement rights on every parent directory. Remove unnecessary set-user-ID and set-group-ID bits and file capabilities. Recheck permissions after mounting storage because a mount can hide ownership established in the image. For persistent data and assigned identities, test recovery and updates under a second permitted UID.

### 4.3. Startup and Metadata

- Process Lifecycle
  > Set an absolute working directory and preserve required launchers, argument forwarding, probes, and supervision. Prefer JavaScript Object Notation (JSON) exec form for `ENTRYPOINT` and `CMD`. Verify that termination signals reach the application and that it completes shutdown within the allowed interval.

- Configuration
  > Keep only non-sensitive defaults in the image. Record applicable `org.opencontainers.image.*` metadata such as `source`, `revision`, `version`, `created`, and `licenses`. Distinguish configuration labels from manifest and index annotations.

## 5. Verification and Reporting

Use [Image Verification and Release Evidence](references/verification.md) for the checks relevant to the request. Record the platform, evidence, and outcome of each applicable check.

### 5.1. Quality Gates

| Evidence | Acceptance Criteria |
| :--- | :--- |
| Build Definition | Resolved inputs, dependencies, and overrides satisfy policy. |
| Image Contents | Configuration, layers, and file permissions satisfy the identity, content, and credential requirements. |
| Process Behavior | The workload starts, performs representative work, and terminates under the intended restrictions. |
| Release Evidence | Trusted signatures, a software bill of materials (SBOM), provenance, and vulnerability dispositions cover the required digests. |
| Deployment Policy | Admission rejects untrusted artifacts. The runtime enforces the required isolation and access restrictions. |

Check image defaults before testing [Kubernetes security contexts](https://kubernetes.io/docs/tasks/configure-pod-container/security-context/) or equivalent controls. Test a read-only root filesystem with only the required writable mounts. Drop unnecessary capabilities, apply the required system call filter, and prevent privilege escalation through runtime policy.

### 5.2. Findings and Decisions

1. State the Outcome

    Lead with the most consequential finding, change, or release decision. Mark checks as `Passed`, `Failed`, or `Unverified`. Withhold promotion when required evidence is missing or a mandatory control fails without an authorized exception.

2. Document the Evidence

    Cite the affected file and line, stage, or digest. Describe the impact, correction, and verification step. Separate observations from assumptions, missing inputs, and approved exceptions. Redact sensitive values.

3. Identify the Next Check

    Specify what would resolve each blocker. Include the relevant command or evidence, target platform, and expected result. Record any remaining policy conflict.

- File Ownership Finding
  > A process running as `10001:10001` owns the executable copied with `--chown=10001:10001 --chmod=0550`. The owner can restore write permission. Set `--chown=0:10001`, retain `0550`, and verify that the process can execute the file but cannot change its mode or replace it.

## 6. References

- Sentenz [Container Hardened Images (CHI)](https://github.com/sentenz/convention/issues/609) issue.
- National Institute of Standards and Technology [Application Container Security Guide](https://csrc.nist.gov/pubs/sp/800/190/final) publication.
- Open Container Initiative [Image Index](https://github.com/opencontainers/image-spec/blob/main/image-index.md) specification.
- Open Container Initiative [Image Annotations](https://github.com/opencontainers/image-spec/blob/main/annotations.md) specification.
- Docker [Dockerfile Reference](https://docs.docker.com/reference/dockerfile/) documentation.
- Docker [Build Secrets](https://docs.docker.com/build/building/secrets/) documentation.
- Docker [Reproducible Builds](https://docs.docker.com/build/ci/github-actions/reproducible-builds/) documentation.
- Kubernetes [Configure a Security Context for a Pod or Container](https://kubernetes.io/docs/tasks/configure-pod-container/security-context/) documentation.
