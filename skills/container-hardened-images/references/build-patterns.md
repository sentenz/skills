# Runtime selection and build patterns

## Identify runtime dependencies

- Inspect the release artifact for each target platform. For Linux ELF files, use `readelf -h -l -d` to check machine type, program interpreter and needed libraries without executing the binary.
- Follow transitive dependencies. Check dynamically loaded plugins, DNS and account lookups, locale or time zone data, trust stores, native extensions and scripts used by probes or entrypoints separately. A static binary can still require data files.

| Base | Choose when | Verify before switching |
| --- | --- | --- |
| [Alpine](https://alpinelinux.org/) | A musl-compatible workload needs a shell or packaged utilities. | Check native dependencies against musl. Account for BusyBox, `apk` and any extra tools in the runtime inventory. |
| [Distroless](https://github.com/GoogleContainerTools/distroless) | A static, glibc, C++ or language runtime variant supplies the required dependencies. | Check the exact variant, platform, loader, libraries and certificates. Standard variants lack a shell and package manager. Reserve debug variants for diagnostics. |
| [`scratch`](https://docs.docker.com/build/building/base-images/) | All required artifacts and data can be supplied explicitly. | Start with an empty filesystem. Supply any required CA bundle, time zone data, writable mount points and account records. A numeric `USER` works without a passwd file. |

- Keep a supported distribution that satisfies the workload when none of these options does.
- Record the dependency that justifies each retained utility.
- Test the real startup path, including any inherited `CMD`, `ENTRYPOINT` or `HEALTHCHECK` that a base change would replace.

## Restrict the build context

Use this [`.dockerignore`](https://docs.docker.com/build/concepts/context/#dockerignore-files) for the single-package Go example below. Extend it for actual source packages, embedded assets and generated inputs.

```text
**
!go.mod
!go.sum
!main.go
```

Verify the effective context root, Dockerfile-specific ignore file and last matching rule. Exclude credentials, VCS history, environment files, dependency caches and local binaries.

## Build for the target platform

### Preconditions

- Treat all fragments as templates. Replace each digest placeholder with the 64 hexadecimal characters of its approved SHA-256 digest. Resolve and verify every input before proposing a buildable change.
- Treat the distribution release as illustrative; confirm upstream support and project policy at the time of use.
- Use this [multi-stage build](https://docs.docker.com/build/building/multi-stage/) for a pure Go service with a committed `go.sum` and no cgo dependency. For cgo, use a matching toolchain and runtime or build natively.
- Choose a builder with a compatible [Go toolchain](https://go.dev/doc/toolchain) and `sha256sum`. Use a builder index covering the build host and a runtime index covering the target platforms.
- For [cross-compilation](https://docs.docker.com/build/building/multi-platform/), declare target arguments in the build stage. Keep the final stage on the requested target.

### Example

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

### Verification

- Check the module file checksum comparison for changes during the build. [Go module verification](https://go.dev/ref/mod#go-mod-verify) checks the module cache.
- Confirm the selected Distroless account and filesystem. A typical `:nonroot` variant provides UID and GID `65532`.
- Confirm that `/workspace` and its ancestors are searchable and protected from replacement.
- For group-only access, pair `--chown=0:65532` with `--chmod=0550` and check the effective group. Root-owned `0550` with group `0` would block this user.

## Alternative final stages

Replace only the final stage. Both variants consume `/out/app` from `builder`.

### Alpine

**Preconditions:** Use a dedicated ID that is free in the pinned base. Install only essential runtime packages from approved sources with `apk add --no-cache`.

**Example:** Create an account without a writable home.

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

### Scratch

**Preconditions:** The service makes outbound HTTPS requests. Verify the builder's CA bundle path and trust policy or source the bundle from another approved stage.

**Example:**

```dockerfile
FROM scratch AS runtime
COPY --from=builder --chown=0:0 --chmod=0444 /etc/ssl/certs/ca-certificates.crt /etc/ssl/certs/ca-certificates.crt
COPY --from=builder --chown=0:0 --chmod=0555 /out/app /workspace/app
WORKDIR /workspace
USER 10001:10001
ENTRYPOINT ["/workspace/app"]
```

**Verification:** Exercise certificate validation against the intended trust chain.

## Private dependencies

**Preconditions:** For an npm build with a root builder and lockfile, supply an external credentials file with `docker buildx build --secret id=npmrc,src="$HOME/.npmrc" .`. Mount it only for the trusted dependency step. Disable install scripts if compatible, then run required vetted build steps without credentials.

**Example:**

```dockerfile
COPY package.json package-lock.json ./
RUN --mount=type=secret,id=npmrc,target=/root/.npmrc,required=true \
    npm ci --ignore-scripts
```

- **Alternative:** Use [SSH mounts](https://docs.docker.com/build/building/secrets/#ssh-mounts) for private Git access with verified host keys.
- **Verification:** Review logs, caches and copied outputs for accidental persistence.
- **Runtime:** Deliver runtime secrets separately through orchestrator-managed mounts or a secret manager.
