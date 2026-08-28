# prebuilt

**This directory is not part of upstream Tasty Basic.** It was added in this
fork, and holds nothing but a binary assembled from the sources in this same
repository.

`tastybasic.com` is the CP/M build of Tasty Basic, assembled from
`src/tastybasic.asm` and `src/cpmio.asm` at this commit. Nothing in the
program's sources was changed; the only additions this fork makes are this
directory, its two files, and the `.gitignore` line that lets the binary be
committed at all.

Built on 2026-08-28 with [uz80as](https://jorgicor.niobe.org/uz80as) 2.02:

```sh
cd src
uz80as -dCPM -d'VERSION "v0.3.0"' tastybasic.asm tastybasic.com
```

The version string is what the project's own `Makefile` passes — `git
describe --tags --abbrev=0` at this commit — so this is byte for byte the
binary `make` produces here. The assembly is deterministic: two independent
builds of uz80as 2.02 on different machines produced identical bytes.

    sha256  ef6feb686e8c8b53a66f43c52be7a97c974883cde3c6fe34bd02daaf4a0264d3

## Why a binary is here

So that a project consuming Tasty Basic can fetch a known, hash-pinned build
without also needing an assembler. It is a convenience, never an authority:
the sources beside it are the program, and rebuilding them reproduces this
file exactly.

## Licence

Tasty Basic is GPL-3.0-or-later, and so is this build of it — a compiled form
of a covered work carries the same licence as its source. That source is the
rest of this repository, alongside the binary and under the same `LICENSE`,
which is what the GPL asks of anyone conveying an object form.

Tasty Basic is by Dimitri Theulings, derived from earlier works by Li-Chen
Wang, Peter Rauskolb and Doug Gabbard. Upstream:
<https://github.com/dimitrit/tastybasic>.
