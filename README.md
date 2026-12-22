# Bun Runtime Patch

A consolidated patch for [Bun](https://github.com/oven-sh/bun) **1.5.1**, based on upstream commit `a2b8390d0219f0ac2aa111c22765b26c12ada62a`.

## Purpose

This patch combines two focused sets of changes:

- **TC39 decorators and HMR:** makes the decorator helpers available through the synthetic `bun:wrap` module in client-side and server-side Hot Module Replacement (HMR).
- **Android / Termux compatibility:** addresses path handling in shared storage, opening URLs, and package-binary installation behavior, including symlink protection.

- **`bun upgrade` from this repository:** installs the newest release published here for the current platform (Android ARM64, Linux x64 glibc, macOS x64, Windows x64), checked against the asset's SHA-256 digest. Official Bun releases are never installed, and `--canary` / `--profile` are refused. A rebuilt release with the same version is picked up too. `GITHUB_TOKEN` is used if set.

It also includes regression tests covering the affected decorator, HMR, path-handling, and package-installation behavior.

The patch is intended for the specified Bun 1.5.1 source revision.

## Apply the patch

The patch must be applied to the exact upstream Bun commit listed above. Applying it to another Bun version or commit is not supported without updating and validating the patch.

Requirements: Git, curl, and the tools needed to build Bun for your target platform.

```sh
git clone https://github.com/oven-sh/bun.git bun-source
cd bun-source
git checkout --detach a2b8390d0219f0ac2aa111c22765b26c12ada62a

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
bun scripts/build.ts --profile=android-release --trimmable=on
```

`--trimmable=on` is required for `bun build --compile --trim`; without it the build fails with `NoTrimTable`.

The build script writes its output under the Bun `build/` directory. Locate the executable and verify it before installing it:

```sh
find build -type f -name bun -perm -111 -print
file build/*/bun
```

The exact output subdirectory can vary with the build configuration. Use the executable produced by your build; do not assume a fixed path. On the release workflow, the resulting binary is checked for the AArch64 ELF architecture and Android dynamic linker before it is published.

For a reproducible build with the complete dependency setup and verification steps, use the GitHub Actions workflow:

1. Open the repository's **Actions** tab.
2. Select **Build and publish Bun 1.5.1 — all platforms**.
3. Choose **Run workflow** on the `main` branch.
4. When it finishes successfully, download the `bun-build-android-arm64` artifact or use the assets attached to the [arm64 Android release](https://github.com/TiedWithType/bun-tc39-decorators/releases/tag/bun-1.5.1_arm64_android).

The Termux assets are `bun-1.5.1-android-arm64-termux`, its SHA-256 checksum (`.sha256`), and `build-info-android-arm64-termux.txt` with build provenance.

## Build Windows x64, Linux x64 and macOS x64 binaries

The same workflow builds three more x86_64 targets from the pinned Bun 1.5.1 commit with the combined patch applied:

| Target | Runner | Build |
| --- | --- | --- |
| Linux x64 | `ubuntu-24.04` | native, `--profile=release` |
| macOS x64 | `ubuntu-24.04` | cross-compiled, `--profile=release --os=darwin --arch=x64 --ci=on` |
| Windows x64 | `ubuntu-24.04` | cross-compiled, `--profile=windows-x64-release --ci=on` |

Upstream Bun requires clang and rustc to use the same LLVM major version, so every job installs the Rust nightly pinned in the Bun source's `rust-toolchain.toml` together with LLVM 23. LLVM 23.1.x has no Windows installer, so the Windows binary is cross-compiled with clang-cl and an xwin sysroot, and the macOS binary with clang and the macOS SDK (both downloaded by the build script). Each is then verified on a real runner (`windows-2022` / `macos-15-intel`): SHA-256 check and `--version`. Targets are independent: each one is published as its own release right after its own build (and smoke test) succeeds, so a failing target does not block the others.

Releases are tagged `bun-1.5.1_arm64_android`, `bun-1.5.1_x64_linux`, `bun-1.5.1_x64_macos` and `bun-1.5.1_x64_windows`. Each contains the executable (`bun-1.5.1-<target>`), a `.sha256` file and a `build-info-<target>.txt`. Releases are published from `main` only.

The workflow runs automatically when the patch or the workflow changes on `main`, or manually from the **Actions** tab (**Build and publish Bun 1.5.1 — all platforms**).

## Other platforms

The patch is source-level; it does not bundle platform SDKs or cross-compilation toolchains. A successful patch-validation job only confirms that the patch applies cleanly—it does **not** mean that binaries for every platform have been built.

## Validation

The repository's **Patch validation** workflow checks that the patch applies cleanly to the pinned Bun source on its configured Linux, Windows, and macOS validation jobs. This is separate from compiling and testing a runtime binary on each platform.
