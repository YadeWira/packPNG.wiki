# Building

```bash
cd source
make            # Linux static binary + Windows x86-64 mingw .exe (the autonomous releases)
make static     # Linux static binary only
make win-full   # Windows x86-64 .exe only
make win-x86    # Windows x86 (32-bit) .exe, needs the i686 deps
make minimal    # LZMA-only build (no kanzi/zstd/preflate)
make tncp       # experimental TNCP backend (builds the TNCP Rust lib)
make lib / lib-win / lib-win-x86   # libpackPNG
```

Toolchain: g++ with C++17; mingw-w64 with the **posix** thread model for Windows; a Rust toolchain only to rebuild
the preflate libraries. The dependencies are vendored under `source/vendor/` (kanzi, preflate-rs, packJPG,
fast-lzma2, mingw-deps, zstd-linux, win7compat). zstd is v1.6.0 for all three targets. The vendored `.a` files are built locally and not committed; the preflate
libraries are rebuilt from upstream tag v0.7.6 plus `source/vendor/preflate-rs/patches/preflate-rs-v0.7.6-packpng.patch`
(see `source/vendor/preflate-rs/BUILD.md`) with `make preflate-libs PREFLATE_SRC=<checkout>`.

The default binaries are self-contained: the Linux one is `ldd`-clean, the Windows ones depend only on OS DLLs.

Tests: `packPNG a -ver <files>` round-trips each file; `source/bench/run.sh` runs the bench set.

## Dependencies in detail

- **Linux:** `zlib` and `liblzma` (system static libs), the vendored zstd 1.6.0 (`vendor/zstd-linux/`), plus the vendored kanzi +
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
