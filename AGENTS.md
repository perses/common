# AI contributor guide

## Purpose and instruction scope

This repository contains the Go libraries shared by the different components of Perses: the API server and the CLI in
`perses/perses`, but also `perses/plugins`, `perses/perses-operator`, `perses/mcp-server` and others. Nothing in it is
specific to Perses itself, and it can be used by projects outside the organization. Every exported identifier, flag and
behavior is therefore a public contract.

Before editing:

- Read `README.md` for the role of each package and the command-line flags they register.
- Read the [contributing guide](https://github.com/perses/perses/blob/main/CONTRIBUTING.md) of `perses/perses` for the
  DCO and pull-request conventions: they apply to this repository too.

## Architecture map

- `app/`: the runner that starts the HTTP API and the tasks of an application, and stops them gracefully on SIGINT or
  SIGTERM. `app.InitFlag` registers the flags of all the packages.
- `async/`: the Async/Await implementation, the `SimpleTask` and `Task` interfaces, and the signal listener.
  `async/taskhelper/` runs a task once, periodically or on a cron schedule.
- `config/`: the resolver that reads the configuration from a YAML file and the environment variables, verifies it and
  can watch the file.
- `echo/`: the builder of the HTTP or HTTPS server based on [echo](https://echo.labstack.com), with its TLS settings,
  error handler, `/metrics` endpoint and access logs. `echo/middleware/` holds the default logger and metrics
  middlewares.
- `file/`: the watcher of a file, including a Kubernetes ConfigMap or Secret.
- `logrus/`: the builder that configures the global logrus logger.
- `otel/`: the builder of the global OpenTelemetry tracer provider.
- `set/`: a generic set, marshalled to and unmarshalled from JSON and YAML as a sorted list.
- `slices/`: utility functions on slices.

Each package documents its usage in `example_test.go`: these examples are part of the package documentation on
pkg.go.dev.

## Engineering rules

- Prefer the smallest coherent change. Do not combine feature work with unrelated refactoring or repository-wide
  cleanup.
- Preserve the compatibility of the exported API, of the flags (name, default value and meaning) and of the default
  behavior. Prefer adding an option to the builders over changing an existing signature or default. When a breaking
  change is unavoidable, make it explicit with the `[BREAKINGCHANGE]` catalog entry and describe the migration in the
  pull request.
- Treat the TLS configuration, the signal handling, the graceful shutdown and the file watching as sensitive code: they
  are concurrent, and their failures are hard to observe in the applications using them.
- Do not leak goroutines: every goroutine started by a library must stop when its context is canceled or when the task
  stops. Tests run with `-race`.
- Return errors instead of exiting or panicking; a library must let the application decide what to do.
- Do not add dependencies without a clear need and maintainer discussion: every dependency of this module is imported by
  all its consumers.
- New source files need the repository's Apache license header.
- Document every exported identifier. Keep `README.md`, the package documentation and the examples accurate when a
  package, a flag, a public API or a user-visible behavior changes.
- Do not add broad `//nolint` directives or disable linters.

## Validation

Use the Go version of `go.mod`.

```sh
make checkformat
go vet ./...
golangci-lint run
make test
```

`make test` runs all the tests with the race detector, then the `echo` tests in FIPS 140-3 mode. Use the
golangci-lint version of `.github/workflows/golangci-lint.yml`. While iterating, start with a focused command, such as
`go test -race -count=1 ./config/...`.

A change of a package used by `perses/perses` can be tested there before releasing it, with
`go mod edit -replace github.com/perses/common=<path to this repository>` in `perses/perses`. Never commit this
replacement.

## Pull requests

Titles follow the `[<catalog_entry>] <package>: <message>` convention, for example
`[BUGFIX] config: log the actual error when the config file cannot be read`, where `catalog_entry` is one of `FEATURE`,
`ENHANCEMENT`, `BUGFIX`, `BREAKINGCHANGE`, `DOC` or `IGNORE`. Every commit needs a DCO sign-off.

## Completion checklist

- The change belongs in this repository: it is generic and not specific to a single Perses component.
- The exported API, the flags and the default behavior remain compatible, or the breaking change is explicit.
- New behavior and important failures are covered by focused tests, and the examples are up to date.
- `make checkformat`, `go vet`, `golangci-lint` and `make test` pass.
- The final diff contains no `replace` directive, credentials, or unrelated edits.
