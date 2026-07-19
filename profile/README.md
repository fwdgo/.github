# Go+

Go+ is a focused Go fork that keeps normal Go code and tooling familiar while
adding:

- Algebraic enums with payload fields and exhaustive switches.
- `try` propagation for final `error` and comma-ok `bool` results.
- Block-form `defer { ... }`.

## Install

Download the current installers from
[`goonward/releases`](https://github.com/goonward/releases/releases/tag/v0.1.0-alpha.1).

- Linux: `goplus-install-linux-amd64`
- macOS: `goplus-install-darwin-arm64` or `goplus-install-darwin-amd64`
- Windows: `goplus-windows-amd64.msi`

Linux and macOS install `go+`, `gofmt+`, `gopls+`, and `goimports+` under
`~/.local`. The Windows MSI installs the same toolchain under `Program Files`.
Editor archives are published separately under
[`goonward/plugins` releases](https://github.com/goonward/plugins/releases).

## Use

```go
type Decision enum {
	Allow
	Deny { Reason string }
}

func start() error {
	defer {
		cleanup()
	}
	try serve()
	return nil
}
```

Run Go+ like Go:

```sh
go+ run .
gofmt+ -w .
```

## Repositories

- [`goplus`](https://github.com/goonward/goplus) — the Go source fork and
  stacked language changes.
- [`releases`](https://github.com/goonward/releases) — Linux, macOS, and Windows
  builds and installers.
- [`plugins`](https://github.com/goonward/plugins) — zero-configuration Zed and
  Visual Studio Code integrations.
- [`tree-sitter-go`](https://github.com/goonward/tree-sitter-go) — the minimal
  grammar fork used to parse Go+ enums, `try` statements, and defer blocks.
