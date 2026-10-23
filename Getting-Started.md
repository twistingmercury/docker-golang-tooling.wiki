# Getting Started

The image is a build stage. Your Dockerfile runs the checks and the build inside
it, and a small `build.sh` runs the Dockerfile. A failing check fails the build,
so nothing ships that didn't pass.

The [README](https://github.com/twistingmercury/docker-golang-tooling#readme)
covers the basics of the image. This page shows how to use it.

> The Dockerfiles and scripts in this wiki are how I use the image, not rules.
> Your build doesn't have to follow my conventions line by line. For example,
> you can hard-code most of the `ARG` values if you'd rather. What matters is
> that the checks and the build run inside the image.

## Contents

- [Pin the image](#pin-the-image)
- [The build stage](#the-build-stage)
- [The build script](#the-build-script)
- [First build](#first-build)
- [Running it in GitHub Actions](#running-it-in-github-actions)
- [Where next](#where-next)

## Pin the image

[Back to contents](#contents)

Pin the tag and the digest. The tag says which Go version you get, and the
digest says which build of that tag:

```dockerfile
FROM ghcr.io/twistingmercury/golang-tooling:go1.27.3@sha256:d9246e817f7288970bc956e6e41fabec69bb4be10eb287c9b14f4ca769fd5a05 AS build
```

Pick a tag whose Go version is at least the `go` line in your `go.mod`. The
image sets `GOTOOLCHAIN=local`, so Go won't download a newer toolchain.

Tags get rebuilt, so the digest is what keeps a build the same from one day to
the next. Bump both on purpose. Get the digest from the `Digest:` line that
`docker pull` prints. The [FAQ](FAQ-and-Troubleshooting#why-is-latest-risky)
explains why `latest` is risky.

## The build stage

[Back to contents](#contents)

Here's a minimal build stage. Each `RUN` line is a gate. Copy the module files
first, so the download step is cached until they change:

```dockerfile
FROM ghcr.io/twistingmercury/golang-tooling:go1.27.3@sha256:d9246e817f7288970bc956e6e41fabec69bb4be10eb287c9b14f4ca769fd5a05 AS build

WORKDIR /workspace

COPY src/go.mod src/go.sum ./
RUN go mod download

COPY src/ .

RUN test -z "$(goimports -l .)" || (goimports -l . && exit 1)
RUN golangci-lint run
RUN govulncheck ./...
RUN gosec -quiet ./...
RUN go test ./...
RUN go build ./...
```

The `goimports` line is a gate, not a fixer. `goimports -l` alone exits 0 even
when it lists files, so the test and `|| exit 1` make unformatted code fail the
build. The [Tools](The-Tools) page explains each check.

The build context is the repository root, so the paths in the Dockerfile start
there. Keep the Dockerfile and `build.sh` in a `build/` folder if you like. The
[package](Building-Packages), [CLI](Building-CLIs), and
[service](Building-Services) pages show the full shapes.

## The build script

[Back to contents](#contents)

This is the minimum a build script needs, not the exact form it has to take.
Write yours however suits your project. This one works out the version and
passes it to `docker build`. It always runs with `--no-cache --pull`, so every
build runs every check against fresh base layers:

```bash
#!/usr/bin/env bash
set -euo pipefail

SCRIPT_DIR="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"
PROJ_ROOT="$(cd "${SCRIPT_DIR}/.." && pwd)"

IMAGE_NAME="${IMAGE_NAME:-widgets-build}"

BUILD_VER="${BUILD_VER:-$(git -C "${PROJ_ROOT}" describe --tags --abbrev=0 2>/dev/null || echo 'dev')}"

docker build --rm --no-cache --pull \
    --file "${SCRIPT_DIR}/Dockerfile" \
    --build-arg BUILD_VER="${BUILD_VER}" \
    --tag "${IMAGE_NAME}:${BUILD_VER}" \
    "${PROJ_ROOT}"
```

`BUILD_VER` is the newest tag reachable from `HEAD`, and it falls back to `dev`
when the repo has no tags. Set `BUILD_VER` in the
environment to override it.

The [package](Building-Packages), [CLI](Building-CLIs), and
[service](Building-Services) pages each have the full script for their shape.
Packages don't need the version arguments at all.

## First build

[Back to contents](#contents)

```bash
chmod +x build/build.sh
./build/build.sh
```

If a `RUN` line fails, the build stops there and prints the output of the failing
step. Fix the code and run it again.

## Running it in GitHub Actions

[Back to contents](#contents)

CI runs the same script, so a green build here means a green build there. The
runner already has Docker, so the workflow only checks out the code and runs
`build.sh`:

```yaml
name: CI

on:
  push:
    branches:
      - develop
      - main
  pull_request:
    branches:
      - develop
      - main

permissions:
  contents: read

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
        with:
          fetch-depth: 0 # full history, so build.sh can find the newest tag

      - run: ./build/build.sh
```

The runner doesn't `chmod` anything, so commit `build/build.sh` with its
executable bit set. `fetch-depth: 0` pulls the full history and tags. Without
it the checkout is shallow, and `build.sh` falls back to `dev` for `BUILD_VER`.

## Where next

[Back to contents](#contents)

- [Building Packages](Building-Packages) for libraries, which verify and ship
  nothing.
- [Building CLIs](Building-CLIs) for binaries you hand out for several platforms.
- [Building Services](Building-Services) for an HTTP service in a small image.
- [The Tools](The-Tools) for what each check does and the order they run in.
- [FAQ and Troubleshooting](FAQ-and-Troubleshooting) when something breaks.
