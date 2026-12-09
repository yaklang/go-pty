# sw64 (Sunway) support for github.com/creack/pty

Adds `linux/sw64` support for the community `go1.24.6 linux/sw64` toolchain
(sw64 is the Sunway/申威 ISA).

`ztypes_sw64.go` provides the two cgo types the package needs
(`_C_int`, `_C_uint`) for sw64, following the same layout as
`ztypes_loong64.go`/`ztypes_ppc64.go`. The change is purely additive; no
existing file is touched.

Validated by building and running `yaklang` (which uses `creack/pty` for
interactive shell sessions) on a real Sunway WX-H8000 machine.
