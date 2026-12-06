---
name: multi-stage-dockerfile
description: Create or review multi-stage Dockerfiles for compiled and interpreted applications. Use when separating build and runtime dependencies, choosing a hardened runtime image, configuring non-root access, or improving build caching.
license: MIT
---

# Multi-stage Dockerfiles

Inspect the project's build manifest, lockfile, entrypoint, target platforms, and deployment configuration. Identify the executable or interpreter, native libraries, runtime data, and writable paths. Preserve the existing startup arguments, ports, signals, and health probes.

## Choose a runtime

Choose the smallest maintained image that satisfies the application's runtime and operational requirements. Use the following criteria for Linux containers.

| Runtime | Choose when | Check before shipping |
| --- | --- | --- |
| `scratch` | A self-contained binary can start in an empty filesystem. | Verify the binary's architecture and static linkage. Supply required CA roots, time-zone data, identity files, and writable directories explicitly. Plan for external debugging. |
| Distroless | The service needs a shell-free runtime with a known set of libraries or a language interpreter. | Match the specific variant to the artifact. For Google Distroless, choose static, glibc base, C++ runtime, or a language image as appropriate. Check the provider's tag, entrypoint, and user. Use a debug variant or ephemeral debug container for diagnosis. |
| Alpine | The workload requires a shell or packaged utilities and supports musl. | Use BusyBox and apk in the stages that need them. Build native extensions for the target musl ABI and test them there. Check vendor binaries and prebuilt wheels for glibc dependencies. |

Keep a compatible slim distribution when none of these fits. For a dynamically linked ELF, inspect the interpreter and shared-library requirements with `readelf -l` and `readelf -d` in the builder. Test runtime-loaded plugins separately. Measure the final image on the target platform and scan its shipped contents.

## Construct the stages

1. Name stages by purpose, such as `build`, `test`, and `runtime`. Use a maintained toolchain matching the project. Pin external images by digest when immutable inputs are required.
2. Copy dependency manifests and lockfiles before frequently changing sources when the package manager supports a separate restore step. Exclude local build output and credentials with `.dockerignore`. Use BuildKit secret or SSH mounts for private dependencies.
3. Build for the target architecture and ABI. Keep compilers, package caches, and development dependencies in the builder. Run any independent test stage explicitly in CI.
4. Copy the executable or application bundle and required production dependencies with `COPY --from`. Set runtime environment variables and use an exec-form entrypoint. For an image with an inherited language entrypoint, check how it combines with `CMD`.
5. Select a non-root identity compatible with deployment policy and mounted volumes. Inspect the chosen tag's configured user. For Google Distroless, a `:nonroot` variant commonly supplies UID 65532. On Alpine, create a dedicated user and group with explicit IDs. In `scratch`, set a numeric pair such as `USER 10001:10001`. Supply minimal passwd/group entries only if the application resolves names.
6. Keep application code and executables root-owned and readable or executable by the runtime user. Use numeric `COPY --chown=UID:GID` for directories or seed files the application must modify. Configure mounted-volume ownership separately.

## Example

For a dependency-free Go module with a main package at its root, pass the project's Go toolchain image as the `GO_IMAGE` build argument. This example assumes the application needs neither cgo nor external runtime data.

```dockerfile
ARG GO_IMAGE
FROM ${GO_IMAGE} AS build
WORKDIR /src
COPY . .
RUN CGO_ENABLED=0 go build -trimpath -o /out/app .

FROM scratch AS runtime
COPY --from=build /out/app /app
USER 10001:10001
ENTRYPOINT ["/app"]
```

## Verify the final image

Build the final target and start it with its configured user and entrypoint. Inspect the identity with `docker image inspect --format '{{.Config.User}}' IMAGE`. Exercise a representative operation, including HTTPS, native imports, or mounted-volume writes where applicable. For shell-free images, run probes through an application subcommand or an external endpoint. Report the chosen image, the dependency that justified it, and which checks ran.

[Container Hardened Images (sentenz/convention#609)](https://github.com/sentenz/convention/issues/609) · [Docker base images](https://docs.docker.com/build/building/base-images/) · [Google Distroless variants](https://github.com/GoogleContainerTools/distroless) · [Alpine Linux](https://www.alpinelinux.org/about/)
