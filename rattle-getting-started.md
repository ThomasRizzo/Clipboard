# Getting started with Rattle

## What Rattle is

Rattle is Anthropic's Rust-like, dependently typed systems language, released on Dec 17, 2026 as a research preview. Functions carry `requires`/`ensures` contracts that are proved in AnTT, Rattle's proof assistant, and the compiler produces x86-64 Linux executables. The compiler is written in Rattle itself and bootstraps from AnTT.

## Upstream (source only)

- Repo: <https://github.com/anthropics/rattle>
- Apache-2.0. One commit, `3237c14`. No releases, tags or binaries.
- **Build requirements:**
  - x86-64 Linux with AVX2
  - 16 GiB RAM minimum; 32 GiB for the bootstrap
  - about 10 GB disk
  - gcc
  - [Bazelisk](https://bazel.build/install/bazelisk) installed as `bazel`
  - rustup
  - Bash 4.4+
  - GNU coreutils 8.31+
- **Bootstrap** (from `rattle/rattle`):

  ```sh
  (cd ../antt && rustup target add x86_64-unknown-linux-musl)
  ./bootstrap.sh
  ```

  - Takes 4–6 hours on 12 cores / 32 GiB. The result is `build/rattle`.
  - The final two O3 builds must match byte for byte.
- **Status:** research preview, not maintained, not accepting contributions, not security audited. Don't use it for production or for verifying untrusted code.
- The `rattle` binary itself is not verified: it statically links the Rust implementation of AnTT.

## Unofficial prebuilt binaries

- Repo: <https://github.com/oh-meh/rattle-unofficial-build>. **Not an Anthropic release.**
- Contains:
  - a statically linked x86-64 Linux compiler binary (`bin/rattle`)
  - prebuilt standard library crates: `core`, `os`, `access`, `heap`, `global`, `alloc`, `std`
  - the build recipe scripts (`recipe/`) and a SHA-256 checksum
- Download (release `3237c14-1`):
  <https://github.com/oh-meh/rattle-unofficial-build/releases/download/3237c14-1/rattle-3237c14-x86_64-linux.tar.gz>
- SHA-256: `4d1c2af7b9edb14b70ed5a2db8db6e2b75b8c9723425e0686201b0b14277f7ad` (also published as `rattle-3237c14-x86_64-linux.tar.gz.sha256`)

## Fork with broader targets

- Repo: <https://github.com/xymoxy/rattle>
- Release tarballs are for Apple Silicon macOS, e.g. [`v0.1.4-arm64-macos`](https://github.com/xymoxy/rattle/releases/tag/v0.1.4-arm64-macos). The compiler itself runs only on macOS.
- Adds an ARM64 Linux target (`--target aarch64-linux`) for glibc, musl and Android Bionic, cross-compiled from macOS.
- Also adds:
  - C library interop
  - `cdylib`/`staticlib` output
  - incremental builds (`--incremental`, `--watch`)
  - `io_uring` and other syscalls
- The ARM64 backend is tested, not formally verified.

## Quick start (unofficial build)

```sh
curl -fsSLO https://github.com/oh-meh/rattle-unofficial-build/releases/download/3237c14-1/rattle-3237c14-x86_64-linux.tar.gz
echo "4d1c2af7b9edb14b70ed5a2db8db6e2b75b8c9723425e0686201b0b14277f7ad  rattle-3237c14-x86_64-linux.tar.gz" | sha256sum -c -
tar -xzf rattle-3237c14-x86_64-linux.tar.gz    # makes ./rattle
```

`hello.rt` (upstream's [hello example](https://github.com/anthropics/rattle/blob/3237c14/rattle/tests/programs/hello/src/main.rt), in the Rust dialect):

```rust
#![dialect(Rust)]

use std::io::{self, Write};
use std::process::ExitCode;

fn main() -> io::Result<ExitCode> {
    let text = "hello\n";
    io::stdout().write_all(text.as_bytes())?;
    Ok(ExitCode::SUCCESS)
}
```

Build and run. Each prebuilt library crate is named by its `.rti` interface, and the last argument gives the source crate, its file and its dependencies:

```sh
LIB=$PWD/rattle/lib
rattle/bin/rattle build --unproved --crate-name hello --output hello \
  --library-crates core,os,access,heap,global,alloc,std \
  core=$LIB/core.rti os=$LIB/os.rti access=$LIB/access.rti heap=$LIB/heap.rti \
  global=$LIB/global.rti alloc=$LIB/alloc.rti std=$LIB/std.rti \
  hello=hello.rt,core,std
./hello
```

`--unproved` skips every proof, and Rattle makes no guarantees for such a build. Checking proofs needs upstream's Bazel setup, which isn't in the archive.

## Pointers

- Language guide: [rattle/docs/GUIDE.md](https://github.com/anthropics/rattle/blob/main/rattle/docs/GUIDE.md). The Rust dialect is selected with `#![dialect(Rust)]` or a `.rs` file.
- AnTT primer: [antt/docs/primer.md](https://github.com/anthropics/rattle/blob/main/antt/docs/primer.md)
- Agent Skills in the upstream `skills/` folder:
  - [skills/rattle/SKILL.md](https://github.com/anthropics/rattle/blob/main/skills/rattle/SKILL.md)
  - [skills/antt/SKILL.md](https://github.com/anthropics/rattle/blob/main/skills/antt/SKILL.md)
