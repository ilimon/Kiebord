<div align="center">

<img src="/store/feature-graphic.png" alt="NBoard Plus" width="100%" />

# NBoard Plus

**A Bangla-first, privacy-respecting Android keyboard.**  
*Open source. No telemetry. Built for daily use.*

[![CI](https://github.com/ilimon/NBoard/actions/workflows/ci.yml/badge.svg)](https://github.com/ilimon/NBoard/actions/workflows/ci.yml)
[![Release](https://img.shields.io/github/v/release/ilimon/NBoard?color=0E8A6E)](https://github.com/ilimon/NBoard/releases/latest)
[![License: GPL-3.0](https://img.shields.io/badge/License-GPL--3.0-0E8A6E.svg)](https://www.gnu.org/licenses/gpl-3.0)
[![Kotlin](https://img.shields.io/badge/Kotlin-Jetpack%20Compose-7F52FF?logo=kotlin&logoColor=white)](https://kotlinlang.org)
[![Rust](https://img.shields.io/badge/Core-Rust%20borno--engine-orange?logo=rust&logoColor=white)](native/borno-engine)

**[Download APK](https://github.com/ilimon/NBoard/releases/latest)** · **[Report an Issue](https://github.com/ilimon/NBoard/issues)** · **[Changelog](CHANGELOG.md)** · **[Fork Notes](FORK.md)**

</div>

---

## About NBoard Plus

**NBoard Plus** (`io.github.ilimon.nboard`) is a community fork of **[KieBoard+](https://github.com/Aapan19/Kiebord)** by **Aapan19**, which itself is a modernized fork of the original **[Kiebord](https://github.com/JayedAhsan/Kiebord)** by **Jayed Ahsan Saad (Codepotro)**.

It preserves the Bangla-first typing engine, the Rust `borno-engine` core, and the Jetpack Compose UI while focusing on:

- **Quiet privacy** — no analytics, no telemetry, no network calls without explicit opt-in.
- **Unified NBoard Plus branding** — cohesive adaptive icons, themes, About screen, and in-app visual identity.
- **Verifiable releases** — signed APKs (v1 + v2), published SHA-256 fingerprint, and CI-tested builds.
- **Active maintenance** — clear upstream sync policy, public issues, and transparent fork notes.

---

## Fork Lineage & Credit

NBoard Plus would not exist without the foundational work of both upstream projects and their authors.

| Stage | Project | Author | Repository |
| :--- | :--- | :--- | :--- |
| **Original** | Kiebord / BornoTSF | Jayed Ahsan Saad (Codepotro) | [JayedAhsan/Kiebord](https://github.com/JayedAhsan/Kiebord) |
| **Parent Fork** | KieBoard+ | Aapan19 | [Aapan19/Kiebord](https://github.com/Aapan19/Kiebord) |
| **Current Fork** | **NBoard Plus** | ilimon | [ilimon/NBoard](https://github.com/ilimon/NBoard) |

> **Full credit** goes to **Jayed Ahsan Saad** for the original Bangla transliteration engine, BornoTSF/Kiebord architecture, and dictionaries, and to **Aapan19** for the Kotlin + Jetpack Compose redesign, Rust `borno-engine` integration, and KieBoard+ foundation.

See [`FORK.md`](FORK.md) for the complete fork history, backport candidates, and upstream sync policy.

---

## Features

### Typing & Language
- **Bangla first** — Borno Phonetic, Avro Phonetic, Borno Easy, National (BSTI), Probhat, Khipro, Unijoy, Swadhin
- **English** — QWERTY, Borno Math
- **Arabic** — with dedicated Harakat / diacritics row
- **Turkish** — Türkçe (Q), Türkçe (Compact), Türkçe (F)
- **Gesture typing** across supported layouts
- **Next-word predictions** on-device
- **Spacebar & backspace cursor gestures**
- **Cursor-aware suggestions** and auto-capitalization
- **Shift-hold consistency** during gesture typing

### Privacy & Trust
- No telemetry, no analytics, no tracking SDKs
- Clipboard sensitive-data detection (OTPs, Luhn-valid card numbers, password-like tokens)
- Optional on-device translation — disabled by default, requires explicit opt-in
- Signed releases with published certificate fingerprint
- Reproducible CI verification (`ci.yml` + `release.yml`)

### Customization
- Quick-action long-press toggles and per-key remapping (e.g., `Z → Undo`)
- Number-row-aware symbols pages
- Emoji panel with fuzzy search and category filters
- JSON theme engine with import/export and collision-safe IDs
- Dynamic JSON layouts and `.bornolang` language packs

### Reliability
- Unified NBoard Plus theme and icon scaling across toolbars
- Immediate theme re-application on keyboard show
- Defensive resource loading (adaptive icon + vector fallback)
- Signed APK compatibility across file managers and installers (v1 + v2 signatures)

---

## Download & Verification

Download the latest signed build from the **[Releases page](https://github.com/ilimon/NBoard/releases/latest)**.

Current release assets typically include:
- `app-arm64-v8a-release.apk` — modern 64-bit devices (recommended)
- `app-armeabi-v7a-release.apk` — older 32-bit devices

> **Important:** Release APKs now include **both v1 (JAR) and v2 (APK Signing Block) signatures**.  
> Some file managers and installers only inspect v1 (`META-INF/`) signatures; the dual-signing fix ensures they report verified correctly.

### Verify the signing certificate

```bash
apksigner verify --print-certs app-arm64-v8a-release.apk
```

Expected certificate details:

```text
Certificate DN: CN=NBoard Plus, OU=Personal, O=ilimon, C=BD
Key alias:      nboard
SHA-256 digest: 943183761fa70df79c6700a8626af7622c20637ce0926fc4fa61b7cc26cd4cbe
```

Colon-formatted fingerprint:

```text
94:31:83:76:1F:A7:0D:F7:9C:67:00:A8:62:6A:F7:62:2C:20:63:7C:E0:92:6F:C4:FA:61:B7:CC:26:CD:4C:BE
```

> If a downloaded APK shows a different certificate, do **not** install it — report it via [Issues](https://github.com/ilimon/NBoard/issues).

---

## APK Size & Build Variants

The current **full release** is roughly **25–27 MB** because it bundles the full native `borno-engine` payload, Compose UI, optional translation hooks, and multi-ABI/native assets in one artifact. By comparison:

- Upstream **Kiebord v0.3.7** is ~**9.12 MB** (single/lean baseline build).
- Upstream **KieBoard+ v1.0.4** ships **full (~33 MB)** and **lite (~9.33 MB)** variants.

### Why NBoard Plus is currently heavier than the lite target
1. **Multiple native ABIs / universal packaging** — bundling `arm64-v8a` and `armeabi-v7a` (and/or x86_64) increases APK size.
2. **Optional translation / ML components** — ML Kit / Bergamot model hooks add weight if included in the full build.
3. **Resource shrinking previously disabled** — disabled in the v1.0.3 icon crash hotfix to prevent stripping adaptive/vector resources. It can be re-enabled safely with explicit keep rules.
4. **R8 / minification** — verify `isMinifyEnabled = true` for release builds.

### Target direction for lite builds
- **ABI splits** — publish per-ABI APKs (`arm64-v8a` primary, `armeabi-v7a` legacy).
- **Lite vs Full flavors** — exclude optional translation/ML models from `lite`.
- **Resource shrinking + keep rules** — re-enable with `res/raw/keep.xml` for adaptive icon/vector drawables and JNI-referenced classes.
- **Native stripping** — ensure Rust `--release` builds strip symbols (`strip = "symbols"`).

Goal: bring the primary `arm64-v8a` lite build down to the **~9–10 MB** range while keeping the full build available for users who want optional translation packs.

---

## Build from Source

### Requirements
- Android SDK Platform **35+** (project currently targets SDK 36; build-tools resolved dynamically in CI)
- JDK **17** (or 21)
- Android NDK **`26.2.11394342`**
- Rust **1.75+**
- `cargo-ndk` (only when modifying or cross-compiling the Rust engine)

### Clone & build debug

```bash
git clone https://github.com/ilimon/NBoard.git
cd NBoard
chmod +x gradlew
./gradlew assembleDebug
```

### Run unit tests (Kotlin)

```bash
./gradlew testDebugUnitTest
```

### Run Rust engine tests

```bash
cargo test --manifest-path native/borno-engine/Cargo.toml
```

### Cross-compile Rust engine for Android

```bash
rustup target add aarch64-linux-android armv7-linux-androideabi x86_64-linux-android
cargo install cargo-ndk

cd native/borno-engine
cargo ndk -t arm64-v8a -t armeabi-v7a -t x86_64 \
  -o ../../feature/ime/src/main/jniLibs build --release
```

### Release signing (local)

Release builds read signing values from environment variables:

```text
KEYSTORE_FILE      Path to .jks/.p12 keystore
KEYSTORE_PASSWORD  Keystore password
KEY_ALIAS          Key alias (expected: nboard)
KEY_PASSWORD       Key password
```

If variables are absent, **CI release builds fail loudly** instead of silently producing an unsigned/debug APK.

---

## Repository Structure

```text
NBoard/
├── app/                      # Application entry, onboarding, settings UI, launcher resources
│   └── src/main/res/         # Adaptive icons, mipmaps, app-level drawables
├── core/
│   ├── common/               # Shared models (KeyDef, KeyType, input models)
│   ├── data/                 # Preferences datastore, layout repositories, packs
│   └── theme/                # Theme models, parser, import/export
├── feature/
│   └── ime/                  # InputMethodService, Compose keyboard canvas, JNI bindings
│       └── src/main/res/     # IME strings, subtype icons, drawables
├── native/
│   └── borno-engine/         # Rust core: spatial model, trie dictionaries, transliteration
├── docs/
│   └── brand/                # Brand SVGs, palette, brand sheet, README hero assets
├── store/                    # 512 icon, feature graphic, release banner
├── .github/workflows/
│   ├── ci.yml                # Kotlin + Rust tests on push/PR
│   ├── debug-apk.yml         # Debug APK artifact build
│   └── release.yml           # Signed release build on v* tags (v1 + v2 signing enforced)
├── CHANGELOG.md
├── FORK.md
├── CLAUDE.md
└── README.md
```

---

## Release & Signing Policy

- **CI** (`ci.yml`) runs Kotlin unit tests and Rust tests on every push/PR.
- **Release** (`release.yml`) triggers on `v*` tags:
  - Decodes `KEYSTORE_B64` into a temporary keystore.
  - Fails if any signing secret is missing (no silent fallback).
  - Builds release APK with **v1 + v2 signing enabled**.
  - Verifies certificate subject and SHA-256 fingerprint before publishing.
  - Uploads signed APK(s) and creates the GitHub Release.
- Upstream CLA workflow is disabled (`.github/workflows/cla.yml.disabled`); contributions are governed by GPL-3.0.

---

## Privacy & Permissions

NBoard Plus is designed to work without an account and without phoning home.

- **No telemetry or analytics** of any kind.
- **Clipboard protection** — clips matching sensitive patterns (OTP-style digits, Luhn-valid card numbers, password-like tokens) are not suggested or stored.
- **Per-app privacy** — sensitive-app profiles prevent learning/clipboard capture when typing in protected packages.
- **Translation** — on-device or online translation is **opt-in only**; no text leaves the device unless explicitly enabled.
- **Build verification** — every release can be checked against the published signing fingerprint.

---

## Upstream Sync

NBoard Plus tracks:

- **Parent fork:** [Aapan19/Kiebord](https://github.com/Aapan19/Kiebord) (KieBoard+)
- **Root upstream:** [JayedAhsan/Kiebord](https://github.com/JayedAhsan/Kiebord) (Kiebord)

The sync cadence, manual rebase steps, and backport candidates are documented in [`FORK.md`](FORK.md). A scheduled workflow checks for new upstream commits and opens a tracking issue when changes arrive.

---

## Contributing

Contributions are welcome.

- **License:** GPL-3.0 governs all contributions to this fork. **No CLA is required.**
- **Before opening a PR:**
  1. Keep diffs minimal and scoped; one logical change per commit.
  2. Run `./gradlew testDebugUnitTest` and `cargo test --manifest-path native/borno-engine/Cargo.toml`.
  3. Ensure CI is green.
  4. Do not add telemetry, network calls without explicit opt-in, or new permissions.
- **Bug reports:** open an [Issue](https://github.com/ilimon/NBoard/issues) with device model, Android version, NBoard Plus version, and reproduction steps.

---

## License & Attribution

NBoard Plus is licensed under the **GNU General Public License v3.0 (GPL-3.0)**.

- Original project **Kiebord / BornoTSF** — © **Jayed Ahsan Saad (Codepotro)** — [JayedAhsan/Kiebord](https://github.com/JayedAhsan/Kiebord)
- Parent fork **KieBoard+** — © **Aapan19** — [Aapan19/Kiebord](https://github.com/Aapan19/Kiebord)
- Current fork **NBoard Plus** — © **ilimon** — [ilimon/NBoard](https://github.com/ilimon/NBoard)

All upstream copyright notices, GPL headers, and attribution notices are preserved. See [`LICENSE`](LICENSE) and [`FORK.md`](FORK.md).

---

<div align="center">

**Enjoying NBoard Plus?** ⭐ **[Star on GitHub](https://github.com/ilimon/NBoard)**

<sub>Built with Kotlin, Jetpack Compose, and Rust. Bangla-first. Open source. No telemetry.</sub>

</div>
