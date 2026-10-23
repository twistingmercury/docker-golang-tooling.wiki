# Building Packages

A library has no binary to ship, so its build verifies and stops. The Dockerfile
runs every check and test in the `verify` stage, and `build.sh` builds that
stage. Nothing is exported. A build that finishes means every check passed.

This pattern fits a library that you publish as a Go module, with no binary of
its own.

## Contents

- [The Dockerfile](#the-dockerfile)
- [More than one module](#more-than-one-module)
- [The build script](#the-build-script)
- [Notes](#notes)

## The Dockerfile

[Back to contents](#contents)

Save this as `build/Dockerfile`. The module files come first, so the download
layer stays cached until a `go.mod` or `go.sum` changes:

```dockerfile
FROM ghcr.io/twistingmercury/golang-tooling:go1.27.3@sha256:46e4b0153567d0e3bc4de05fed349c4353d975be2421a997d38b3219815b7b50 AS verify

WORKDIR /workspace

COPY src/go.mod src/go.sum ./src/
RUN cd src && go mod download && go mod verify

COPY src/ ./src/

WORKDIR /workspace/src

RUN test -z "$(goimports -l .)" || (goimports -l . && exit 1)
RUN golangci-lint run
RUN govulncheck ./...
RUN gosec -quiet ./...
RUN go vet ./...
RUN CGO_ENABLED=1 go test -race ./...
RUN go build ./...
```

Each `RUN` line is a gate. If a check exits non-zero, the build stops there.
The `-race` tests need cgo, which the image supports out of the box.

## More than one module

A repo can hold more than one Go module, like a core library and a middleware
package with its own dependencies. Put each module's files in the list, and
loop over the list for the per-module steps:

```dockerfile
FROM ghcr.io/twistingmercury/golang-tooling:go1.27.3@sha256:46e4b0153567d0e3bc4de05fed349c4353d975be2421a997d38b3219815b7b50 AS verify

ARG MODULES="src src/ext"

WORKDIR /workspace

COPY src/go.mod src/go.sum ./src/
COPY src/ext/go.mod src/ext/go.sum ./src/ext/

RUN for m in $MODULES; do (cd "$m" && go mod download && go mod verify) || exit 1; done

COPY src/ ./src/

RUN test -z "$(goimports -l .)" || (goimports -l . && exit 1)
RUN for m in $MODULES; do (cd "$m" && golangci-lint run && govulncheck ./...) || exit 1; done
RUN for m in $MODULES; do (cd "$m" && gosec -quiet ./...) || exit 1; done
RUN for m in $MODULES; do (cd "$m" && go vet ./...) || exit 1; done
RUN for m in $MODULES; do (cd "$m" && CGO_ENABLED=1 go test -race ./...) || exit 1; done
RUN for m in $MODULES; do (cd "$m" && go build ./...) || exit 1; done
```

Notes on the loop:

- `goimports` runs once from the top of the tree, since it walks every folder.
- Each `COPY` for a module's `go.mod` and `go.sum` has its own line. A new module
  needs a new `COPY` line and an entry in `MODULES`.
- The `|| exit 1` makes a failing module fail the step right away. Without it, the
  loop keeps going, and a pass in the next module can hide the failure.
- Set `ARG MODULES` at build time to run a subset, like
  `--build-arg MODULES="src"`.

If your repo uses a `go.work` file, copy it along with the module files, and
add it to the same download step.

## The build script

[Back to contents](#contents)

Packages have no binary to stamp, so the script doesn't need the version
arguments. It runs the `verify` stage and keeps the result as a local tag, so
you can inspect it. Drop the `--tag` line if you don't need that:

```bash
#!/usr/bin/env bash
set -euo pipefail

SCRIPT_DIR="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"
PROJ_ROOT="$(cd "${SCRIPT_DIR}/.." && pwd)"

docker build --rm --no-cache --pull \
    --file "${SCRIPT_DIR}/Dockerfile" \
    --target verify \
    --tag widgets-verify:local \
    "${PROJ_ROOT}"
```

## Notes

[Back to contents](#contents)

- `build.sh` passes `--no-cache`, so every build runs every check from scratch.
  That's what you want for a gate. Layer caching only helps when you run
  `docker build` yourself without the flag.
- The layering still pays off on your own machine. Without `--no-cache`, Docker
  reuses the download layer until a `go.mod` or `go.sum` changes, so an edit to
  the code doesn't download every module again.
- Add a `.dockerignore` at the repo root, so `.git` and local output folders stay
  out of the build context.
- The [Tools](The-Tools) page covers what each check does.
