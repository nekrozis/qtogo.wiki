# ADR-006: Building and testing

**Status:** Proposed (2026-10-07).

## Context

The project is a Go CLI whose archive extractor is C, so a build needs two toolchains
and a decision about the second one. Three things said that decision was being made by
accident:

- The Makefile that drove the build assumed a POSIX shell. On Windows that means Git
  Bash or a second set of commands copied out of the README, and the commands it ran —
  `rm -rf`, `test -z`, `grep | awk` — are shell idioms rather than build logic.
- CI set no `CC` at all. On Linux the binary therefore linked against whatever glibc
  the runner image happened to carry, so the floor a published binary required moved
  whenever GitHub updated the image, and was never a number this project chose.
- The race detector needs tsan symbols, which `zig cc` does not provide, so a single
  compiler for everything is not available even in principle.

## Decision

1. **A Go program is the build driver.** `bootstrap/main.go` lives in the main module,
   so `go build ./...`, `go vet`, golangci-lint and CI cover it like any other code. It
   offers `build`, `test`, `check` and `release`, needs nothing beyond the Go toolchain
   the project already requires, and treats paths, arguments and subprocesses the same
   way on every platform. It names the tools it runs, so a missing one is reported as a
   missing tool rather than surfacing as a compiler error.

2. **It builds for the host only.** A target the driver cannot run is a target it
   cannot test: macOS needs its SDK, Windows needs its API, and signing and
   notarization happen on the platform that will validate them. Cross-compilation is
   not refused on principle, it is simply not this decision.

3. **zig compiles the C on every platform.** One toolchain decides what the C sources
   are built with, instead of each host's own idea of it, and it is one binary rather
   than one installation per platform.

4. **On Linux the glibc to build against is named: 2.31.** That is Debian
   oldoldstable, while Debian 13 is stable, so nothing the binary needs may be newer
   than the oldest distribution this project means to support. It is one number for
   every architecture: a per-architecture table would be a second thing to keep current
   for no stated gain.

   With the toolchain as it stands the number is not what makes the binary portable.
   The linker produces a **static** binary — measured, not assumed: it has no
   interpreter and no needed libraries — so it needs no glibc at all and starts on
   distributions far older than the floor, which is why running it under `centos:7`
   turned out to succeed rather than fail. The floor is a bound on what the C side may
   require, and it becomes load-bearing the day the linking stops being static. So CI
   checks both halves rather than assuming either: that the binary requires no glibc
   newer than the floor, and that it starts inside `debian:11` and `ubuntu:22.04`.

5. **A race build is the one exception.** `-race` drops the compiler it would otherwise
   use and leaves it to the host, because the detector needs tsan and zig does not
   carry it. On Windows that still means the race build runs in CI rather than locally.

6. **Packaging is manual and publishing is not wired.** `release` writes a host archive
   — the binary, its licence, and a checksum — into `dist/`. Nothing publishes it, and
   the version is whatever the checkout says: what a release is called and when one
   happens are still open, and inventing a tag convention to serve a build driver would
   be backwards.

## Consequences

- Contributing needs Go and (for the C side) zig, on any platform, through one command
  documented in one place. The driver is ordinary code: it is linted, tested, and
  fails with the exit status of the tool it ran.
- The Linux floor is a constant to keep: when Debian's oldoldstable moves, the floor
  moves with it. Today it is inert, because the binary is static; the check that reads
  the binary's glibc requirement is what will say so when it stops being.
- A race build and a release build are compiled by different C compilers. That is
  deliberate and only affects what the detector sees, not what ships.
- The floor is a promise about *starting*, not about behaviour: the binary still needs
  the Qt and X11 libraries the system happens to have, which is the SDK's business
  rather than the build's.

## Alternatives considered

- **Keep the Makefile.** Rejected: it needs a shell the project does not otherwise
  require, and on Windows it produced a second, differently written path to the same
  build.
- **A shell script per platform.** Rejected: three scripts to keep in step, and the
  platform differences are exactly the parts worth having in one place.
- **Install a C compiler per platform and keep using it.** Rejected: the compiler
  would decide the Linux glibc floor, which is the thing that needed deciding.
- **Cross-compile everything from one runner.** Deferred rather than rejected: it is
  cheaper in runners and more expensive everywhere a platform's own SDK, signature or
  notary is involved, and none of that is settled yet.
- **Per-architecture glibc floors**, as some projects do to reach further back.
  Rejected: this project ships a baseline binary for modern machines, so one number
  that names a distribution release is easier to explain and to keep current than a
  table.
