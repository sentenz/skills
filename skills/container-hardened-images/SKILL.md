---
name: container-hardened-images
description: Create, harden, or audit Linux container images and their release pipelines. Use for Container Hardened Images (CHI), Dockerfile or Containerfile security reviews, choosing Alpine, Distroless or scratch, non-root UID/GID and file permissions, build secrets, multi-platform digest pinning, read-only runtime failures, and verifying image SBOMs, provenance, signatures or admission policies.
---

# Container Hardened Images (CHI)

Preserve required workload behavior while reducing executable content, restricting privileges and tracing the released image to approved inputs.

## Scope

- **Audit:** Report findings without changing files.
- **Implementation:** Make the smallest compatible change and run relevant checks.
- **Release or lifecycle review:** Verify relevant evidence and identify promotion or maintenance blockers.

Keep release, signing and deployment operations within the authorized scope. Distinguish image defaults, deployment enforcement and registry evidence throughout.

## Establish the workload contract
- Inspect the build context, ignore rules, Dockerfile or Containerfile, dependency locks, CI targets and deployment configuration.
- Trace each shipped stage, including inherited defaults, build arguments and runtime overrides.
- Record platform and runtime requirements: target platforms, binary format, libc and loader, language runtime, CA certificates and account lookups.
- Record operational requirements: writable paths, ports, probes, startup arguments and shutdown behavior.
- Identify project rules for trusted inputs, release evidence and vulnerability exceptions. Flag missing facts that could change the decision.

## Choose and pin inputs

Read [build patterns](references/build-patterns.md) when selecting a runtime, adapting a build or final stage, or handling private dependencies.

1. Choose a supported base with the fewest unnecessary components; image size alone is a poor proxy for attack surface. Explain any retained shell, package manager or diagnostic tool.
   - Alpine: check musl compatibility.
   - Distroless: check the exact variant for dynamic or language runtimes.
   - `scratch`: verify every required asset.
2. Pin every external builder, runtime and image source to an approved `@sha256:` digest; exempt `scratch` and local stage aliases. Check resolved values and allowed overrides. Tags can move; a digest alone cannot authenticate a publisher.
3. For multiple architectures, select an approved index covering the required platforms, map its child manifests and build the matching artifact for each target.

If an approved digest is unavailable, report the unresolved input. Keep placeholders in clearly marked templates, never in deployable files.

## Isolate the build

- Restrict the context with `.dockerignore` and explicit `COPY` paths. Exclude source history, local credentials, development settings and unrelated outputs.
- Keep build tools and tests in separate stages; transfer only required artifacts and data into the final image.
- Use project lockfiles and checksums, verify downloads and restrict network access after dependency resolution.
- Clean package indexes in the layer that creates them. Control toolchains, timestamps (e.g. `SOURCE_DATE_EPOCH`) and embedded build paths where supported. Compare independent builds before claiming reproducibility.
- Use temporary [BuildKit secret or SSH mounts](https://docs.docker.com/build/building/secrets/) only in trusted steps. Avoid credentials in `ARG`, `ENV`, `ADD`, `COPY`, command text and logs; deletion in a later layer leaves earlier bytes recoverable.
- If exposure is plausible, redact the value, identify affected artifacts, recommend prompt revocation or rotation and rebuild from clean inputs.

## Set runtime defaults

### Identity

- Set a fixed, non-zero numeric `USER UID:GID` in each released Linux stage. Prevent build arguments from selecting zero.
- Inspect the final configuration, including inherited defaults. An empty image user defaults to root unless overridden at runtime.
- Check supplementary groups, user namespace mappings, bind mounts and orchestrator overrides.

### Filesystem

- Give immutable code and configuration to a different owner from the process. A file owner can change its mode, and a writable parent permits replacement.
- Use, for example, root-owned `0555` executables and `0444` public configuration, or `0550` and `0440` with an authorized group. Check access to each directory along the path.
- Remove unnecessary setuid/setgid bits and file capabilities.
- Isolate writable state in dedicated paths with required ownership. Restrict write access to the intended user or group; account for mount permissions hiding image-layer ownership.
- Verify read-only root filesystem support with only the required volumes or temporary mounts.

### Process and metadata

- Set an absolute `WORKDIR` and JSON exec-form `ENTRYPOINT` and `CMD` as appropriate. Preserve argument forwarding, probes and signal handling.
- Keep `ENV` defaults non-sensitive. Record safe `org.opencontainers.image.*` metadata such as source, revision, version, created and licenses. Distinguish image config labels from manifest or index annotations.

## Verify the candidate and release

Read [verification and release evidence](references/verification.md) when checking build inputs, image defaults and layers, runtime behavior, release claims, admission or lifecycle policy. Choose checks that answer the request.

| Evidence | Verify |
| --- | --- |
| Source and resolved build inputs | Release stages, overrides and dependencies conform to approved policy. |
| Per-platform image config, filesystem and layers | Identity, access modes and runtime contents are correct; layers and metadata do not expose sensitive material. |
| Observed process behavior | Startup, useful work and shutdown succeed under intended restrictions. |
| Registry and admission records | The actual deployment digest has trusted signatures, matching SBOM and provenance, and an acceptable vulnerability assessment. |

- Separate findings by enforcement point. Dropping capabilities, applying seccomp, preventing privilege escalation and mounting the root filesystem read-only require runtime or orchestrator support.
- Verify image defaults before testing runtime overrides. A source-only review cannot establish runtime behavior or release integrity.
- For lifecycle reviews, check recurring scans, vulnerability dispositions and rebuild triggers. Track support deadlines, superseded digests, rollback requirements and retention of signed evidence.

## Report the result

- Lead with the most consequential finding or change.
- For each issue, cite the affected path and line, stage or digest. Explain impact, concrete fix and verification step.
- Classify each check as passed, failed or unverified. Include the command or evidence, platform and remaining blockers.
- State compatibility assumptions, policy exceptions and missing evidence that affect promotion.
- Keep secrets out of reports.

Example: `COPY --chown=10001:10001 --chmod=0550` followed by `USER 10001:10001` lets the process restore write permission. Change ownership to `0:10001`, retain `0550` and verify the parent directory is protected.

## Standards and documentation

- NIST [Application Container Security Guide](https://csrc.nist.gov/publications/detail/sp/800-190/final)
- OCI [Image Format](https://github.com/opencontainers/image-spec) and [Distribution](https://github.com/opencontainers/distribution-spec) specifications
- Docker [Dockerfile reference](https://docs.docker.com/reference/dockerfile/), [build best practices](https://docs.docker.com/build/building/best-practices/) and [reproducible builds](https://docs.docker.com/build/ci/github-actions/reproducible-builds/)
- Kubernetes [security contexts](https://kubernetes.io/docs/tasks/configure-pod-container/security-context/) and Sigstore [Policy Controller](https://docs.sigstore.dev/policy-controller/overview/)
