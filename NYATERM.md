# NyaTerm portable-pty patch series

Base: crates.io `portable-pty 0.9.0`, imported unchanged as the first commit
on branch `nyaterm`. This fork exists because the application bundles Microsoft's
ConPTY runtime on Windows while retaining the system ConPTY as a fallback.

The Windows patch adds an absolute-path configuration API, validates matching
`OpenConsole.exe` hosts, and selects bundled or system functions per PTY. A
failed bundled load or creation falls back to the system functions. Each PTY
keeps its selected backend for resize and close. The status API reports active
backend counts, the last successful backend, and whether fallback occurred.

Validation: `cargo test` on Windows for the injected creation-failure unit
test. For the package-backed cases, prepare the pinned ConPTY package, set
`NYATERM_CONPTY_TEST_DLL` to its architecture-specific `conpty.dll`, and run
`cargo test --test conpty_backend -- --ignored` on Windows. The integration
test checks bundled selection, missing or corrupt DLL fallback, missing host
fallback, and active-count cleanup after close. The consuming NyaTerm workspace
also runs its transport and release-package checks.

When updating the base release, compare `src/win/psuedocon.rs` and
`src/win/mod.rs` against the new upstream source and rerun these Windows tests.

## Fresh Windows environment expansion

Carry NyaTerm Tauri 1ef75d1bb as a separate patch on top of the ConPTY changes.
Merge system/user registry values before expanding references, preserving
case-insensitive keys, PATH concatenation, unknown references and bounded
cycle handling. Environment values are never traced. Add lossless iter_full_env
so native shell environment probes can start from the same refreshed snapshot
instead of overwriting it with stale process variables.

Windows validation: cargo test (12 unit tests and 1 doctest passed); the packaged
ConPTY integration test remains ignored without NYATERM_CONPTY_TEST_DLL.

Clippy --all-targets on Rust 1.97 reports an existing clippy::uninit_vec error
in src/win/procthreadattr.rs (unchanged by this series). The check with that
single baseline lint allowed passes, with existing upstream warnings.

## 2026-10-17 fallible process lifecycle

Share Windows process handles across killers instead of infallible duplication.
Propagate poisoned locks, query, wait, duplication and termination errors; fix
TerminateProcess success detection. Waiter threads use fallible spawning and own
their handle until completion.

Windows validation: cargo test --offline passed 15 unit tests and one doctest,
including restricted process handles and injected poisoned locks. The prepared
ConPTY package test is ignored without NYATERM_CONPTY_TEST_DLL.

## 2026-10-17 cancellable PTY writes

Keep take_writer compatible and add take_cancellable_writer with an explicit
stop handle. Windows registers the writing thread for CancelSynchronousIo;
callers repeat cancellation until completion to cover the native-entry race.
Unix uses nonblocking writes and short poll waits. Stopping prevents future
writes, and writer destruction never performs blocking EOT or flush writes.
ConPTY lock failures return errors.

Windows validation: cargo test --offline passed 15 unit tests and one doctest;
a full pipe with a blocked 4 MiB write is cancelled within one second. Unix
execution and prepared package-backed ConPTY validation remain pending.

## 2026-10-17 idempotent cleanup and initialization errors

Treat an already exited Windows process, including an exit racing termination,
as successful cleanup. Preserve query and termination errors for live processes.
Load system ConPTY fallibly and return initialization/status-lock failures instead
of panicking during connection creation. Remaining ConPTY expects describe
invariants established by successful construction.

Windows validation: cargo test --offline passed 16 unit tests and one doctest,
including successful termination and repeated kill after exit. The prepared
ConPTY package integration test remains ignored without NYATERM_CONPTY_TEST_DLL.

Additional Windows validation (2026-10-17): the consuming workspace provided the
prepared x64 ConPTY package. With NYATERM_CONPTY_TEST_DLL pointing to its
conpty.dll, cargo test --offline --test conpty_backend -- --ignored passed,
covering bundled selection, DLL/host fallback and active-count cleanup.

## 2026-11-26 native-architecture ConPTY host validation

Resolve IsWow64Process2 dynamically and use its native-machine result when
checking OpenConsole.exe beside the configured DLL. The DLL path continues to
follow the application architecture; the host follows Windows even under
emulation. Missing hosts for other architectures no longer disable bundled
ConPTY. API lookup/query failures and unknown machine types retain diagnostic
reasons and fall back to system ConPTY. Package completeness checks and the
published directory layout remain unchanged.

Windows x64 validation: cargo test --offline -- --include-ignored passed with
NYATERM_CONPTY_TEST_DLL pointing to NyaTerm's pinned 1.24.260710001 x64 DLL:
20 unit tests, one integration test containing six isolated backend cases, and
one doctest. Cases include native-host-only bundled selection, other-host-only
fallback, missing/corrupt DLLs, missing hosts, resize and active-count cleanup.
Unit tests cover all three host machine mappings and injected detection errors.
Changed-file rustfmt checks passed. cargo clippy --offline --all-targets --
-A clippy::uninit_vec passed with pre-existing warnings; the allowed lint is the
existing procthreadattr.rs baseline documented above. Windows ARM64 hardware
and x64 emulation on ARM64 remain unverified.
