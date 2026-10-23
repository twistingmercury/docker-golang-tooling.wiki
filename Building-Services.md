# Building Services

A service build has two stages. The `build` stage generates the docs, runs the
checks and tests, and compiles the binary. The `final` stage starts from
`scratch` and holds the binary, the CA certificates, and a license. The result
is a small, non-root image with a health check.

## Contents

- [The Dockerfile](#the-dockerfile)
- [Generate the docs](#generate-the-docs)
- [The final stage](#the-final-stage)
- [The build script](#the-build-script)
- [Alpine instead of scratch](#alpine-instead-of-scratch)
- [Health checks](#health-checks)
- [Lint config](#lint-config)

## The Dockerfile

[Back to contents](#contents)

Save this as `build/Dockerfile`. The build context is the repo root, so the paths
start there. The service's module lives in `src/`:

```dockerfile
#------------------------------------------------------------
# Stage 1: generate docs, run checks and tests, build the binary
#------------------------------------------------------------
FROM ghcr.io/twistingmercury/golang-tooling:go1.27.3@sha256:d9246e817f7288970bc956e6e41fabec69bb4be10eb287c9b14f4ca769fd5a05 AS build

ARG TARGETOS=linux
ARG TARGETARCH=amd64
ARG BUILD_VER=dev

ENV CGO_ENABLED=0

ARG LD_FLAGS="-s -w \
    -X 'example.com/widgetsvc/internal/version.version=${BUILD_VER}'"

WORKDIR /src

COPY src/go.mod src/go.sum ./
RUN go mod download
COPY src/. .

RUN swag init -g cmd/main/main.go -o docs/swagger --parseInternal

RUN test -z "$(goimports -l .)" || (goimports -l . && exit 1)
RUN golangci-lint run
RUN govulncheck ./...
RUN gosec -quiet -exclude-dir=tests ./...
RUN go test ./...

RUN GOOS="${TARGETOS}" GOARCH="${TARGETARCH}" \
    go build --ldflags "${LD_FLAGS}" -o /out/widgetsvc ./cmd/main


#------------------------------------------------------------
# Stage 2: runtime, minimal image
#------------------------------------------------------------
FROM scratch AS final

ARG BUILD_VER=dev

LABEL org.opencontainers.image.title="widgetsvc" \
    org.opencontainers.image.description="Example widget service" \
    org.opencontainers.image.source="https://github.com/example/widgetsvc" \
    org.opencontainers.image.licenses="Apache-2.0" \
    org.opencontainers.image.authors="Your Name" \
    org.opencontainers.image.version="${BUILD_VER}"

COPY --from=build /etc/ssl/certs/ca-certificates.crt /etc/ssl/certs/
COPY --from=build /out/widgetsvc /widgetsvc
COPY LICENSE /licenses/LICENSE

USER 65532:65532

EXPOSE 8080

HEALTHCHECK --interval=30s --timeout=5s --start-period=10s --retries=3 \
    CMD ["/widgetsvc", "--health"]

ENTRYPOINT ["/widgetsvc"]
```

The checks come before the binary, so a failing check stops the build before
anything is compiled into the image. To also fail on a dependency license, add a
`go-licenses check` line from [The Tools](The-Tools#go-licenses) after `gosec`.

`CGO_ENABLED=0` is set for the whole build stage, so the binary has no C
dependencies and runs on `scratch`. If you need cgo, see
[Alpine instead of scratch](#alpine-instead-of-scratch).

The checks run on your code, so a finding fails the build. A bare
`http.ListenAndServe` call fails gosec's G114 rule, which wants timeouts on every
server. Use an `http.Server` with a `ReadHeaderTimeout` instead. The build stopped
on this in testing.

## Generate the docs

[Back to contents](#contents)

The services generate Swagger 2.0 docs from comments in the code, with swag. Two
things to get right:

- Run `swag init` before the other checks. The code imports the generated
  package, so the build fails without it.
- Add the swag library to your `go.mod` at the same version as the `swag` CLI
  in the image, which is v1.16.6. Don't go by `swag -v`, it prints a stale
  version string. The generated `docs.go` imports the
  library, and the image only ships the CLI. Without it,
  the build fails with a `no required module provides package` error, which the
  [FAQ](FAQ-and-Troubleshooting#why-does-my-build-say-githubcomswaggoswag-is-missing)
  covers.

The general info block goes above `func main` in `cmd/main/main.go`:

```go
// @title       Widget API
// @version     1.0
// @description Says hello.
// @BasePath    /
```

Each handler gets a block above it, like this one:

```go
// Hello godoc
//
//	@Summary	Say hello
//	@Produce	json
//	@Success	200	{object}	Greeting
//	@Router		/hello [get]
func Hello(w http.ResponseWriter, _ *http.Request) {
```

Pass `--parseInternal` when the handlers live under `internal/`.

## The final stage

[Back to contents](#contents)

- `FROM scratch` has no shell, no package manager, and no users. The only files
  in the image are the ones you copy in.
- The CA certificates come from the build stage. Without them, HTTPS calls from
  the service fail with certificate errors.
- `USER 65532:65532` runs the process as a non-root user. The number is enough,
  since `scratch` has no user database.
- The OCI labels record where the image came from and which build made it. The
  build script fills in the version.
- `COPY LICENSE` ships the license with the image.

## The build script

[Back to contents](#contents)

This script builds the `final` stage and tags the result with the version and
`latest`. Set `IMAGE_NAME` to your registry path:

```bash
#!/usr/bin/env bash
set -euo pipefail

SCRIPT_DIR="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"
PROJ_ROOT="$(cd "${SCRIPT_DIR}/.." && pwd)"

IMAGE_NAME="${IMAGE_NAME:-ghcr.io/example/widgetsvc}"

BUILD_VER="${BUILD_VER:-$(git -C "${PROJ_ROOT}" describe --tags --abbrev=0 2>/dev/null || echo 'dev')}"

docker build --rm --no-cache --pull \
    --file "${SCRIPT_DIR}/Dockerfile" \
    --target final \
    --build-arg BUILD_VER="${BUILD_VER}" \
    --tag "${IMAGE_NAME}:${BUILD_VER}" \
    --tag "${IMAGE_NAME}:latest" \
    "${PROJ_ROOT}"
```

## Alpine instead of scratch

[Back to contents](#contents)

Use `alpine` for the final stage only when the binary needs something `scratch`
lacks. The usual reason is cgo: a cgo binary links against musl and needs its
loader at runtime, which Alpine has. Keep `CGO_ENABLED=1` in the build stage,
and replace the final stage:

```dockerfile
FROM alpine:latest AS final
COPY --from=build /out/widgetsvc /usr/local/bin/widgetsvc
ENTRYPOINT ["widgetsvc"]
```

Alpine also has a shell and a package manager, so the image is bigger and has
more to patch. Stick with `scratch` unless you need one of those.

## Health checks

[Back to contents](#contents)

`HEALTHCHECK` runs a new process at each interval, separate from the service. A
flag in that process can't see the running server's memory. The `--health` flag
in the example is a placeholder that exits 0, so replace it with a check that
makes sense for your service, like loading the config. If you need the running
server's own answer, have the flag call its health endpoint over the network.

Check that the flag exits 0 before you ship:

```bash
docker run --rm ghcr.io/example/widgetsvc:latest --health
echo $?
```

## Lint config

[Back to contents](#contents)

Keep a `.golangci.yml` in `src/`, next to your `go.mod`. The build runs
golangci-lint from the top of the copied `src/` folder, so the file has to sit
there. golangci-lint reads the config from the directory it runs in.

Each project sets its own rules. A common one is skipping test folders, as in:

```yaml
version: "2"

run:
  tests: false

linters:
  exclusions:
    paths:
      - tests/
```

Keep `gosec -exclude-dir` in the Dockerfile in step with the config, so the two
tools skip the same folders.
