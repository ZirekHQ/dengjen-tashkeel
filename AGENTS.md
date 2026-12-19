# dengjen-tashkeel

Arabic diacritization (tashkeel) in Rust with an ONNX model, shipped as a Rust crate, a C API, a CLI, a Python wheel and Java bindings. Human contributors: see [`.github/CONTRIBUTING.md`](.github/CONTRIBUTING.md); its "Development checks" list is the verification gate.

# Layout
- `crates/core`: the engine and ONNX backends (`src/backend/`); `crates/capi`: the C API and `dengjen_tashkeel.h`; `crates/cli`; `crates/python`: the wheel.
- `bindings/java`: Gradle build for the Java bindings, natives and model artifacts.
- `packaging/`, `ports/`, `versions/`: Conan and vcpkg packaging. `scripts/`: release and version scripts.
- Docs: Antora pages in `docs/modules/ROOT/pages`.

# Rust Standards
- Validate model input and output: each batch row's lengths against the declared sequence length, and each output tensor's exact shape. Reject surplus or short output; never truncate input text silently.
- The C API documents, for every returned string, who owns it and which function frees it, and validates every raw pointer argument, `out_error` included. Keep `crates/capi/dengjen_tashkeel.h` in step with `crates/capi/src`.
- Pools and global initialisation fail with an error instead of waiting forever, and repeated initialisation with the same input succeeds.
- Tests that touch the process-global engine (`INFERENCE_ENGINE`) are isolated from each other; tests use lookups independent of the code under test.
- When the core, capi or linked crates change, run `scripts/natives-fingerprint.sh --update` and bump `nativesVersion`; when `crates/core/data/ort/model.onnx` changes, bump `modelVersion` (both in `bindings/java/build.gradle.kts`).

# Workflows and Release
- Pass untrusted values (refs, matrix values, PR data) through `env` into quoted shell variables, never `${{ }}` inside `run`; serialise payload fields with `toJSON`. Pin actions to commit SHAs, pass secrets by name instead of `secrets: inherit`, and gate live publishing jobs behind the `release` environment. `zizmor` checks workflows.
- Scripts that loop over dispatches or checks record each exit status and fail at the end, instead of aborting on the first.
- Release scripts select only complete tags reachable from `main`, and a version bump regenerates `Cargo.lock`. See "Releasing" in `.github/CONTRIBUTING.md`.

# Docs
- Qualify claims to what the code does, and keep `README.md`, `.github/CONTRIBUTING.md`, the PR template and the Antora pages consistent with each other and with workflow names.

# Git
- Squash-merged Conventional Commit PR titles ending in `(#issue)` or `NO_ISSUE`; mark breaking changes with `!` or a `BREAKING CHANGE:` footer. No `CHANGELOG` file: releases carry the notes.
- Name branches `<type>/<issue>_<snake_case_description>` (`<issue>` is the bare number, e.g. `306`), or `<type>/NO_ISSUE_<snake_case_description>` when no issue exists.
- Keep pre-existing issues unrelated to the assigned issue out of the change; file an issue for them instead.
- Never edit a test to make it pass.

# Org rules
These hold in every ZirekHQ repository. The reasons are in the [decision records](https://github.com/ZirekHQ/.github/blob/main/docs/decisions/README.md); the full list is [`ZirekHQ/.github/AGENTS.md`](https://github.com/ZirekHQ/.github/blob/main/AGENTS.md). If a rule here and a rule above disagree, open an issue in `ZirekHQ/.github` instead of choosing one.
- Nothing derived from eSpeak NG outside espeak-ng-oxide and the current Kurmanji data in eDeng's `edeng-kmr`: no code, data files, rules or recorded output.
- espeak-ng-oxide is a bridge for languages eDeng lacks: only dengjen's `espeak` feature reaches it, App Store builds leave it out, and it retires one language at a time.
- Text-to-phoneme rules, lexicons and normalization belong in eDeng. dengjen picks a language's phonemizer only in `dengjen-phonemizer`.
- eDeng is MPL-2.0 (`edeng-kmr` GPL until the clean pack). App Store builds use only permissive or MPL-2.0 dependencies.
- Every language data file names its real source and licence.
- A language moves to eDeng only with voices trained on its sound set.
- Each feature has one owning repository; check the [ownership table](https://github.com/ZirekHQ/.github/blob/main/docs/architecture.md#who-owns-what) before adding one.
