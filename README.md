# WSILabs/.github

Organization-wide files for WSILabs.

- [LICENSING.md](LICENSING.md): how WSILabs software is licensed, what counts as
  commercial use, and how to get a commercial license.
- [profile/README.md](profile/README.md): the organization's GitHub profile page.
- [actions/setup-winlibs](actions/setup-winlibs/action.yml) and
  [actions/setup-vcpkg](actions/setup-vcpkg/action.yml): the toolchain and C
  libraries for cgo builds on Windows (setup-vcpkg also works on Linux and
  macOS). See below.

## Windows cgo builds

WSILabs builds cgo code on Windows with **winlibs GCC 15.3 (msvcrt)** and
static C libraries from **vcpkg's `x64-mingw-static` triplet**, not MSYS2.
MSYS2's rolling GCC 16 can't build the vcpkg libraries, its runtime DLLs crash
winlibs-built C++ code when both are on PATH, and on 2026-12-23 it stopped
publishing libavif for mingw64.

```yaml
    runs-on: windows-latest
    defaults:
      run:
        shell: bash
    env:
      CGO_ENABLED: "1"
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-go@v5
        with:
          go-version-file: go.mod
      - uses: WSILabs/.github/actions/setup-winlibs@main
      - uses: WSILabs/.github/actions/setup-vcpkg@main
        with:
          vcpkg-triplet: x64-mingw-static
      - run: |
          export PATH="$WINLIBS_BIN:$PATH"
          go test ./...
```

- **Re-prepend `$WINLIBS_BIN` in every bash step.** Git Bash puts Git for
  Windows' own `/mingw64/bin` first on PATH in each step, and its older
  `libstdc++-6.dll` makes winlibs-built binaries exit with `0xc0000139`.
  setup-vcpkg does this itself.
- **GCC bug 54412.** MinGW GCC emits aligned AVX stores to the Win64 stack,
  which is only 16-byte aligned, so libjxl and openjph crash intermittently
  with an access violation at `0xffffffffffffffff`. setup-winlibs sets
  `-Wa,-muse-unaligned-vector-move` in `CGO_CFLAGS`/`CGO_CXXFLAGS`, and
  setup-vcpkg's bundled `x64-mingw-static` triplet passes it to the libraries.
  A repo's own `.github/vcpkg-triplets/x64-mingw-static.cmake` replaces the
  bundled one, so drop that copy when switching to setup-vcpkg.
- setup-vcpkg checks vcpkg out at the manifest's `builtin-baseline`, caches
  what it builds, and sets `PKG_CONFIG_PATH`. Inputs: `manifest-dir`,
  `features`, `install-root`, `overlay-triplets`, `cache-salt`; output
  `install-dir`.
- Local setup that matches CI: wsireader's `docs/windows-dev.md` and
  `scripts/devenv.sh`.
