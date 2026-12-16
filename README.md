# w32api (WinCE, LLVM-compatible fork)

Free headers and import-library definitions for the Windows CE
Win32 API, for building CeGCC-era (`arm-mingw32ce`) code with the
LLVM WinCE toolchain (clang/LLD, `--target=armv5te-unknown-wince`).

Fork of [enlyze/w32api](https://github.com/enlyze/w32api)
(branch `wip`), the CeGCC-customised descendant of MinGW w32api
3.13 + patches. Upstream history is preserved; fork changes are
small and listed in `NOTICE`.

## License

Public domain as declared in `README.w32api`, with the per-file
exceptions listed in `NOTICE` (winsock BSD/DEC portions, Mesa
`gl.h`, SGI `glext.h`/`glu.h`, Autoconf build files). Keep those
notices when redistributing the files concerned.

## Use with the LLVM WinCE toolchain

The convention is **w32api headers + generated-kit import
libraries only**. Do not add the generated kit's `include/` to
the same compile: it has same-named headers (`windows.h`,
`commctrl.h`, ...) with inferred declarations, and whichever
include path wins shadows the other.

```sh
clang --target=armv5te-unknown-wince \
  --sysroot=<toolchain>/armv5te-unknown-wince \
  -I<w32api>/include \
  app.c -mwindows -fuse-ld=lld \
  -L<generated-kit>/lib -lcoredll -lcommctrl -lws2 \
  -o app.exe
```

Notes:

- Windows CE is Unicode-only. `windef.h` now defaults
  `UNICODE`/`_UNICODE` on when `_WIN32_WCE` is set (opt out with
  `W32API_NO_UNICODE_DEFAULT`), and defaults `_WIN32_IE` to
  `0x0600` on WinCE 6 so `commctrl.h` does not hide
  `INITCOMMONCONTROLSEX`/`InitCommonControlsEx`.
- `include/tchar.h` is supplied by this fork (upstream w32api
  never had one). Wide `_tfopen`/`_topen` are intentionally
  absent: the sysroot has no `_wfopen`/`_wopen`.
- Do not define `__CEGCC__` for this toolchain: `windows.h` then
  stops auto-including `winsock2.h`. `__MINGW32CE__` is harmless
  but unnecessary; the driver predefines `__WINCE__`,
  `UNDER_CE` and `_WIN32_WCE=0x0600`.
- Headers existing does not mean the DLL exists on a given
  device (e.g. `aygshell.h` compiles, but `-laygshell` only
  links if the device image actually contains aygshell).
  Declaration correctness for a specific device is the
  generated kit's job, not this header set's.
- `include/GL/`, `include/ddk/`, `include/directx/` and
  `include/gdiplus/` are desktop surfaces kept for completeness;
  they are not part of the WinCE bundle.

No Microsoft SDK, ROM or Platform Builder material was used.
