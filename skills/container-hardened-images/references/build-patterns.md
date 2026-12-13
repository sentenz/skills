# Runtime Selection and Build Patterns

Runtime selection determines which executables, libraries, and data a container image supplies to a workload. Build isolation limits which inputs and credentials can reach the released filesystem.

The examples illustrate one [Go](https://go.dev/doc/toolchain) service and a separate private dependency installation. Apply the same controls through the project's existing build system, including buildpacks or direct image assembly.

- [1. Runtime Dependencies](#1-runtime-dependencies)
- [2. Base Image Selection](#2-base-image-selection)
- [3. Multi-Stage Build](#3-multi-stage-build)
  - [3.1. Build Context](#31-build-context)
  - [3.2. Target Platforms](#32-target-platforms)
- [4. Runtime Stages Selection](#4-runtime-stages-selection)
  - [4.1. Alpine Linux](#41-alpine-linux)
  - [4.2. Distroless](#42-distroless)
  - [4.3. Scratch](#43-scratch)
- [5. Private Dependencies](#5-private-dependencies)
  - [5.1. Registry Authentication](#51-registry-authentication)
  - [5.2. Repository Authentication](#52-repository-authentication)
- [6. References](#6-references)

## 1. Runtime Dependencies

The runtime inventory records what each released component needs on each target platform. Derive the inventory from manifests, artifact metadata, build outputs, and deployment specifications.

- Executables and Libraries
  > Identify interpreters, managed runtimes, native extensions, loaders, and transitive libraries. For Linux Executable and Linkable Format (ELF) binaries, inspect the architecture, interpreter, and linked libraries with `readelf -h -l -d`. Check dynamically loaded plugins separately.

- Runtime Data
  > Check certificate authority (CA) bundles, time zone and locale data, account lookups, and Domain Name System (DNS) resolution. A statically linked executable can still depend on external data.

- Startup Dependencies
  > Trace required launchers, probes, and scripts. Check whether a base change replaces inherited `CMD`, `ENTRYPOINT`, or `HEALTHCHECK` instructions. Exercise the resulting startup path.

## 2. Base Image Selection

Compare supported candidates against the runtime inventory. A missing dependency can justify retaining another distribution or assembling a custom filesystem.

| Base | Workload Requirement | Compatibility Check |
| :--- | :--- | :--- |
| [Alpine Linux](https://alpinelinux.org/) | A musl-compatible application requires packaged utilities or a shell. | Verify native dependencies against musl and account for BusyBox and `apk`. |
| [Distroless](https://github.com/GoogleContainerTools/distroless) | A shell-free image provides the required static, glibc, C++, or language runtime variant. | Verify the loader, libraries, certificates, and target platform. Reserve debug variants for diagnostics. |
| [`scratch`](https://docs.docker.com/build/building/base-images/) | The build supplies every required artifact and data file. | Supply trust stores, mount points, and account records as needed. Numeric identities work without `/etc/passwd`. |

For a mixed workload, trace the interface between components. A service that starts a native helper needs the helper and its libraries. A frontend compiler that only generates static assets can remain in the build environment.

## 3. Multi-Stage Build

A [multi-stage build](https://docs.docker.com/build/building/multi-stage/) isolates compilation from runtime assembly. This template assumes a single Go package with `main.go`, committed module files, and no dependency on cgo.

### 3.1. Build Context

The [`.dockerignore`](https://docs.docker.com/build/concepts/context/#dockerignore-files) allowlist below admits only the inputs used by the example. Check the context root, Dockerfile-specific ignore file, and last matching rule.

```plaintext
**
!go.mod
!go.sum
!main.go
```

Adapt the allowlist to include required generated inputs, workspace modules, and embedded assets. Exclude credentials, environment files, repository history, dependency caches, and unrelated binaries.

### 3.2. Target Platforms

[Cross-compilation](https://docs.docker.com/build/building/multi-platform/) separates the builder platform from the requested runtime platform. For `linux/amd64` and `linux/arm64` targets, select a builder compatible with the build host. For Alpine Linux or Distroless, choose a runtime index covering both targets. Independent builds can pin individual platform manifests. For cgo, use compatible native toolchains and libraries or build on each target.

> [!IMPORTANT]
> The Dockerfile examples are templates. Replace each digest placeholder with the 64 hexadecimal characters of the corresponding approved SHA-256 digest. Verify support for each selected release and platform before building.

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
```

Select a compatible Go toolchain with `sha256sum` available. `GOTOOLCHAIN=local` prevents automatic toolchain downloads. [Module verification](https://go.dev/ref/mod#go-mod-verify) checks the module cache. The final checksum comparison detects edits to `go.mod` and `go.sum` during the build.

Append one of the [runtime stages](#4-runtime-stages-selection) to complete the Dockerfile.

## 4. Runtime Stages Selection

Choose the stage that meets the [base image requirements](#2-base-image-selection). Each stage copies `/out/app` from the shared [builder](#32-target-platforms). Adapt permissions to the permitted identity range when the deployment assigns the runtime user.

### 4.1. Alpine Linux

Use Alpine Linux when the service needs a shell or packaged utilities. This stage creates a dedicated account without a writable home directory. Confirm that the numeric identifiers are available in the pinned base. Install any required packages from approved sources with `apk add --no-cache`.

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

The group can traverse the directory and execute the application. Root ownership prevents the application account from changing either mode.

### 4.2. Distroless

Use Distroless when a shell-free base provides the libraries and data the service needs. This example uses the static variant for the Go binary built without cgo.

```dockerfile
FROM gcr.io/distroless/static-debian13:nonroot@sha256:<runtime-digest> AS runtime
COPY --from=builder --chown=0:0 --chmod=0555 /out/app /workspace/app
WORKDIR /workspace
USER 65532:65532
ENTRYPOINT ["/workspace/app"]
```

Confirm the selected variant supports user identifier (UID) and group identifier (GID) `65532:65532`. Verify that `/workspace` and its ancestors permit traversal and prevent replacement. For group-only execution, pair `--chown=0:65532` with `--chmod=0550` and check the effective group.

### 4.3. Scratch

Use `scratch` when the build supplies every runtime dependency. This service requires outbound Transport Layer Security (TLS) connections. Verify the CA bundle path and trust policy in the builder or supply the bundle from another approved stage. Test certificate validation against the intended trust chain.

```dockerfile
FROM scratch AS runtime
COPY --from=builder --chown=0:0 --chmod=0444 /etc/ssl/certs/ca-certificates.crt /etc/ssl/certs/ca-certificates.crt
COPY --from=builder --chown=0:0 --chmod=0555 /out/app /workspace/app
WORKDIR /workspace
USER 10001:10001
ENTRYPOINT ["/workspace/app"]
```

## 5. Private Dependencies

Temporary credential mounts restrict access to the build step that resolves private dependencies. Review resulting files, logs, caches, and metadata for credential persistence.

### 5.1. Registry Authentication

For an [npm](https://docs.npmjs.com/cli/commands/npm-ci/) build with a root builder and lockfile, supply an external configuration file with `docker buildx build --secret id=npmrc,src="$HOME/.npmrc" .`. Use an isolated build context that excludes the credential file.

```dockerfile
COPY package.json package-lock.json ./
RUN --mount=type=secret,id=npmrc,target=/root/.npmrc,required=true \
    npm ci --ignore-scripts
```

Disable installation scripts where compatible. Run any required vetted scripts after the credential mount is removed.

### 5.2. Repository Authentication

For private Git dependencies, use [Secure Shell (SSH) mounts](https://docs.docker.com/build/building/secrets/#ssh-mounts) with verified host keys or an equivalent temporary authentication mechanism. Deliver runtime credentials separately.

## 6. References

- GNU Binutils [readelf](https://sourceware.org/binutils/docs/binutils/readelf.html) documentation.
- Alpine Linux [Alpine Linux](https://alpinelinux.org/) project page.
- GoogleContainerTools [Distroless](https://github.com/GoogleContainerTools/distroless) repository.
- Docker [Base Images](https://docs.docker.com/build/building/base-images/) documentation.
- Docker [Build Context](https://docs.docker.com/build/concepts/context/#dockerignore-files) documentation.
- Docker [Multi-Stage Builds](https://docs.docker.com/build/building/multi-stage/) documentation.
- Docker [Multi-Platform Builds](https://docs.docker.com/build/building/multi-platform/) documentation.
- Go [Toolchains](https://go.dev/doc/toolchain) documentation.
- Go [Module Verification](https://go.dev/ref/mod#go-mod-verify) documentation.
- npm [npm ci](https://docs.npmjs.com/cli/commands/npm-ci/) documentation.
- Docker [Build Secrets](https://docs.docker.com/build/building/secrets/) documentation.
