# Building CLIs

A CLI build runs the checks, then cross-compiles the binary for each platform
you ship. The last stage holds nothing but the binaries, and `build.sh` writes
them to a folder on your machine with `--output`. You never get an image.

## Contents

- [The Dockerfile](#the-dockerfile)
- [Version stamping](#version-stamping)
- [Race tests and static builds](#race-tests-and-static-builds)
- [The export stage](#the-export-stage)
- [The build script](#the-build-script)
- [Notes](#notes)

## The Dockerfile

[Back to contents](#contents)

Save this as `build/Dockerfile`. It assumes the module lives in `src/` and the
main package is `./cmd/main`:

```dockerfile
FROM ghcr.io/twistingmercury/golang-tooling:go1.27.3@sha256:60a777759a496e462a953a9d17e2ae4b85d00ed9b0f2a8b040515e9774a6aaae AS builder

ARG BUILD_VER=dev

ARG LD_FLAGS="-s -w -X 'example.com/widgetctl/internal/version.version=${BUILD_VER}'"

WORKDIR /workspace

COPY src/go.mod src/go.sum ./
RUN go mod verify

COPY src/ .

RUN test -z "$(goimports -l .)" || (goimports -l . && exit 1)
RUN golangci-lint run
RUN govulncheck ./...
RUN gosec ./...

RUN CGO_ENABLED=1 go test -race ./...

RUN CGO_ENABLED=0 GOARCH=amd64 GOOS=darwin go build --ldflags "${LD_FLAGS}" -o /.bin/amd64/darwin/widgetctl ./cmd/main
RUN CGO_ENABLED=0 GOARCH=arm64 GOOS=darwin go build --ldflags "${LD_FLAGS}" -o /.bin/arm64/darwin/widgetctl ./cmd/main
RUN CGO_ENABLED=0 GOARCH=amd64 GOOS=linux go build --ldflags "${LD_FLAGS}" -o /.bin/amd64/linux/widgetctl ./cmd/main
RUN CGO_ENABLED=0 GOARCH=arm64 GOOS=linux go build --ldflags "${LD_FLAGS}" -o /.bin/arm64/linux/widgetctl ./cmd/main

#---------------------------------------------------------------------
FROM scratch AS export

COPY --from=builder /.bin/ .
```

The checks run before any binary is built, so a failing check means no files
get exported. The matrix is one `RUN` per platform, which keeps each build step
readable. Add or remove lines to match what you ship. Windows is one more line
with `GOOS=windows` and a `.exe` name.

To fail the build on a dependency license, or to ship a license report next to
the binaries, add the `go-licenses` lines from
[The Tools](The-Tools#go-licenses) after `gosec`.

## Version stamping

[Back to contents](#contents)

`LD_FLAGS` sets a string variable at link time with `-X`. The package path
in the `-X` must match the real import path of the package that holds the
variable:

```go
package version

// The linker sets this with -ldflags -X. Without the flag, the default shows.
var version = "dev"
```

The build script fills in the version, so a binary built from a tagged commit
reports that tag. Check a built binary with its own flag:

```bash
./.bin/amd64/linux/widgetctl --version
```

The `-s -w` flags strip the symbol table and debug info, which makes the
binaries smaller.

## Race tests and static builds

[Back to contents](#contents)

The tests run with cgo on, because the race detector needs it. The binaries are
built with `CGO_ENABLED=0`, which gives static binaries that need no C library at
runtime. Both settings are on purpose. The tests check the
code the way it runs on your machine, and the release binaries stay portable.

If your CLI uses cgo for real, a `CGO_ENABLED=0` build will skip those files or
fail to link. Keep `CGO_ENABLED=1` for that binary and ship it with the libraries
it needs. See the [FAQ](FAQ-and-Troubleshooting#why-does-my-build-say-build-constraints-exclude-all-go-files).

## The export stage

[Back to contents](#contents)

`FROM scratch AS export` starts from nothing and copies in only `/.bin/`. The
`--output type=local,dest=...` option in the build script writes that stage's
files to a folder, rather than making an image. The folder ends up looking like
this:

```text
.bin/
  amd64/
    darwin/widgetctl
    linux/widgetctl
  arm64/
    darwin/widgetctl
    linux/widgetctl
```

## The build script

[Back to contents](#contents)

The script writes the binaries to `.bin/` in the repo root, or wherever
`OUTPUT_DIR` points. It doesn't tag an image, because the output is files:

```bash
#!/usr/bin/env bash
set -euo pipefail

SCRIPT_DIR="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"
PROJ_ROOT="$(cd "${SCRIPT_DIR}/.." && pwd)"

OUTPUT_DIR="${OUTPUT_DIR:-${PROJ_ROOT}/.bin}"

BUILD_VER="${BUILD_VER:-$(git -C "${PROJ_ROOT}" describe --tags --abbrev=0 2>/dev/null || echo 'dev')}"

docker build --rm --no-cache --pull \
    --file "${SCRIPT_DIR}/Dockerfile" \
    --build-arg BUILD_VER="${BUILD_VER}" \
    --target export \
    --output "type=local,dest=${OUTPUT_DIR}" \
    "${PROJ_ROOT}"
```

Add `.bin/` to your `.gitignore`. The folder is output, not source.

## Notes

[Back to contents](#contents)

- `--target export` stops at the export stage, so the `builder` stage runs in
  full, including every check.
- The script doesn't tag an image, since the output is files, not an image.
- The package path in `LD_FLAGS` is the one thing you change when you copy this
  file. Search for it when you rename a module.
