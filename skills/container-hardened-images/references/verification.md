# Image verification and release evidence

## Check the build inputs

- Trace each released target through the Dockerfile, build arguments, named contexts and CI overrides.
- Inspect resolved external references, including external `COPY --from` and `RUN --mount=from` sources. Check registry, publisher, approved digest and support status. Apply the same trust policy to the build frontend and toolchain.
- For a registry reference in `IMAGE_REF`, inspect the [OCI image index](https://github.com/opencontainers/image-spec/blob/main/image-index.md) with `docker buildx imagetools inspect "$IMAGE_REF"`.
- Record the index digest and map each required OS, architecture and variant to a child manifest digest. Exclude attestation descriptors from the runnable platform count. A single-platform manifest can serve one matching target.
- Validate the actual binary and behavior on every claimed platform.

## Check local image defaults and files

### Preconditions

- Use an isolated test environment with an approved local image, Docker and GNU tar.
- Set `IMAGE` to its immutable local image ID. Record the registry digest separately; the local configuration ID and registry manifest digest identify different objects.
- Repeat for each platform.

### Procedure

Run these Bash checks without calling a shell inside the image.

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

### Interpret the evidence

- The format check rejects names, missing IDs, zero and noncanonical numbers. Validate UID ranges and mappings against the deployment.
- Review the file listing privately for ownership, parent-directory traversal and write access, world-writable paths, setuid/setgid files and unexpected tools. Follow symlinks to their targets.
- Check file capabilities and ACLs with tooling that preserves these attributes.
- Inspect **each layer** with a layer-aware tool such as `dive`, including deleted files. [Export](https://docs.docker.com/reference/cli/docker/container/export/) shows only the merged filesystem and excludes mounted volume contents.
- Scan for secrets in layers, image configuration, history, build logs, caches and attestations. Redact findings; avoid printing full environment or history values.
- Scan OS packages, application dependencies and embedded components with current vulnerability data.

## Exercise the service

### Preconditions

- Use the default entrypoint and identity for the first run; a `--user` override could mask a broken image.
- For a trusted long-running service that only writes temporary files, adapt the Bash template in a separate script.
- Set `TEST_NETWORK` to an isolated network with required test dependencies.
- Set `PROBE` to a trusted host executable that takes a container ID, waits for readiness with a timeout, exercises the service and exits non-zero on failure.

### Procedure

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

### Interpret the evidence

- Check startup, DNS, TLS, representative work and writes to required mounts.
- Confirm effective UID, GID and groups using runtime telemetry or a trusted external inspector. Test deployment overrides separately.
- For a CLI, exercise representative input and assert output and exit status instead of using a service probe.
- Verify graceful shutdown using the application's drain or flush evidence, elapsed time and expected exit status. A successful `docker stop` alone can hide a forced kill.
- Adjust the deadline and writable mounts to the workload. Prefer a private `0700` tmpfs with mapped UID and GID when sharing `/tmp` is unnecessary.
- Record failed, skipped or unavailable checks explicitly.

## Verify the release by digest

1. **Capture composition.** Generate an [SPDX](https://spdx.dev/) or [CycloneDX](https://cyclonedx.org/) SBOM for each platform.
   - Compare contents to expected runtime packages and language dependencies.
   - Check coverage of statically linked components.
2. **Capture lineage.** Request [BuildKit attestations](https://docs.docker.com/build/metadata/attestations/) with `--sbom=true` and a provenance mode meeting policy.
   - Review disclosure before `--provenance=mode=max`; it can expose build arguments.
   - Use an exporter and registry that retain attestations. Inspect the stored result.
3. **Authenticate the release.** After checks pass, use the authorized signing workflow to sign the immutable release digest and authenticate required attestations.
   - For keyless [Cosign verification](https://docs.sigstore.dev/cosign/verifying/verify/), constrain both signer identity and OIDC issuer to trusted policy values.
   - For KMS-backed signing, verify with the approved key.
   - Obtain trust roots independently of the artifact.
4. **Verify the claims.** Match each attestation's subject to its intended digest and check predicate type and signer.
   - Compare [SLSA provenance](https://slsa.dev/spec/v1.2/verifying-artifacts) with expected repository, revision, builder identity, build definition and inputs.
   - BuildKit can attach attestations for individual child manifests. Verify the signed index includes those children and check every required subject.
   - An image signature alone cannot establish that the SBOM is complete or that the builder is trusted.
5. **Enforce at admission.** Require the verified digest, signatures and claims again at deployment.
   - Test rejection of a mutable tag, untrusted signer, missing predicate, mismatched subject and disallowed revision.
   - Confirm the configured policy engine and verifier support the registry's evidence format.
   - Preserve evidence through registry copies and recheck the destination digest.

### Keyless signature check

For a read-only check, set `RELEASE` to `registry/repository@sha256:…` and supply the expected signer and issuer from policy. Verify attestations separately with the verifier for their format.

```bash
cosign verify --certificate-identity "${SIGNER:?Set the expected signing identity}" \
    --certificate-oidc-issuer "${ISSUER:?Set the trusted OIDC issuer}" \
    "${RELEASE:?Set the immutable registry reference}"
```

## Maintain approved images

- Scan before promotion and rescan stored digests as advisories change.
- Record scanner and database versions, affected component, fix availability, exposure and reachability. Apply project severity and exception rules; treat gaps in scan coverage as unresolved.
- Document justified vulnerability status in a [VEX statement](https://github.com/openvex/spec) tied to the affected product, version or digest and vulnerability. Require evidence for `not_affected`; assign an owner and review date to exceptions.
- Rebuild and reverify after relevant base updates, fixes or policy triggers. Plan migration before distribution and language runtime end of life.
- Block obsolete digests according to policy, enforce immutable production tags and retain rollback images with signatures, SBOMs and audit records through the retention window.
