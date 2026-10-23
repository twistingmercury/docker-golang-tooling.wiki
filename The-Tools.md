# The Tools

These are the checks the build stage runs, in the order they usually go. Each
one is a `RUN` line in your Dockerfile, so a non-zero exit fails the build.

## Contents

- [goimports](#goimports)
- [golangci-lint](#golangci-lint)
- [govulncheck](#govulncheck)
- [gosec](#gosec)
- [go-licenses](#go-licenses)
- [swag](#swag)
- [go test and go build](#go-test-and-go-build)
- [Suggested order](#suggested-order)

## goimports

[Back to contents](#contents)

Checks that the code is formatted the way `gofmt` formats it, with imports
grouped into sections. In a build, use it as a gate:

```dockerfile
RUN test -z "$(goimports -l .)" || (goimports -l . && exit 1)
```

`goimports -l .` lists the files that need changes and exits 0 either way, so
the test does the failing. Use `goimports -w .` on your own machine to fix the
files in place.

## golangci-lint

[Back to contents](#contents)

Runs a set of linters in one pass. With no config it runs five: errcheck,
govet, ineffassign, staticcheck, and unused. It exits non-zero when it finds
anything:

```dockerfile
RUN golangci-lint run
```

Keep a `.golangci.yml` next to your `go.mod`. The build runs golangci-lint from
the module's folder, and it reads the config from the directory it runs in.

## govulncheck

[Back to contents](#contents)

Checks your dependencies against the Go vulnerability database. It reports only
the vulnerabilities your code can reach, and it exits 3 when it finds any:

```dockerfile
RUN govulncheck ./...
```

The build needs network access to `https://vuln.go.dev` for this step. When it
fails, the output names the module and the fixed version. Update that module,
then commit `go.mod` and `go.sum`.

## gosec

[Back to contents](#contents)

Looks for security problems in Go code, like MD5 use (G401), commands built from
input (G204), and HTTP servers with no timeouts (G114). It exits 1 when it finds
anything:

```dockerfile
RUN gosec -quiet ./...
```

`-quiet` prints output only when something is found. Use `-exclude-dir` to skip
folders, like test fixtures. The `-exclude-dir` flag can repeat:

```dockerfile
RUN gosec -quiet -exclude-dir=tests ./...
```

golangci-lint can run gosec too. Run it in one place, or every finding shows up
twice.

## go-licenses

[Back to contents](#contents)

Checks the licenses of your dependencies. `check` exits 1 when a dependency's
license isn't on your allowed list, or when it can't find a license at all:

```dockerfile
RUN go-licenses check ./... --ignore example.com/widgetctl \
    --allowed_licenses=MIT,BSD-2-Clause,BSD-3-Clause,Apache-2.0,ISC
```

`report` writes a CSV of each dependency, the URL of its license, and the
license name to stdout, so it makes an easy attribution file. `save` copies the
license files into a folder you can ship. The go-licenses README says it also
copies source code when a license calls for it; every project tested here had
only permissive licenses, so that part is unverified. `save` fails if the
folder already exists:

```dockerfile
RUN mkdir -p /.bin && go-licenses report ./cmd/main --ignore example.com/widgetctl > /.bin/third_party_licenses.csv
RUN go-licenses save ./cmd/main --ignore example.com/widgetctl --save_path=/.bin/third_party
```

Some things to know:

- Pass `--ignore` with your own module path. go-licenses only looks for a
  license file between a package and its module root, so when the module lives
  in `src/` and the `LICENSE` sits in the repo root, your own packages show up
  as "Did not find license" and fail the check.
- It reads modules from the module cache. Run it after `go mod download`, or
  give the build network access so it can fetch them.
- `--allowed_licenses` takes license names, like `MIT` or `Apache-2.0`. Leave it
  off and the check blocks the `forbidden` and `unknown` types instead. Use
  `--disallowed_types` to pick other types; you can't use both flags at once.
- Warnings like `contains non-Go code that can't be inspected` go to stderr and
  don't change the exit code. They show up for packages with assembly, like
  `golang.org/x/sys/unix`. To hide them, add
  `--logtostderr=false --stderrthreshold=ERROR`. On otelx that took a passing
  run from 4 stderr lines to none, and a failing run still printed its
  `Not allowed license` lines. It filters by level only, not by message, and
  `--stderrthreshold=ERROR` alone does nothing. With `--logtostderr=false` the
  logs also land as files in `/tmp` in the build stage, which only matters if
  you copy `/tmp` into your final image.
- It follows `GOOS`, so a report for `GOOS=windows` lists Windows-only packages
  in place of Linux-only ones.
- Add `--include_tests` to also check packages only your tests import.

Picking the allowed list is a legal call, not a technical one, so ask whoever
owns licensing for your project. A common starting point for closed-source work
is the permissive set above. Run `go-licenses report ./...` first to see which
licenses you already use, then decide which of those to allow. Keep the list
tight: adding a license later is a one-line change, and the check catches
anything new a dependency update brings in.

## swag

[Back to contents](#contents)

Generates Swagger docs from the comments in your Go code. Services run it before
the other checks, because the code imports the generated package. The
[services page](Building-Services#generate-the-docs) has the full steps.

```dockerfile
RUN swag init -g cmd/main/main.go -o docs/swagger --parseInternal
```

## go test and go build

[Back to contents](#contents)

These come with Go, so they need no install. Packages with cgo code use `-race`,
which needs cgo turned on:

```dockerfile
RUN CGO_ENABLED=1 go test -race ./...
RUN go build ./...
```

## Suggested order

[Back to contents](#contents)

1. `swag init`, if you generate docs, so the generated code is there for the
   rest.
2. The `goimports` gate, so formatting problems fail before the slower checks.
3. `golangci-lint run`.
4. `govulncheck ./...`, which needs network access.
5. `go-licenses check`, so a bad license fails before the tests run.
6. `gosec` and the tests.
7. `go build`, last, so nothing gets built from code that failed a check.

The image also has shellcheck and make. They aren't part of these build patterns,
so this wiki doesn't cover them. The [README](https://github.com/twistingmercury/docker-golang-tooling#readme)
lists everything the image ships.
