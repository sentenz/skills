# Image Verification and Release Evidence

Image verification evaluates build inputs, image defaults, filesystem contents, and observed process behavior against the intended deployment requirements. Release evidence establishes the composition, provenance, and authentication of the deployed digest and supports admission and lifecycle decisions. Select inspection, execution, scanning, signing, and policy mechanisms supported by the workload and deployment. Commands and product-specific mechanisms in this reference illustrate verification objectives rather than mandatory tools. Use equivalent mechanisms that preserve evidence quality and policy conformance.

- [1. Check the Build Inputs](#1-check-the-build-inputs)
- [2. Check Local Image Defaults and Files](#2-check-local-image-defaults-and-files)
- [3. Exercise the Workload](#3-exercise-the-workload)
- [4. Verify the Release by Digest](#4-verify-the-release-by-digest)
- [5. Maintain Approved Images](#5-maintain-approved-images)
- [6. References](#6-references)

## 1. Check the Build Inputs

Trace every released target and artifact through the actual build definitions, dependency resolution, image assembly, and CI overrides. Inspect all resolved external references, including sources introduced by named contexts, stage references, or mount mechanisms where applicable. In Dockerfile-compatible builds, external `COPY --from` and `RUN --mount=from` sources are examples. Check the registry, publisher, approved immutable identifier, and support status. Review the build frontend, toolchain, and external inputs against the same trust policy.

Inspect the [OCI image index](https://github.com/opencontainers/image-spec/blob/main/image-index.md) or single-platform manifest with registry inspection tooling. For example, for a registry reference in `IMAGE_REF`, Docker Buildx provides `docker buildx imagetools inspect "$IMAGE_REF"`. For a shared index, record its digest and map each required OS, architecture and variant to a child manifest digest. Exclude attestation descriptors from the runnable platform count. For separate platform releases, record the manifest digest deployed to each platform and check the image configuration against that target. Validate the released artifacts and workload behavior on every claimed platform.

## 2. Check Local Image Defaults and Files

Use an isolated test environment with an approved image. Inspect its configuration, effective runtime identity, filesystem, layers, and metadata using tools suitable for the image format. Record immutable image identifiers and registry digests separately because a local configuration ID and a registry manifest digest identify different objects. Repeat for each platform. Verify the identity model required by policy, including dynamic non-root identities where applicable.

Example: The following Bash checks use Docker and GNU tar without calling a shell inside the image. They assume a policy requiring a fixed, non-zero numeric user and group in the image configuration. Set `IMAGE` to its immutable local image ID. For deployment-assigned identities, replace the fixed-ID assertion with checks for compatible image defaults, permitted identity ranges, effective identity enforcement, and filesystem access; do not treat an alternative identity model as a reason to permit root.

```bash
set -euo pipefail
: "${IMAGE:?Set IMAGE to a local image ID}"
user=$(docker image inspect --format '{{.Config.User}}' "$IMAGE")
if ! [[ "$user" =~ ^[1-9][0-9]*:[1-9][0-9]*$ ]]; then
    echo 'Expected a canonical non-zero numeric UID:GID' >&2
    exit 1
fi
docker image inspect --format '{{.Os}}/{{.Architecture}} {{.Config.WorkingDir}}' "$IMAGE"
(
    cid=$(docker create --pull=never "$IMAGE")
    trap 'docker rm -v "$cid" >/dev/null' EXIT
    docker export "$cid" | tar --numeric-owner -tvf -
)
```

The illustrative fixed-ID format check rejects names, missing IDs, zero, and noncanonical numbers. Review the file listing privately for ownership, parent-directory traversal and write access, world-writable paths, setuid/setgid files and unexpected tools. Follow symlinks to their targets. Check file capabilities and ACLs with tooling that preserves these attributes. Validate UID ranges and mappings against the deployment.

Inspect the merged filesystem and identify mount exclusions. For example, Docker [export](https://docs.docker.com/reference/cli/docker/container/export/) shows the merged filesystem and excludes mounted volume contents. Inspect each layer with a layer-aware tool such as `dive`, including deleted files. Scan for secrets in layers, image configuration, history, build logs, caches and attestations. Redact findings. Avoid printing full environment or history values. Scan OS packages, application dependencies and embedded components with current vulnerability data.

## 3. Exercise the Workload

Choose representative tests for the actual execution model, including services, command-line tools, batch jobs, multi-process applications, or specialized workloads. Inspect the image defaults first. Exercise the intended entrypoint and identity in an isolated environment, and distinguish image-default behavior from deployment-enforced overrides. An unintended identity override, such as Docker's `--user`, can mask a defective image. Do not execute an unsafe or unauthorized default merely to test it.

Example: The following Docker and Bash template applies to a trusted long-running service that only writes temporary files and supports the illustrated restrictions. Adapt its security flags, network, probes, mounts, and deadlines to the actual workload and policy. Set `TEST_NETWORK` to an isolated network with the required test dependencies. Set `PROBE` to a trusted host executable that takes a container ID, waits for readiness with a timeout, exercises the service and exits non-zero on failure.

```bash
set -euo pipefail
: "${IMAGE:?Set IMAGE to a local image ID}" "${TEST_NETWORK:?Set TEST_NETWORK}"
: "${PROBE:?Set PROBE to a trusted host-side test script}"
cid=$(docker run --detach --pull=never --network "$TEST_NETWORK" \
    --read-only --cap-drop=ALL --security-opt=no-new-privileges \
    --tmpfs /tmp:rw,noexec,nosuid,nodev,size=16m,mode=1777 "$IMAGE")
trap 'docker rm -fv "$cid" >/dev/null' EXIT
"$PROBE" "$cid"
docker stop --signal SIGTERM --timeout 15 "$cid"
docker inspect --format '{{.State.ExitCode}} {{.State.OOMKilled}}' "$cid"
```

Check startup or initialization, representative work, required connectivity (including DNS and TLS where applicable), and access to required mounts. For hardware-dependent or stateful workloads, exercise required devices, persistent data, resource limits, and recovery behavior under the intended restrictions. Confirm the effective UID, GID and groups using runtime telemetry or a trusted external inspector. Test the deployment's overrides separately. Exercise a CLI or batch job with representative inputs and assert expected outputs, side effects, and exit status instead of using a service probe. For multi-process workloads, verify required process supervision, child processes, and shutdown behavior.

For workloads requiring graceful shutdown, verify the application's drain or flush evidence, elapsed time, and expected exit status. A successful `docker stop` alone can hide a forced kill. Adjust the deadline and writable mounts to the workload. Where supported and appropriate, prefer a private temporary filesystem with mapped identity and restrictive permissions (for example, a `0700` tmpfs when sharing `/tmp` is unnecessary). Record failed, skipped or unavailable checks explicitly.

## 4. Verify the Release by Digest

1. Composition

    Generate a software bill of materials (SBOM) for each required platform using a policy-supported format, such as [SPDX](https://spdx.dev/) or [CycloneDX](https://cyclonedx.org/). Compare its contents to expected system packages, all relevant language ecosystems, native libraries, embedded dependencies, and generated artifacts. Check coverage of statically linked components where applicable.
2. Lineage

    Generate provenance and composition attestations using the actual build or release system and policy-required format and detail. For example, [BuildKit attestations](https://docs.docker.com/build/metadata/attestations/) support `--sbom=true` and provenance modes; review disclosure before `--provenance=mode=max` because it can expose build arguments. Use storage and publication mechanisms that retain the required evidence. Inspect the stored result.
3. Release Authentication

    After checks pass, use the authorized signing workflow to sign the immutable release digest and authenticate required attestations. Verify the signer using the trust mechanism required by policy. For keyless signing, constrain the signer identity and identity provider (for example, the OIDC issuer in [Cosign verification](https://docs.sigstore.dev/cosign/verifying/verify/)); for key-backed signing, verify with the approved key. Obtain trust roots independently of the artifact.
4. Claim Verification

    Match each attestation's subject to its intended digest and check predicate type and signer. Compare provenance with the expected repository, revision, builder identity, build definition, and inputs according to the applicable format and policy (for example, [SLSA provenance](https://slsa.dev/spec/v1.2/verifying-artifacts)). Some systems, including BuildKit, attach attestations to individual child manifests. Verify the signed index includes the relevant children when an index is used, and check every required subject. An image signature alone cannot establish that the SBOM is complete or that the builder is trusted.
5. Admission Enforcement

    Require the verified digest, signatures and claims again at deployment. Test rejection of a mutable tag, untrusted signer, missing predicate, mismatched subject and disallowed revision. Confirm the configured policy engine and verifier support the registry's evidence format. Preserve evidence through registry copies and recheck the destination digest.

Example: For a read-only keyless image signature check using Cosign, set `RELEASE` to `registry/repository@sha256:…` and supply the expected values from policy. Verify attestations separately with the verifier for their format.

```bash
cosign verify --certificate-identity "${SIGNER:?Set the expected signing identity}" \
    --certificate-oidc-issuer "${ISSUER:?Set the trusted OIDC issuer}" \
    "${RELEASE:?Set the immutable registry reference}"
```

## 5. Maintain Approved Images

Image maintenance covers vulnerability assessment, exception management, rebuild triggers, and evidence retention throughout the release lifecycle.

- Vulnerability Scanning
  > Scan before promotion and rescan stored digests as advisories change using tools that cover the workload's actual dependency ecosystems and artifact types. Record scanner and database versions, affected component, fix availability, exposure and reachability. Apply project severity and exception rules. Treat gaps in scan coverage as unresolved.

- Vulnerability Disposition
  > Document justified vulnerability status in a policy-accepted evidence format, for example a [Vulnerability Exploitability eXchange (VEX) statement](https://github.com/openvex/spec), tied to the affected product, version or digest, and vulnerability. Require evidence for `not_affected`. Assign an owner and review date to exceptions.

- Rebuild and Retention
  > Rebuild and reverify after relevant base updates, fixes or policy triggers. Plan migration before the end of support for any required distribution, runtime, or other relevant component. Block obsolete digests according to policy, enforce immutable production tags and retain rollback images with signatures, SBOMs and audit records through the retention window.

## 6. References

- OCI [Image Index](https://github.com/opencontainers/image-spec/blob/main/image-index.md) specification.
- Docker [Container export](https://docs.docker.com/reference/cli/docker/container/export/) documentation.
- SPDX [Project website](https://spdx.dev/) page.
- CycloneDX [Project website](https://cyclonedx.org/) page.
- Docker [BuildKit attestations](https://docs.docker.com/build/metadata/attestations/) documentation.
- Sigstore [Cosign verification](https://docs.sigstore.dev/cosign/verifying/verify/) documentation.
- SLSA [Verifying artifacts](https://slsa.dev/spec/v1.2/verifying-artifacts) specification.
- OpenVEX [Specification](https://github.com/openvex/spec) specification.
