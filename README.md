# dengjen-tashkeel

[Project board](https://github.com/orgs/ZirekHQ/projects/1) — live roadmap and status for this repo's issues.

Arabic-text diacritic (tashkeel) restoration using an ONNX neural model,
trained mainly on MSA data from [Hareef](https://github.com/mush42/hareef).

Available as a Rust crate, a C ABI, a Python package, a Java library, and a standalone CLI.

## Non-scope

Diacritization only — not a general-purpose Arabic NLP toolkit.

## Known limitation

Accuracy is bounded by the underlying Hareef model: it can mis-diacritize
proper nouns and other words whose correct case ending depends on context
it wasn't trained to resolve. For example, given `عن أمير المؤمنين أبي حفص
عمر بن الخطاب`, the name `حفص` comes out as `حِفَصِ` ("hifsi") instead of
the grammatically correct `حَفْصٍ` ("hafsin"). See
[issue #28](https://github.com/ZirekHQ/dengjen-tashkeel/issues/28) for
the full discrepancy. This is a model-accuracy limitation, not a bug in
this library's code.

## Install

**Rust:**

```bash
cargo add dengjen-tashkeel
```

The default features (`ort-static`, `rayon`) statically link a bundled
ONNX Runtime, so this works with no extra setup. To load a system ONNX Runtime
instead, use `default-features = false, features = ["ort-dylib"]` and set
`ORT_DYLIB_PATH` or call `init_ort_dylib(path)` before
`create_inference_engine` (see the docs' Installation page).

Both features embed the default model. To load every model from a path and keep the
library small, use `features = ["ort-dylib-external"]` instead; `create_inference_engine(None)`
then fails with a model-load error.

**Python:**

```bash
pip install dengjen-tashkeel-py
```

Published to PyPI as `dengjen-tashkeel-py` by the `publish-python.yaml` CI
workflow, which `release.yaml` runs after tagging each release (merging the
Prepare release PR). If no wheel exists for your platform (see
**Supported platforms**), build it yourself (see **Building** below). The
wheel depends on `onnxruntime` (installed automatically by
`pip`); don't have `onnxruntime-gpu` installed alongside it — they share
the same import name.

**C:** download the prebuilt `dengjen-tashkeel-capi-<target>` archive for
your platform from [GitHub
Releases](https://github.com/ZirekHQ/dengjen-tashkeel/releases). Each
archive bundles the built shared library (`.so`/`.dylib`/`.dll`) together
with [`dengjen_tashkeel.h`](./crates/capi/dengjen_tashkeel.h) — link
against the library and include the header, no need to build from source.

The library and header are also available through a self-hosted [vcpkg
custom registry](https://learn.microsoft.com/en-us/vcpkg/consuming/git-registries)
— this repository itself, referenced directly by git, no separate server
needed. Add it to your project's `vcpkg-configuration.json`:

```json
{
  "default-registry": {
    "kind": "builtin",
    "baseline": "<current vcpkg builtin-registry baseline>"
  },
  "registries": [
    {
      "kind": "git",
      "repository": "https://github.com/ZirekHQ/dengjen-tashkeel",
      "baseline": "<commit-sha of the dengjen-tashkeel commit to pin>",
      "packages": ["dengjen-tashkeel-capi"]
    }
  ]
}
```

then add `dengjen-tashkeel-capi` to your `vcpkg.json` dependencies and run
`vcpkg install`.

[ConanCenter](https://github.com/conan-io/conan-center-index) requires
recipes to build from source, which this project's C API can't do
without a Rust toolchain in Conan's build environment, so this isn't
published there. Instead, clone this repository and export the recipe
into your local Conan cache:

```bash
conan create packaging/conan --version=2.0.0
```

then add `dengjen-tashkeel-capi/2.0.0` to your `conanfile.txt`/`conanfile.py`
`requires`. See [packaging/README.md](./packaging/README.md) for how both
are maintained.

**Java:** requires JDK 22 or later (the Foreign Function & Memory API is final from JDK 22). Native jars exist only for `linux-x86_64`,
`windows-x64`, and `macos-aarch64`; on other platforms, build the C ABI library
yourself and set `-Ddengjen.tashkeel.native.library.path` (below).

```kotlin
implementation("io.github.zirekhq:dengjen-tashkeel:3.0.2")
```

Published to Maven Central by the `publish-java.yaml` CI workflow, which
`release.yaml` runs after tagging each release (merging the Prepare release
PR). The binding uses the JDK Foreign Function & Memory
API (`java.lang.foreign`), not JNA, to load the native
`dengjen_tashkeel_capi` shared library. The native libraries (`linux-x86_64`,
`windows-x64`, `macos-aarch64`) ship in the `dengjen-tashkeel-natives` artifact, which the main
dependency pulls in; it is published only when the native code changes, so its version differs from
the binding's. To use a library you built or placed yourself instead, set
`-Ddengjen.tashkeel.native.library.path=/path/to/library` (a file path, not
a directory — `java.library.path` is not consulted).

The native library does not embed onnxruntime (nor the model, which comes from the `dengjen-tashkeel-model` artifact, a dependency of the main one): install `onnxruntime` 1.28 or newer
(the `libonnxruntime.so`, `libonnxruntime.dylib` or `onnxruntime.dll` of the official release, or the
copy inside the `onnxruntime` pip package) and point to it with `-Ddengjen.tashkeel.onnxruntime.path=/path/to/library`
or the `ORT_DYLIB_PATH` environment variable; otherwise the platform loader search path is used.
Also add
`--enable-native-access=ALL-UNNAMED` to your own JVM invocation to avoid a
native-access warning.

**CLI:** either build from source (see **Building**) or `cargo install
dengjen-tashkeel-cli` (published to crates.io).

## Supported platforms

| Artifact | Platforms |
| --- | --- |
| C ABI archives, CLI binaries (cargo-dist) | `aarch64-apple-darwin`, `x86_64-unknown-linux-gnu`, `aarch64-unknown-linux-gnu`, `x86_64-pc-windows-msvc` |
| Python wheels (`abi3`, CPython 3.11+) | the same four targets; Linux wheels are `manylinux_2_28` |
| Java native jars | `linux-x86_64`, `windows-x64`, `macos-aarch64` (JDK 22+) |
| vcpkg port | macOS arm64, Linux x64, Windows x64 (not MinGW) |
| Conan recipe | macOS armv8, Linux x86_64, Windows x86_64 (MSVC only) |

CI exercises the Rust workspace on Linux x86_64, Linux aarch64, and Windows for every pull
request, and on macOS for every version-bump pull request, after each merge to `main` and
nightly. On x86_64, the bundled ONNX Runtime needs a CPU with AVX2 (CI fails fast on runners
without it). Minimum supported Rust version: 1.92.0.

## Quick start

**Rust:**

```rust
use dengjen_tashkeel::{create_inference_engine, do_tashkeel};

// None = use the bundled model.
let engine = create_inference_engine(None)?;
let diacritized = do_tashkeel(&engine, "بسم الله الرحمن الرحيم", None, false)?;
```

`do_tashkeel`'s third argument is an optional taskeen threshold (see
below) and the fourth is `preprocessed` — pass `true` only if `text` is
already sentence-segmented, otherwise the library segments it for you.
The library segments the text into sentences and caps each sentence at
`CHAR_LIMIT` (12,000 characters); a single longer sentence returns
`Err(DengjenTashkeelError::InputTooLong(_))`. With `preprocessed = true` the whole text is one
sentence. The CLI does not truncate input: with an input file it passes each line to the library and
exits with that error for an over-long sentence; from stdin it reads all of stdin.

**Python:**

```python
from dengjen_tashkeel_py import tashkeel

tashkeel("بسم الله الرحمن الرحيم")
```

The Rust side logs via the `log` facade but installs no backend; if you
want its diagnostics (e.g. a redundant-init warning) surfaced through
Python's own `logging` module, install [`pyo3-log`](https://github.com/vorner/pyo3-log)
in your embedding process.

**C:**

The header exports four functions, spelled exactly as shown: `dengjen_tashkeel_init`,
`dengjenTashkeelTashkeel`, `dengjenTashkeelTashkeelWithOptions` (the same call with its settings in
a `DengjenTashkeelOptions` struct), and `dengjen_tashkeel_free_string`. Errors come back through the
`ExternError` out-parameter (`code == 0` is success). Release every returned string and every
non-null `err.message` with `dengjen_tashkeel_free_string`. Without a prior
`dengjen_tashkeel_init`, the first `dengjenTashkeelTashkeel` or `dengjenTashkeelTashkeelWithOptions`
call initializes the bundled model lazily, after which `dengjen_tashkeel_init` returns `DENGJEN_TASHKEEL_ALREADY_INITIALIZED` (4) and keeps the
existing engine. A null `text` argument returns `DENGJEN_TASHKEEL_INVALID_ARGUMENT` (5).

```c
#include <stdio.h>
#include "dengjen_tashkeel.h"

int main(void) {
    ExternError err = {0};

    /* Optional: NULL loads the bundled model. Must precede the first tashkeel call. */
    dengjen_tashkeel_init(NULL, &err);
    if (err.code != 0) {
        fprintf(stderr, "%s\n", err.message);
        dengjen_tashkeel_free_string(err.message);
        return 1;
    }

    /* NULL threshold disables taskeen; false = let the library segment sentences. */
    char *out = dengjenTashkeelTashkeel("بسم الله الرحمن الرحيم", NULL, false, &err);
    if (err.code != 0) {
        fprintf(stderr, "%s\n", err.message);
        dengjen_tashkeel_free_string(err.message);
        return 1;
    }
    puts(out);
    dengjen_tashkeel_free_string(out);
    return 0;
}
```

See [`ffi_usage_example.py`](./crates/capi/ffi_usage_example.py) for the same flow via `ctypes`.

**Java:**

```java
import io.github.zirekhq.dengjen.tashkeel.Tashkeel;
import java.util.Optional;

Tashkeel tashkeel = Tashkeel.loadDefault();
String diacritized = tashkeel.diacritize("بسم الله الرحمن الرحيم", Optional.empty(), false);
```

`diacritize`'s second argument is an optional taskeen threshold (see
below) and the third is `preprocessed` — pass `true` only if the text is
already sentence-segmented, otherwise the library segments it for you.
Errors surface as a checked `TashkeelException`, whose `reason()` is an
exhaustively switchable sealed type: `InputTooLong`, `InferenceError`, `ModelLoadError`
for codes 1-3, and `Unknown(code, message)` for every other code in `dengjen_tashkeel.h`.

**CLI:**

```bash
echo "بسم الله الرحمن الرحيم" > input.txt
dengjen-tashkeel -f input.txt
```

```text
Usage: dengjen-tashkeel [OPTIONS]

Options:
  -f, --input-file <INPUT_FILE>    Input file (default `stdin`)
  -o, --output-file <OUTPUT_FILE>  Output file (default `stdout`)
  -i, --interactive                Use interactive mode (useful for testing)
  -t, --taskeen                    Use sukoon for case-ending diacritic if the model is uncertain
  -p, --prob <PROB>                Taskeen threshold probability [default: 0.95]
  -x, --onnx <ONNX_MODEL>          ONNX model (default: use bundled model if available)
  -h, --help                       Print help
  -V, --version                    Print version
```

The `--taskeen` help text mentions case-ending diacritics, but the threshold
applies to every predicted diacritic (see below). With neither `--input-file`
nor `--output-file`, the CLI runs in interactive mode by default. Set `TASHKEEL_LOG` (an `env_logger` filter such
as `debug`; default `info`) to change log verbosity.

## The taskeen option

When enabled (`taskeen_threshold` in Rust/Python, `--taskeen`/`--prob` in
the CLI), the model substitutes a sukoon for the predicted diacritic wherever its
confidence (the probability of its top prediction at that position) is below the
threshold (0 to 1). This applies at every character that receives a
diacritic, not only the final case ending.

## Building

Requires [Rust](https://www.rust-lang.org/tools/install).

```bash
cargo build --release
```

Builds the `dengjen_tashkeel_capi` library and the `dengjen-tashkeel` CLI
under `target/`.

To build the Python wheel, install
[maturin](https://github.com/pyo3/maturin):

```bash
cd crates/python
python3 -m venv .venv
source .venv/bin/activate
pip install maturin
maturin build --release --strip
```

The wheel is written to `target/wheels/`.

## Credits

Created by [mush42](https://github.com/mush42) (Musharraf Omer).

## License

Dual-licensed under [MIT](./LICENSE-MIT) or [Apache-2.0](./LICENSE-APACHE), at your option.

---

## 💝 Support This Project

If this repository saves you time and effort, please consider supporting it!

- ⭐ [Star on GitHub](https://github.com/ZirekHQ/dengjen-tashkeel)
- 🐦 [Share on Twitter](https://twitter.com/intent/tweet?text=dengjen-tashkeel%20-%20Arabic%20diacritic%20restoration&url=https%3A%2F%2Fgithub.com%2FZirekHQ%2Fdengjen-tashkeel)
- 💖 [Support on Open Collective](https://opencollective.com/zirek)
