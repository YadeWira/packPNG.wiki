# libpackPNG

packPNG ships as a library — **static** (`.a`) and **shared** (`.so` / `.dll`) —
with a small C API, so other programs (archivers, asset pipelines) can embed the
codec. **Multithreading is ON by default.** Verified byte-exact on Linux, Windows
10, and Windows 7 SP1 (both x86-64 and x86).

## Build

```bash
make lib          # Linux:          libpackpng.a + libpackpng.so + packpng.h
make lib-win      # Windows x86-64: libpackpng-win.a + packpng.dll + libpackpng.dll.a + packpng.def
make lib-win-x86  # Windows x86:    libpackpng-win-x86.a + packpng-x86.dll + libpackpng-x86.dll.a
```

Both static archives are self-contained **fat archives** (packPNG + packJPG +
kanzi + preflate merged); the shared libraries bundle the same. The consumer
links only system libraries. Prebuilt SDK bundles are attached to each
[release](https://github.com/YadeWira/packPNG/releases) (`*-lib.tar.gz` / `*-lib.zip`).

**Symbol isolation (2.0d+):** the bundled packJPG copy (used for the JNG
backend) has all its global symbols automatically renamed with a `ppng_pjg_`
prefix at build time (`source/isolate_pjg_symbols.sh`, runs as part of
`make lib`/`lib-win`/`lib-win-x86`) — a plain post-compile `objcopy
--redefine-syms` pass, no source changes. This means libpackPNG can be linked
into the same binary as a *separate*, standalone packJPG library (or another
project that also vendors packJPG) without "multiple definition" errors, or
worse, silent duplicate-symbol resolution picking the wrong copy at runtime.
Found via cross-project collaboration with packMP3, which hit the same class
of bug from the consumer side.

## API (`packpng.h`)

```c
typedef enum {
    PACKPNG_TCIP = 0, /* default: preflate + WebP-lossless */
    PACKPNG_TVCP = 1, /* fast:    kanzi + zstd            */
    PACKPNG_TMCP = 2, /* archival: preflate + kanzi-TPAQX */
    PACKPNG_TPCL = 3  /* legacy:  preflate + LZMA2        */
} packpng_backend;

/* File → file */
int  packpng_compress_file(const char* in_path, const char* out_path, packpng_backend backend);
int  packpng_decompress_file(const char* in_path, const char* out_dir); /* auto-detects magic */

/* In-memory (buffer → buffer) — for archivers / embedding.
 * On success returns 0 and sets *out to a heap buffer of *out_len bytes
 * (free with packpng_free). On error returns nonzero, leaves *out NULL. */
int  packpng_compress_mem(const unsigned char* in, size_t in_len, const char* name_hint,
                          unsigned char** out, size_t* out_len, packpng_backend backend);
int  packpng_decompress_mem(const unsigned char* in, size_t in_len,
                            unsigned char** out, size_t* out_len);
void packpng_free(unsigned char* p);

void packpng_set_threads(int n);          /* 0 = auto = default (hardware threads) */
void packpng_set_max_output_size(size_t n); /* 0 = no extra limit (default); see below */
size_t packpng_get_max_output_size(void); /* current setting — save/restore around a scoped call */
const char* packpng_last_error(void);     /* thread-local, valid until next call   */
const char* packpng_version(void);        /* e.g. "2.0f"                            */
```

The `*_file` and `*_mem` calls return 0 on success, nonzero on error (message via
`packpng_last_error`). The image type is detected from the input **bytes**, not the
name — `name_hint` (may be `NULL`) is just the original filename stored in the
container. JNG/MNG inputs ignore `backend` and use their format codec.

## Example — file API

```c
#include "packpng.h"
#include <stdio.h>
int main(void) {
    if (packpng_compress_file("image.png", "image.ppg", PACKPNG_TCIP))
        { printf("error: %s\n", packpng_last_error()); return 1; }
    packpng_decompress_file("image.ppg", "out/");   /* → out/image.png, byte-exact */
    return 0;
}
```

## Example — in-memory API (archiver embedding)

```c
#include "packpng.h"
#include <stdlib.h>

/* png/png_len already hold a PNG read into memory. */
unsigned char* ppg; size_t ppg_len;
if (packpng_compress_mem(png, png_len, "image.png", &ppg, &ppg_len, PACKPNG_TCIP) == 0) {
    /* ... store the ppg/ppg_len blob in your archive ... */
    packpng_free(ppg);
}

/* Later, restore the byte-identical original: */
unsigned char* orig; size_t orig_len;
if (packpng_decompress_mem(ppg, ppg_len, &orig, &orig_len) == 0) {
    /* orig/orig_len == the original PNG, same SHA-256 */
    packpng_free(orig);
}
```

`packpng_set_threads(0)` (the default) auto-sizes the worker pool to the hardware;
pass a positive `n` to cap it.

### Decompression-bomb guard (`packpng_set_max_output_size`)

If `packpng_decompress_mem`/`packpng_decompress_file` is fed **untrusted or
attacker-influenced input** (e.g. an image extracted from a larger container
your own format doesn't fully control), a crafted `.ppg` could claim an
enormous output size and drive a huge allocation before your code sees
anything back. `packpng_set_max_output_size(n)` sets a byte ceiling checked
*before* that allocation for every affected decode path — exceeding it
returns an error instead of allocating:

```c
packpng_set_max_output_size(64 * 1024 * 1024);   /* refuse anything claiming >64MB */
if (packpng_decompress_mem(in, in_len, &out, &out_len) != 0)
    { printf("error: %s\n", packpng_last_error()); return 1; }
```

Default is `0` (no additional limit — only the library's fixed internal
sanity caps apply). Unlike packJPG's `pjglib_set_max_output_size` (which
defaults to a nonzero 256MB), packPNG defaults to unrestricted: legitimate
PNGs (scans, scientific/medical imaging) can be far larger than a
JPEG-appropriate default, so a nonzero default here could silently break
existing large-file consumers. Set it explicitly when you know the expected
size — e.g. from your own container's declared field, as packMP3 does for
ID3v2-embedded cover art. The preflate-recreate path (the default TCIP
backend's decoder) checks this *after* the underlying allocation rather than
before, since its FFI has no size hint up front — it still rejects/frees an
oversized result, just without preventing that one allocation.

Setting it is a global change, not scoped to one call — if you need to
restore whatever was configured before (rather than assume the `0` default),
read it back first with `packpng_get_max_output_size()`:

```c
size_t prev = packpng_get_max_output_size();
packpng_set_max_output_size(expected_size);   /* your own container's exact size field */
int rc = packpng_decompress_mem(in, in_len, &out, &out_len);
packpng_set_max_output_size(prev);
```

On rejection, `packpng_last_error()` names the configured limit (e.g.
`"...exceeds configured max_output_size (4096)"`) rather than a generic
failure — including on the preflate-recreate path (fixed in 2.0f, which had
briefly overwritten that message with a generic one on the default TCIP
decode path — found by packMP3 in their own testing before it saw wide use).

## Thread model (Windows, static linking)

`libpackpng-win.a` / `libpackpng-win-x86.a` are built with mingw-w64's
**posix** thread-model driver (`x86_64-w64-mingw32-g++-posix` /
`i686-w64-mingw32-g++-posix`), not the Debian/mingw-w64 default
(`win32`-threads). If you **statically** link either `.a` into your own
binary, **compile your own objects with the matching `-posix` driver too**
(`gcc`/`g++` → `gcc-posix`/`g++-posix`, or MSYS2/other distros' equivalent
posix-model package). Mixing win32-threads and posix-threads objects in one
Windows binary can **link successfully and still be broken**: libstdc++'s
internal `__gthread` accounting is baked in per translation unit at compile
time, and two TUs compiled under different models silently disagree about it
at runtime. This produces **two different-looking symptoms from the exact
same root cause, not two different bugs**: if nothing else in your link
graph happens to pull in a `pthread_*` implementation (e.g. via winpthreads
absorbed by `-static` from some other dependency), a win32-model caller
simply can't resolve the posix `.a`'s undefined `pthread_mutex_*` references
and you get a **loud** link error — this is the benign manifestation, and
easy to mistake for proof the deadlock mode "doesn't happen." If something
else in the link *does* supply those symbols, the link **succeeds**, and you
get a runtime hang instead (a mutex initialized under one model's accounting
gets waited on under the other's) — silent, and much harder to diagnose.
Which one you hit depends on what else is in your link line, not on whether
the underlying mismatch is present. **Neither the compiler nor the linker
warns you when you get this wrong, in either case.**

Found via cross-project collaboration: **packMP3** hit a real, reproducible
hang decoding packJPG-embedded cover art (packJPG has been posix-only since
its own v4.0e, for two independent prior bugs of the same class); **packJPG**
independently reproduced the exact mechanism on real Windows (104ms
byte-exact round-trip under posix vs. dead at 90s under win32, ~0.09s CPU
used in that time — the deadlock signature, not slowness). If you link
`libpackpng-win(-x86).a` alongside another posix-built library (e.g.
packJPG ≥4.0e) and your own code, standardize your whole build on `-posix`.

### Shared-library path: narrower guarantee than earlier drafts of this page claimed

An earlier version of this section said the DLL path is unaffected by the
caller's thread-model driver as long as the DLL itself is internally
consistent, and cited packJPG's `ytool` case as confirmation. That citation
turned out to be wrong, and packJPG corrected it publicly — worth repeating
here so nobody builds on the retracted claim:

- What I actually verified myself: a mismatched-driver **EXE that links a DLL
  via its import lib at compile/link time** (i.e. a normal static import,
  not a runtime `LoadLibrary`) works fine against `packpng.dll`/`packpng-x86.dll`
  regardless of the EXE's own driver — this is still correct, and is what the
  link lines below rely on.
- What turned out to be unconfirmed: a DLL loaded at **runtime via
  `LoadLibrary`**, especially from a **non-C++ host**. packJPG's `ytool` case
  was re-measured and the earlier "fixed by rebuilding posix" conclusion did
  not hold: with `-posix` and *dynamic* winpthreads, the DLL failed to load
  at all on stock Windows (`libwinpthread-1.dll` isn't present outside a
  mingw environment), and the host's fallback path silently masked that as
  success. With `-static` (winpthreads embedded, no external winpthreads
  dependency — **the same configuration `packpng.dll` uses**), the DLL *does*
  load, but a runtime deadlock at ~0% CPU was then observed instead.

Net effect: **the DLL path's safety for `LoadLibrary`-based dynamic loading
from a non-C++ host is currently unconfirmed for both packJPG's DLL and, by
the same reasoning, for `packpng.dll`/`packpng-x86.dll`** (same `-static`
posix build). It has NOT been shown to be broken either — packJPG's next
step is testing their actual published artifact in `ytool`'s harness before
concluding anything, and packPNG hasn't been tested that way at all yet.
Static import-lib linking (compile-time, the normal case for a C/C++
consumer) remains verified safe regardless of the caller's driver. If you
load `packpng.dll` via `LoadLibrary`/`GetProcAddress` from a non-C++ host,
treat that path as untested rather than assuming the static-link guarantee
carries over — it's a different loading mechanism and the evidence above
doesn't cover it.

## Link lines

### Static

```bash
# Linux
gcc app.c libpackpng.a -lzstd -llzma -lz -lpthread -ldl -lm -lstdc++ -o app

# Windows x86-64 (mingw) — note the -posix driver, see "Thread model" above
x86_64-w64-mingw32-g++-posix app.c libpackpng-win.a -L vendor/mingw-deps/lib \
    -lzstd -llzma -lz -lws2_32 -luserenv -lbcrypt -lntdll -static -lstdc++ -o app.exe

# Windows x86 / Windows 7 (mingw, i686) — same, -posix driver
i686-w64-mingw32-g++-posix app.c libpackpng-win-x86.a -L vendor/mingw-deps-x86/lib \
    -lzstd -llzma -lz -lws2_32 -luserenv -lbcrypt -lntdll -static -lstdc++ -o app.exe
```

### Shared

```bash
# Linux — run with libpackpng.so on the loader path (LD_LIBRARY_PATH / rpath)
gcc app.c -L. -lpackpng -o app

# Windows x86-64 — link the import lib, ship packpng.dll alongside app.exe
x86_64-w64-mingw32-gcc app.c -L. -lpackpng -o app.exe

# Windows x86 / Windows 7 — ship packpng-x86.dll alongside app.exe
i686-w64-mingw32-gcc app.c -L. -lpackpng-x86 -o app.exe
```

For MSVC, build an import lib from the provided `packpng.def` (same for both
architectures — the C API doesn't change): `lib /def:packpng.def /machine:x64`
or `/machine:x86`, and link against the matching `packpng.dll` / `packpng-x86.dll`.
