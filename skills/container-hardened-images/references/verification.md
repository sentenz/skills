# Image Verification and Release Evidence

Image verification evaluates build inputs, image contents, and observed process behavior against deployment requirements. Release evidence links the resulting artifact to its composition, build origin, and authorized signer.

Select checks supported by the workload and applicable policy. The examples use Docker and Bash for local inspection and Sigstore for signature verification. Equivalent mechanisms can establish the same evidence.

- [1. Artifact Identification](#1-artifact-identification)
  - [1.1. Build Inputs](#11-build-inputs)
  - [1.2. Platform Manifests](#12-platform-manifests)
  - [1.3. Local Test Artifact](#13-local-test-artifact)
- [2. Image Inspection](#2-image-inspection)
  - [2.1. Execution Identity](#21-execution-identity)
  - [2.2. Filesystem and Layers](#22-filesystem-and-layers)
- [3. Workload Verification](#3-workload-verification)
  - [3.1. Execution Models](#31-execution-models)
  - [3.2. Service Shutdown](#32-service-shutdown)
- [4. Release Verification](#4-release-verification)
  - [4.1. Composition and Provenance](#41-composition-and-provenance)
  - [4.2. Signature Verification](#42-signature-verification)
  - [4.3. Admission Decision](#43-admission-decision)
- [5. Lifecycle Management](#5-lifecycle-management)
- [6. References](#6-references)

## 1. Artifact Identification

Verification begins with the identity of the artifact under review. Record the registry manifest digest and the local image identifier separately. The meaning of a local identifier depends on the image store.

### 1.1. Build Inputs

Trace each target through dependency resolution, image assembly, and continuous integration (CI) overrides. Check the registry, publisher, approved digest, and support status of every resolved external input. Include the build frontend, toolchain, named contexts, and external sources referenced by `COPY --from` or `RUN --mount=from`.

### 1.2. Platform Manifests

Inspect the [Open Container Initiative (OCI) image index](https://github.com/opencontainers/image-spec/blob/main/image-index.md) or single-platform manifest. For a registry reference in `IMAGE_REF`, [Docker Buildx](https://docs.docker.com/reference/cli/docker/buildx/imagetools/inspect/) provides the following inspection command.

```bash
docker buildx imagetools inspect "${IMAGE_REF:?Set the registry reference}"
```

- Shared Index
  > Record the index digest and map each required operating system, architecture, and variant to a child manifest digest. Exclude attestation descriptors from the count of runnable platforms.

- Independent Manifests
  > Record each platform's deployment digest separately. Check its image configuration against the target platform and verify the corresponding workload on that platform.

### 1.3. Local Test Artifact

For each target, set `PLATFORM` to the approved operating system, architecture and optional variant. Set `IMAGE` to the repository and **platform manifest digest** from the approved mapping above. Use the independent manifest digest for a single-platform release. Run the following Docker examples in order in the same Bash session with [jq](https://jqlang.org/) and a Docker Engine supporting [platform-specific inspection](https://docs.docker.com/reference/cli/docker/image/inspect/) (API 1.49 or later).

```bash
set -euo pipefail
: "${PLATFORM:?Set the target platform}"
[[ "${IMAGE:?Set the platform manifest reference}" =~ ^[^@[:space:]]+@sha256:[0-9a-f]{64}$ ]] || exit 1
docker pull --platform "$PLATFORM" "$IMAGE"
image_id=$(docker image inspect --platform "$PLATFORM" "$IMAGE" | jq -er '.[0].Id | select(length > 0)')
printf 'platform=%s manifest=%s local_id=%s\n' "$PLATFORM" "$IMAGE" "$image_id"
```

Record this mapping with each test result and the parent index digest where applicable. Use the same digest reference for inspection and execution. If the link to the approved manifest cannot be established, mark release-specific runtime evidence as `Unverified`.

## 2. Image Inspection

Local inspection establishes the image defaults and filesystem contents before deployment overrides take effect. Repeat the checks for each platform in an isolated environment.

### 2.1. Execution Identity

The following example assumes a policy requiring a fixed, nonzero numeric user identifier (UID) and group identifier (GID). The commands inspect an approved image with Docker and GNU tar without invoking a shell inside the container.

```bash
set -euo pipefail
user=$(docker image inspect --format '{{.Config.User}}' "$IMAGE")
if ! [[ "$user" =~ ^[1-9][0-9]*:[1-9][0-9]*$ ]]; then
    echo 'Expected a canonical non-zero numeric UID:GID' >&2
    exit 1
fi
docker image inspect --format '{{.Os}}/{{.Architecture}} {{.Config.WorkingDir}}' "$IMAGE"
(
    cid=$(docker create --platform "$PLATFORM" --pull=never "$IMAGE")
    trap 'docker rm -v "$cid" >/dev/null' EXIT
    docker export "$cid" | tar --numeric-owner -tvf -
)
```

The expression checks the format of the identifiers. Validate numeric ranges and namespace mappings separately. For a platform-assigned identity, replace the fixed identity check with verification of the permitted range, enforced non-root execution, group membership, and file access.

### 2.2. Filesystem and Layers

- Merged Filesystem
  > Review ownership, parent directory traversal and replacement rights, writable paths, privileged executables, and unexpected tools. Resolve symbolic links within the image root. Inspect file capabilities and access control lists with tooling that preserves those attributes. [Docker export](https://docs.docker.com/reference/cli/docker/container/export/) excludes mounted volume contents.

- Individual Layers
  > Inspect each layer, including files deleted in later layers, with a tool such as [dive](https://github.com/wagoodman/dive). Scan layers, configuration, history, build logs, caches, and attestations for secrets. Review results privately and redact sensitive values.

## 3. Workload Verification

Runtime tests establish whether the application can perform its intended work under the required restrictions. Inspect defaults first. An identity override such as `--user` can conceal a defective image default. Avoid executing unsafe or unauthorized defaults.

### 3.1. Execution Models

| Workload | Representative Test | Expected Evidence |
| :--- | :--- | :--- |
| Service | Start, probe readiness, issue a request, and initiate shutdown. | Response, completed work, and graceful termination. |
| Batch Job or Command-Line Tool | Process representative input with the required mounts. | Expected output, side effects, and exit status. |
| Multi-Process Application | Exercise launch, child termination, and signal forwarding. | Supervision, child cleanup, and orderly shutdown. |
| Stateful Service | Write data, restart, and recover from persistent storage. | Correct access, persistence, and recovery. |
| Hardware-Dependent Job | Exercise the required device under deployment policy. | Compatible driver, permitted access, and correct results. |

Verify effective user and group identifiers through runtime telemetry or a trusted external inspector. Test actual deployment overrides separately. Check resource limits, name resolution, and Transport Layer Security (TLS) connections where applicable.

### 3.2. Service Shutdown

The example assumes a trusted service that uses a read-only root filesystem, writes application data only to `/tmp`, and exits with status zero on graceful shutdown. An inherited [VOLUME](https://docs.docker.com/reference/dockerfile/#volume) can introduce additional writable paths. Check the image declarations and the container's actual mounts against the workload policy.

Set `TEST_NETWORK` to an isolated network with test dependencies. Set `PROBE` to a trusted host executable that accepts the container ID and a phase. In `exercise`, enforce a readiness timeout and issue a representative request. In `shutdown`, verify from host-visible evidence for this run that the service handled the signal and completed pending work within 15 seconds. Return nonzero on failure or missing evidence in either phase.

```bash
(
    set -euo pipefail
    : "${TEST_NETWORK:?Set TEST_NETWORK}" "${PROBE:?Set the host-side probe}"
    : "${image_id:?Resolve the platform manifest first}"
    docker image inspect "$IMAGE" | jq -e '
        ((.[0].Config.Volumes // {} | keys) - ["/tmp"]) == []
        or error("Unexpected image volume")
    ' >/dev/null

    cid=$(docker create --platform "$PLATFORM" --pull=never --network "$TEST_NETWORK" \
        --read-only --cap-drop=ALL --security-opt=no-new-privileges \
        --tmpfs /tmp:rw,noexec,nosuid,nodev,size=16m,mode=1777 "$IMAGE")
    trap 'docker rm -fv "$cid" >/dev/null' EXIT

    check_service_container() {
        docker container inspect "$cid" | jq -e --arg id "$image_id" '
            .[0] | select(.Image == $id or error("Unexpected local image ID"))
            | (.HostConfig.ReadonlyRootfs == true
               and (.HostConfig.Tmpfs | keys) == ["/tmp"]
               and all(.Mounts[]?; .RW == false or (.Type == "tmpfs" and .Destination == "/tmp")))
              or error("Unexpected writable filesystem or mount")
        ' >/dev/null
    }
    check_service_container
    docker start "$cid"
    check_service_container
    "$PROBE" "$cid" exercise
    docker stop --signal SIGTERM --timeout 15 "$cid"
    docker container inspect "$cid" | jq -e '
        .[0].State | {Status, ExitCode, OOMKilled}
        | if .Status == "exited" and .ExitCode == 0 and .OOMKilled == false
          then . else error("Unexpected shutdown state: \(.)") end
    '
    "$PROBE" "$cid" shutdown
)
```

Adapt the expected exit status, deadline, probe and writable paths together. Inspect both `.HostConfig.Tmpfs` and `.Mounts` because Docker can report temporary filesystems separately. Prefer a private temporary filesystem with mode `0700` and matching ownership when shared access is unnecessary.

> [!WARNING]
> A successful [`docker stop`](https://docs.docker.com/reference/cli/docker/container/stop/) can follow a forced kill. Confirm that the application handled `SIGTERM` before the deadline.

## 4. Release Verification

A release decision depends on the exact artifact selected for deployment. Trace the relationship between each required manifest, its attestations, and the trusted release identity.

### 4.1. Composition and Provenance

- Software Bill of Materials (SBOM)
  > Generate an inventory for each required platform in a supported format such as [SPDX](https://spdx.dev/) or [CycloneDX](https://cyclonedx.org/). Check coverage of operating system packages, application dependencies, native libraries, statically linked components, and generated artifacts.

- Build Provenance
  > Compare the source repository, revision, builder identity, build definition, and resolved inputs against policy using the applicable provenance format, such as [Supply-chain Levels for Software Artifacts (SLSA)](https://slsa.dev/spec/v1.2/verifying-artifacts). Review sensitive build arguments before enabling detailed [BuildKit attestations](https://docs.docker.com/build/metadata/attestations/) with `--provenance=mode=max`.

- Subject Binding
  > Check the predicate type, signer, and subject digest of each required attestation. [BuildKit attestation manifests](https://docs.docker.com/build/metadata/attestations/attestation-storage/) can refer to individual platform manifests. Check the stored evidence against the selected child of the signed index.

### 4.2. Signature Verification

Use the authorized release workflow to sign the immutable digest and authenticate required attestations after the applicable checks pass. Obtain trust roots independently of the artifact. For key-backed signatures, verify with the approved key.

For keyless [Cosign verification](https://docs.sigstore.dev/cosign/verifying/verify/), supply the expected signer identity and OpenID Connect (OIDC) issuer from policy. Set `RELEASE` to the verified registry reference by digest. Verify each required attestation separately.

```bash
[[ "${RELEASE:?Set the immutable registry reference}" =~ ^[^@[:space:]]+@sha256:[0-9a-f]{64}$ ]] || exit 1
cosign verify --certificate-identity "${SIGNER:?Set the expected signing identity}" \
    --certificate-oidc-issuer "${ISSUER:?Set the trusted OIDC issuer}" \
    "$RELEASE"
```

### 4.3. Admission Decision

Require the verified digest, signatures, and claims at deployment. Confirm that the admission verifier supports the registry's evidence format. After a registry copy, compare the destination index's platform mapping with the approved child digests. If the index digest changes, require a trusted signature for the new index before deployment. Retain verified child evidence for unchanged subjects when policy permits.

The following example assumes a release policy requiring a trusted index signature and signed provenance and SBOMs for both target platforms.

| Target | Observed Evidence | Decision |
| :--- | :--- | :--- |
| Image Index | Signature matches the trusted release identity and issuer. | Accept the signature for this index. |
| `linux/amd64` | Both attestations identify the selected manifest. | Accept the verified claims for this platform. |
| `linux/arm64` | The SBOM matches. Provenance identifies a previous manifest. | Withhold promotion of the index. |

Require authenticated provenance for the selected `linux/arm64` digest and verify the claims before reconsidering the release. Test that admission denies a mismatched subject even when the signature is valid. Include separate rejection tests for mutable tags, untrusted signers, missing predicates, and disallowed revisions.

## 5. Lifecycle Management

Approval applies to a particular digest and the evidence available at review time. Changes in vulnerability data or upstream support can invalidate that decision.

- Vulnerability Assessment
  > Scan before promotion and rescan stored digests as advisories change. Record scanner and database versions, coverage gaps, affected components, fix availability, exposure, and reachability. Apply the project's severity thresholds.

- Vulnerability Disposition
  > Bind a [Vulnerability Exploitability eXchange (VEX)](https://github.com/openvex/spec) statement to the affected product, version or digest, and vulnerability. Require supporting evidence for `not_affected`. Assign an owner and review date to policy exceptions.

- Rebuild and Retirement
  > Rebuild and repeat verification after approved base updates, applicable fixes, or policy triggers. Plan migration before upstream support ends. Enforce immutable production tags and restrict superseded digests. Preserve rollback images, signatures, attestations, and audit records through the retention window.

## 6. References

- Open Container Initiative [Image Index](https://github.com/opencontainers/image-spec/blob/main/image-index.md) specification.
- Docker [Buildx Imagetools Inspect](https://docs.docker.com/reference/cli/docker/buildx/imagetools/inspect/) documentation.
- Docker [Container Export](https://docs.docker.com/reference/cli/docker/container/export/) documentation.
- wagoodman [dive](https://github.com/wagoodman/dive) repository.
- Docker [Container Stop](https://docs.docker.com/reference/cli/docker/container/stop/) documentation.
- SPDX [Software Package Data Exchange](https://spdx.dev/) project page.
- CycloneDX [CycloneDX](https://cyclonedx.org/) project page.
- Docker [Build Attestations](https://docs.docker.com/build/metadata/attestations/) documentation.
- Docker [Image Attestation Storage](https://docs.docker.com/build/metadata/attestations/attestation-storage/) documentation.
- Sigstore [Verifying Signatures](https://docs.sigstore.dev/cosign/verifying/verify/) documentation.
- SLSA [Verifying Artifacts](https://slsa.dev/spec/v1.2/verifying-artifacts) specification.
- OpenVEX [OpenVEX](https://github.com/openvex/spec) specification.
