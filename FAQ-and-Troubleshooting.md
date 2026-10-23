# FAQ and Troubleshooting

Quick answers to the questions and errors that come up most. Each one was
reproduced with the image.

## Contents

- [Why is the image so big?](#why-is-the-image-so-big)
- [Why is latest risky?](#why-is-latest-risky)
- [Why does the build say go.mod requires a newer Go?](#why-does-the-build-say-gomod-requires-a-newer-go)
- [Why does my goimports gate pass when it lists files?](#why-does-my-goimports-gate-pass-when-it-lists-files)
- [Why does govulncheck fail the build?](#why-does-govulncheck-fail-the-build)
- [Why does the build take so long every time?](#why-does-the-build-take-so-long-every-time)
- [Why does my cgo binary fail on scratch?](#why-does-my-cgo-binary-fail-on-scratch)
- [Why does my build say "build constraints exclude all Go files"?](#why-does-my-build-say-build-constraints-exclude-all-go-files)
- [Why does my build say github.com/swaggo/swag is missing?](#why-does-my-build-say-githubcomswaggoswag-is-missing)
- [How do I add a tool that isn't in the image?](#how-do-i-add-a-tool-that-isnt-in-the-image)
- [Does gosec send my code anywhere?](#does-gosec-send-my-code-anywhere)

## Why is the image so big?

[Back to contents](#contents)

The image is about 1 GB. `golang:alpine` is about 376 MB, and the tools, gcc,
and musl-dev are added on top. Earlier images were about
3.9 GB because the install step left Go's module and build caches behind. The
image now clears them.

The size shows up on the first pull, and on every CI runner that pulls the
image. The images you ship don't include any of it: a service ships only its
`final` stage, a CLI ships only its files, and a package ships nothing.

## Why is latest risky?

[Back to contents](#contents)

`latest` moves with every new image, and each one can ship a different Go
version and different tool versions. Two tags built from the same commit can
differ:

- `go1.27.2` ships golangci-lint 2.14.0.
- `latest` ships golangci-lint 2.15.0.

Both tags point at the same repo commit. A build that passed yesterday can fail
today without any change to your code.

Pin the tag and the digest, as the [Getting Started](Getting-Started#pin-the-image)
page shows. Tags get rebuilt, so the digest is what keeps a build the same.

## Why does the build say go.mod requires a newer Go?

[Back to contents](#contents)

```text
go: go.mod requires go >= 1.28 (running go 1.27.3; GOTOOLCHAIN=local)
```

The image sets `GOTOOLCHAIN=local`, so Go won't fetch a newer toolchain. Use a
tag whose Go version is at least the `go` line in your `go.mod`.

## Why does my goimports gate pass when it lists files?

[Back to contents](#contents)

`goimports -l` prints the files that need changes, but it exits 0 either way.
A bare `RUN goimports -l .` gate never fails. Use the test form:

```dockerfile
RUN test -z "$(goimports -l .)" || (goimports -l . && exit 1)
```

`RUN goimports -w .` rewrites files and passes, so it doesn't gate anything.

## Why does govulncheck fail the build?

[Back to contents](#contents)

govulncheck fails the build when it finds a vulnerability your code can reach.
The output names the module and the version that fixes it:

```text
Found in: golang.org/x/text@v0.3.7
Fixed in: golang.org/x/text@v0.3.8
```

Update that module with `go get golang.org/x/text@v0.3.8`, then commit `go.mod`
and `go.sum`. The step needs network access to `https://vuln.go.dev`. If the
build can't reach it, the step fails for that reason, not because of your code.

## Why does the build take so long every time?

[Back to contents](#contents)

`build.sh` passes `--no-cache`, so every `RUN` line runs on every build. That's
on purpose, because a cached check could pass when it shouldn't. The slow steps,
like module downloads and tests, run every time too.

To speed up your own iteration, run `docker build` without `--no-cache`, which
reuses the layers that didn't change. Keep the `--no-cache` build for the real
gate.

## Why does my cgo binary fail on scratch?

[Back to contents](#contents)

```text
exec /app/myapp: no such file or directory
```

The file is there. What's missing is the musl dynamic loader the binary asks
for, `/lib/ld-musl-x86_64.so.1`. `scratch` doesn't have it. Two fixes:

- Use `alpine` for the final stage. See [Building Services](Building-Services#alpine-instead-of-scratch).
- Build without cgo with `CGO_ENABLED=0`, if your code doesn't need it.

The image defaults to `CGO_ENABLED=1`, so a plain `go build` gives you the cgo
version.

## Why does my build say "build constraints exclude all Go files"?

[Back to contents](#contents)

```text
build constraints exclude all Go files
```

This happens with `CGO_ENABLED=0` when every file in the package imports `"C"`.
Those files are skipped, so there's nothing left to build. Keep
`CGO_ENABLED=1` for that package, or move the cgo code into a package that has a
pure Go fallback.

## Why does my build say github.com/swaggo/swag is missing?

[Back to contents](#contents)

```text
docs/docs.go:4:8: no required module provides package github.com/swaggo/swag; to add it:
```

`swag init` generates a `docs.go` that imports the swag library, and the image
only has the `swag` command. Add the library to your `go.mod` at the same version
as the CLI in the image, which is v1.16.6. Don't go by `swag -v`, it prints a
stale version string. See
[Building Services](Building-Services#generate-the-docs).

## How do I add a tool that isn't in the image?

[Back to contents](#contents)

Install it in your build stage with `go install`. `/go/bin` is already on the
`PATH`:

```dockerfile
RUN go install honnef.co/go/tools/cmd/staticcheck@2026.2.2
```

Pin the version. Each install adds build time, so it fits one or two tools,
not a whole toolbox.

## Does gosec send my code anywhere?

[Back to contents](#contents)

gosec's help lists AI options, `-ai-api-provider` and `-ai-api-key`, for
generating fixes. Those call an outside AI service, so your code would leave
your machine. The wiki's examples don't use them. In the runs behind these
pages, with no key set, the autofix lines stayed blank. Leave the AI options
unset unless you've decided that's okay for your code.
