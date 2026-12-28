# Packaging

`dengjen-tashkeel-capi`'s vcpkg port (`ports/dengjen-tashkeel-capi/`, registered
via `versions/`) and Conan recipe (`packaging/conan/conanfile.py`) both
download the prebuilt cdylib + header from a GitHub Release instead of
building from source — neither vcpkg nor Conan has a Rust toolchain available
in its build environment. See [issue #24](https://github.com/ZirekHQ/dengjen-tashkeel/issues/24).

`versions/baseline.json` registers `dengjen-tashkeel-capi` at `2.0.0`, and
both the vcpkg port and Conan recipe carry the real checksums for that
release's `dengjen-tashkeel-capi-<target>` archives. They can lag the
workspace version (currently the same, `2.0.0`) by design — see
[CONTRIBUTING.md](../.github/CONTRIBUTING.md) step 4 — until a maintainer
ships a follow-up PR pointing them at a newer release:

1. Download each release asset and compute its checksum:
   ```bash
   version=<new-version>
   for target in aarch64-apple-darwin x86_64-unknown-linux-gnu; do
     asset="dengjen-tashkeel-capi-${target}.tar.xz"
     curl -fsSLO "https://github.com/ZirekHQ/dengjen-tashkeel/releases/download/v${version}/${asset}"
     echo "$asset sha512: $(sha512sum "$asset" | cut -d' ' -f1)"
     echo "$asset sha256: $(sha256sum "$asset" | cut -d' ' -f1)"
   done
   asset="dengjen-tashkeel-capi-x86_64-pc-windows-msvc.zip"
   curl -fsSLO "https://github.com/ZirekHQ/dengjen-tashkeel/releases/download/v${version}/${asset}"
   echo "$asset sha512: $(sha512sum "$asset" | cut -d' ' -f1)"
   echo "$asset sha256: $(sha256sum "$asset" | cut -d' ' -f1)"
   ```
2. Paste the `sha512` values into the matching `CAPI_SHA512` entries in
   `ports/dengjen-tashkeel-capi/portfile.cmake`, and the `sha256` values into
   `_RELEASE_ASSETS` in `packaging/conan/conanfile.py`.
3. If the version being released differs from what's already recorded, bump
   it in `ports/dengjen-tashkeel-capi/vcpkg.json`, `portfile.cmake`'s
   `CAPI_VERSION` and `conanfile.py`'s `version`. The literal version
   numbers in the root README and the docs' `installation.adoc` are bumped by
   `scripts/bump-version.sh` in the release PR.
4. Recompute the port's git-tree hash (vcpkg's version file must match the
   *exact* contents of `ports/dengjen-tashkeel-capi/` after the above edits)
   and put the result in `versions/d-/dengjen-tashkeel-capi.json`:
   ```bash
   git add ports/dengjen-tashkeel-capi
   git write-tree --prefix=ports/dengjen-tashkeel-capi/
   ```
   Then update `versions/baseline.json`'s `"default"` map entry to
   `{"dengjen-tashkeel-capi": {"baseline": "<version>", "port-version": 0}}`.
   Any later port-only change (no new upstream version) bumps `port-version`
   instead. CI's `vcpkg-versions` job fails when `versions/` and the port
   disagree.
5. Verify end-to-end before merging:
   ```bash
   # vcpkg, from a vcpkg checkout with this repo added as a registry
   vcpkg install dengjen-tashkeel-capi

   # Conan
   conan create packaging/conan --version=<new-version>
   ```

## Windows import library

cargo-dist packages `dengjen_tashkeel_capi.dll` but not the `.dll.lib` rustc emits
beside it, so the release archives alone do not link on Windows. Releases from 2.0.0 on
publish `dengjen_tashkeel_capi-x86_64-pc-windows-msvc.dll.lib` (plus a `.sha256`) as a
separate asset. The port and recipe download it with its own checksum on Windows only and
install it as `dengjen_tashkeel_capi.dll.lib`. When bumping the version, also recompute
that asset's SHA512 (port) and SHA256 (recipe, `_WINDOWS_IMPORT_LIBRARY`):

```bash
asset=dengjen_tashkeel_capi-x86_64-pc-windows-msvc.dll.lib
curl -fsSLO "https://github.com/ZirekHQ/dengjen-tashkeel/releases/download/v${version}/${asset}"
sha512sum "$asset"; sha256sum "$asset"
```

## Why not submit to the central registries?

Both [the vcpkg curated registry](https://github.com/microsoft/vcpkg) and
[ConanCenter](https://github.com/conan-io/conan-center-index) expect ports to
build from source; submitting a binary-only port there would need a
Rust-in-vcpkg / Rust-in-Conan build story this project doesn't have yet.
Instead:

- **vcpkg** consumers add this repository directly as a
  [custom git registry](https://learn.microsoft.com/en-us/vcpkg/consuming/git-registries)
  (see the root README's "Install" section under **C:**) — no server or approval needed,
  because vcpkg's git-registry protocol works against a bare git repo.
- **Conan** has no equivalent zero-infrastructure distribution path, so
  consumers run `conan create packaging/conan --version=<version>` locally to
  populate their own cache (see the root README's "Install" section under
  **C:**).

## Conan test_package

`packaging/conan/test_package` links a C program against the package and runs it. The
`conan-package` CI job runs `conan create` on Linux and Windows for every pull request.
`macos.yaml` runs it on macOS for every version-bump pull request, after each merge to `main`
and nightly.
