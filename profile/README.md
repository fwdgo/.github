# Go+

Go+ is an experimental fork of Go that keeps the language recognizable while
adding a few focused ergonomics:

- Algebraic enums with payloads and a generated `Variant()` method.
- Exhaustive enum switches.
- `try` propagation for `error` and comma-ok `bool` results.
- Deferred closure blocks with `defer { ... }`.

## Install

On Windows amd64, download and run
[`goplus-installer-windows-amd64.exe`](https://github.com/fwdgo/goplus/releases).

On Linux, build the current development branch:

```sh
git clone --branch feat/algebraic-enums https://github.com/fwdgo/goplus.git
cd goplus
./install-goplus.sh
```

This installs an isolated toolchain as `go+`, `gofmt+`, `gopls+`, and
`goimports+` without replacing Go.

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

Use the fork like the regular Go toolchain:

```sh
go+ run .
gofmt+ -w .
```

See [`fwdgo/goplus`](https://github.com/fwdgo/goplus) for complete installation
and language documentation.
