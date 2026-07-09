# Building

All dependencies are vendored under `source/vendor/` (kanzi-cpp, fast-lzma2,
packJPG, mingw-deps, preflate-rs FFI). The build artifacts (`-march=native`
kanzi/preflate `.a`'s, 158 MB Rust target) are **not** committed — rebuild them
locally (see `source/vendor/*/BUILD.md`).

## Quick start

```bash
cd source
make            # default: self-contained Linux static + Windows full binaries
```

## Targets

| target | output |
|---|---|
| `make` / `make all` | Linux static + Windows x86-64 mingw binaries (the autonomous releases) |
| `make static` | Linux fully-static binary only |
| `make win-full` | Windows x86-64 mingw `.exe` only |
| `make win-x86` | Windows x86 (32-bit) mingw `.exe` — Windows 7 and up (opt-in, needs i686 deps below) |
| `make lib` / `make lib-win` / `make lib-win-x86` | libpackPNG static **and** shared library (`.so` / `.dll`) + `packpng.h`, per platform (see [[Library]]) |
| `make tncp` | experimental TNCP context-mixing backend (links the TNCP Rust lib) |
| `make minimal` | LZMA-only build (no kanzi/zstd/preflate) |

## Dependencies

- **Linux:** `zlib`, `liblzma`, `libzstd` (system), plus the vendored kanzi +
  preflate static libs (rebuild with the BUILD.md steps).
- **Windows x86-64:** mingw-w64 cross toolchain; deps are vendored under
  `source/vendor/mingw-deps/`.
- **Windows x86 (32-bit):** the `i686-w64-mingw32` cross toolchain, plus i686
  builds of zstd/liblzma (`vendor/mingw-deps-x86/`), kanzi
  (`vendor/kanzi-cpp/build_win_x86/`, built with `KANZI_ARCH_FLAGS="-march=i686
  -msse2 -mfpmath=sse"` — **not** `-march=native`, which would bake the build
  host's CPU features into a binary meant for old 32-bit hardware) and
  preflate-rs (`vendor/preflate-rs/lib/win-x86/`, `rustup target add
  i686-pc-windows-gnu`, no special rustc version needed). See the `win-x86`
  target's comment block in the Makefile for exact commands.
- **preflate-rs / TNCP:** a Rust toolchain (`cargo`) to (re)build the static libs.
- **Windows 7 compatibility:** `source/vendor/win7compat/` — a small C shim
  linked into every Windows target, making the Rust-linked backends start on
  Windows 7 (a modern rustc otherwise hard-imports a few Windows 8+-only
  functions). No extra rustc pinning, no separate DLL to ship. See its
  `BUILD.md` for how it was diagnosed and what it patches.

The release binaries are statically linked and depend only on OS-provided
libraries — verify the published SHA-256 or build from source.

## Targets supported
Linux x86-64, Windows x86-64, Windows x86 (32-bit) — Windows 7 SP1 and up on
every platform.
