# Runtime Selection and Build Patterns

Runtime selection and build patterns establish the dependencies, build inputs, and final image stages required by a containerized workload. The patterns cover target-platform compatibility, restricted build inputs, and private dependencies across image construction systems. The examples use specific technologies solely to illustrate security objectives; no language, runtime, distribution, builder, or package manager is prescribed. Apply an equivalent mechanism when the workload or available tooling differs.

- [1. Identify Runtime Dependencies](#1-identify-runtime-dependencies)
- [2. Restrict the Build Context](#2-restrict-the-build-context)
- [3. Build for the Target Platform](#3-build-for-the-target-platform)
- [4. Alternative Final Stages](#4-alternative-final-stages)
  - [4.1. Alpine](#41-alpine)
  - [4.2. Scratch](#42-scratch)
- [5. Private Dependencies](#5-private-dependencies)
- [6. References](#6-references)

## 1. Identify Runtime Dependencies

Inspect every released artifact and its runtime requirements for each target platform, including scripts, managed code, native binaries, shared libraries, generated assets, and combinations of these. Derive the runtime inventory from dependency manifests, artifact metadata, build outputs, and deployment requirements. Use inspection tools appropriate to each artifact format; for Linux Executable and Linkable Format (ELF) files, `readelf -h -l -d` can check machine type, the program interpreter, and required libraries without running the binary. Follow transitive dependencies. Check separately for dynamically loaded plugins, DNS and account lookups, locale or time zone data, trust stores, native extensions and scripts used by probes or entrypoints. A static binary can still require data files.

The following matrix illustrates several base image options. It is not exhaustive and does not establish a default or ranking.

| Base | Selection Criteria | Verification Criteria |
| --- | --- | --- |
| [Alpine](https://alpinelinux.org/) | A musl-compatible workload needs a shell or packaged utilities. | Check native dependencies against musl. Account for BusyBox, `apk` and any extra tools in the runtime inventory. |
| [Distroless](https://github.com/GoogleContainerTools/distroless) | A static, glibc, C++ or language runtime variant supplies the required dependencies. | Check the exact variant, platform, loader, libraries and certificates. Standard variants lack a shell and package manager. Reserve debug variants for diagnostics. |
| [`scratch`](https://docs.docker.com/build/building/base-images/) | All required artifacts and data can be supplied explicitly. | Start with an empty filesystem. Supply any required CA bundle, time zone data, writable mount points and account records. A numeric `USER` works without a passwd file. |

Retain or select another supported distribution or image assembly approach that satisfies the workload when these options do not. If the necessary runtime properties are unknown, identify the missing information instead of selecting a base from the matrix by default. Record the dependency that justifies each retained utility. Test the real startup path, including any inherited `CMD`, `ENTRYPOINT` or `HEALTHCHECK` that a base change would replace.

## 2. Restrict the Build Context

Declare required build inputs using the existing build system's supported context restrictions or input declarations. Include all required components in a mixed-language or multi-package build, including generated inputs and embedded assets, while excluding unrelated files and credentials.

Example: The following [`.dockerignore`](https://docs.docker.com/build/concepts/context/#dockerignore-files) applies only to the single-package Go example. Derive the actual allowlist from the workload rather than reusing these filenames. For Dockerfile-compatible builds, check the effective context root, Dockerfile-specific ignore file, and last matching rule. Keep credentials, version control system (VCS) history, environment files, dependency caches, and unrelated local binaries out of the context.

```plaintext
**
!go.mod
!go.sum
!main.go
```

## 3. Build for the Target Platform

Separate build, test, and runtime assembly according to the existing build system's artifact and dependency model. This may involve stages, isolated build environments, buildpacks, or direct image assembly. Determine the target platforms and select compatible toolchains and native or cross-platform build strategies for all components. Retain the mechanisms that meet the workload and policy rather than migrating to a particular builder.

The following Dockerfile fragments are illustrative templates. Replace each digest placeholder with the 64 hexadecimal characters of the corresponding approved SHA-256 digest. Resolve and verify each input before proposing a buildable change. The distribution release illustrates one variant. Confirm upstream support and project policy at the time of use.

Example: The following [multi-stage build](https://docs.docker.com/build/building/multi-stage/) illustrates the pattern using a pure Go service with a committed `go.sum` and no cgo dependency. Go serves as a representative example rather than a language or toolchain requirement. Adapt the builder, runtime, and dependency handling to the workload. This example uses a builder index covering the build host and a runtime index covering the target platforms. Separate per-platform builds can pin the corresponding manifest digests directly. For [cross-compilation](https://docs.docker.com/build/building/multi-platform/), declare target arguments in the build stage. Keep the final stage on the requested target. For cgo, use a matching toolchain and runtime or build natively.

```dockerfile
FROM --platform=$BUILDPLATFORM golang@sha256:<builder-digest> AS builder
WORKDIR /src
ENV GOTOOLCHAIN=local
COPY go.mod go.sum ./
RUN sha256sum go.mod go.sum > /tmp/modules.sha256 \
    && go mod download && go mod verify
COPY main.go ./
ARG TARGETOS
ARG TARGETARCH
RUN --network=none CGO_ENABLED=0 GOOS="$TARGETOS" GOARCH="$TARGETARCH" \
    go build -mod=readonly -trimpath -o /out/app . \
    && sha256sum -c /tmp/modules.sha256

FROM gcr.io/distroless/static-debian13:nonroot@sha256:<runtime-digest> AS runtime
COPY --from=builder --chown=0:0 --chmod=0555 /out/app /workspace/app
WORKDIR /workspace
USER 65532:65532
ENTRYPOINT ["/workspace/app"]
```

For this Go example, choose a builder with a compatible [Go toolchain](https://go.dev/doc/toolchain) and `sha256sum`. The checksum comparison detects module file changes during the build. [Go module verification](https://go.dev/ref/mod#go-mod-verify) checks the module cache.

For the illustrated Distroless stage, check the selected account and filesystem. A typical `:nonroot` variant provides UID and GID `65532`. Confirm that `/workspace` and its ancestors are searchable and protected from replacement. For group-only access, pair `--chown=0:65532` with `--chmod=0550` and check the effective group. Root-owned `0550` with group `0` would block this user.

## 4. Alternative Final Stages

The following alternative final stages apply to the preceding Go example only. Replace only its final stage; both variants consume `/out/app` from `builder`. Other workloads may require different artifacts, dependencies, permissions, startup commands, or base images. Where the deployment assigns a dynamic non-root identity, adapt image defaults and access permissions to its permitted identity model rather than copying the example IDs.

### 4.1. Alpine

Use a dedicated ID that is free in the pinned base. Install any essential runtime packages from approved sources with `apk add --no-cache`. The example creates an account without a writable home directory.

```dockerfile
FROM alpine@sha256:<alpine-digest> AS runtime
RUN addgroup -S -g 10001 appgroup \
    && adduser -S -D -H -h /workspace -G appgroup -u 10001 appuser \
    && mkdir -p /workspace \
    && chown 0:10001 /workspace \
    && chmod 0550 /workspace
COPY --from=builder --chown=0:10001 --chmod=0550 /out/app /workspace/app
WORKDIR /workspace
USER 10001:10001
ENTRYPOINT ["/workspace/app"]
```

### 4.2. Scratch

The example service makes outbound HTTPS requests. Verify the builder's CA bundle path and trust policy or source the bundle from another approved stage. Exercise certificate validation against the intended trust chain.

```dockerfile
FROM scratch AS runtime
COPY --from=builder --chown=0:0 --chmod=0444 /etc/ssl/certs/ca-certificates.crt /etc/ssl/certs/ca-certificates.crt
COPY --from=builder --chown=0:0 --chmod=0555 /out/app /workspace/app
WORKDIR /workspace
USER 10001:10001
ENTRYPOINT ["/workspace/app"]
```

## 5. Private Dependencies

Select the existing build system's temporary credential injection mechanism. Restrict its availability to the authenticated dependency operation and verify that neither secrets nor derived credentials persist in release artifacts, layers, logs, caches, or metadata.

Example: For an npm build with a root builder and lockfile, supply an external credentials file with `docker buildx build --secret id=npmrc,src="$HOME/.npmrc" .`. Mount it only for the trusted dependency step. Disable install scripts here if compatible, then run required vetted build steps without credentials.

```dockerfile
COPY package.json package-lock.json ./
RUN --mount=type=secret,id=npmrc,target=/root/.npmrc,required=true \
    npm ci --ignore-scripts
```

For builders that support them, [SSH mounts](https://docs.docker.com/build/building/secrets/#ssh-mounts) illustrate temporary private Git access with verified host keys. Use an equivalent authenticated, non-persistent mechanism for other tooling. Review logs, caches and copied outputs for accidental persistence. Deliver runtime secrets separately through orchestrator-managed mounts or a secret manager.

## 6. References

- Alpine Linux [Project website](https://alpinelinux.org/) page.
- GoogleContainerTools [Distroless](https://github.com/GoogleContainerTools/distroless) repository.
- Docker [Base images](https://docs.docker.com/build/building/base-images/) documentation.
- Docker [Build context](https://docs.docker.com/build/concepts/context/#dockerignore-files) documentation.
- Docker [Multi-stage builds](https://docs.docker.com/build/building/multi-stage/) documentation.
- Docker [Multi-platform builds](https://docs.docker.com/build/building/multi-platform/) documentation.
- Go [Toolchains](https://go.dev/doc/toolchain) documentation.
- Go [Module verification](https://go.dev/ref/mod#go-mod-verify) documentation.
- Docker [SSH mounts](https://docs.docker.com/build/building/secrets/#ssh-mounts) documentation.
