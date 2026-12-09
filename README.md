# Bun Runtime Patch

A consolidated patch for [Bun](https://github.com/oven-sh/bun) **1.4.5**, based on upstream commit `a7733435cf40429e3b35c36072769df2052b80f1`.

## Purpose

This patch combines two focused sets of changes:

- **TC39 decorators and HMR:** makes the decorator helpers available through the synthetic `bun:wrap` module in client-side and server-side Hot Module Replacement (HMR).
- **Android / Termux compatibility:** addresses path handling in shared storage, opening URLs, and package-binary installation behavior, including symlink protection.

It also includes regression tests covering the affected decorator, HMR, path-handling, and package-installation behavior.

The patch is intended for the specified Bun 1.4.5 source revision.

## Apply the patch

The patch must be applied to the exact upstream Bun commit listed above. Applying it to another Bun version or commit is not supported without updating and validating the patch.

Requirements: Git, curl, and the tools needed to build Bun for your target platform.

```sh
git clone https://github.com/oven-sh/bun.git bun-source
cd bun-source
git checkout --detach a7733435cf40429e3b35c36072769df2052b80f1

curl -fL \
  https://raw.githubusercontent.com/TiedWithType/bun-tc39-decorators/main/patches/bun-combined.patch \
  -o bun-combined.patch

git apply --check bun-combined.patch
git apply bun-combined.patch
git diff --check
```

If `git apply --check` reports a conflict, stop: do not force the patch onto a different source revision.

## Build an Android ARM64 / Termux binary

The repository currently provides an automated, verified build workflow for **Android ARM64 (Termux)**. It uses the Android NDK r27c, Java 17, LLVM 23, Rust, and Bun 1.4.5 as the bootstrap runtime. The workflow installs/configures these dependencies, applies the patch, builds the executable, and verifies that the output is an AArch64 Android ELF binary.

To reproduce the build manually, first apply the patch as described above, then install and configure the same build dependencies used by [the release workflow](.github/workflows/build-release.yml). From the root of the checked-out Bun source tree, run:

```sh
bun scripts/build.ts --profile=android-release
```

The build script writes its output under the Bun `build/` directory. Locate the executable and verify it before installing it:

```sh
find build -type f -name bun -perm -111 -print
file build/*/bun
```

The exact output subdirectory can vary with the build configuration. Use the executable produced by your build; do not assume a fixed path. On the release workflow, the resulting binary is checked for the AArch64 ELF architecture and Android dynamic linker before it is published.

For a reproducible build with the complete dependency setup and verification steps, use the GitHub Actions workflow:

1. Open the repository's **Actions** tab.
2. Select **Build and publish Bun 1.4.5 — Termux ARM64**.
3. Choose **Run workflow** on the `main` branch.
4. When it finishes successfully, download the `bun-v1.4.5-termux-aarch64` artifact or use the assets attached to the [Termux ARM64 release](https://github.com/TiedWithType/bun-tc39-decorators/releases/tag/bun-v1.4.5-termux).

The release contains the `bun` executable, its SHA-256 checksum (`bun-android-arm64.sha256`), and `build-info.txt` with build provenance.

## Build a Windows x64 binary

The repository also provides an automated native build for **Windows x64 (MSVC)**. It builds on a Windows GitHub Actions runner from the same pinned Bun 1.4.5 source commit, applies the combined patch, and runs the resulting executable's version check.

The workflow uses the upstream Windows build profile and MSVC toolchain. The resulting `bun.exe`, SHA-256 checksum (`bun-windows-x64.sha256`), and `build-info.txt` are uploaded as a GitHub Actions artifact and attached to the Windows x64 release.

To start a build manually:

1. Open the repository's **Actions** tab.
2. Select **Build Bun 1.4.5 — Windows x64**.
3. Choose **Run workflow** on the `main` branch.
4. Download the `bun-v1.4.5-windows-x64` artifact after the job succeeds.

The workflow also runs automatically when the patch or its build workflow changes on `main`.

## Other platforms

The patch is source-level; it does not bundle platform SDKs or cross-compilation toolchains. A successful patch-validation job only confirms that the patch applies cleanly—it does **not** mean that binaries for every platform have been built.

## Validation

The repository's **Patch validation** workflow checks that the patch applies cleanly to the pinned Bun source on its configured Linux, Windows, and macOS validation jobs. This is separate from compiling and testing a runtime binary on each platform.
