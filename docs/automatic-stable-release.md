# Automatic stable Bun release pipeline

The workflow \`.github/workflows/automatic-stable-release.yml\` checks the latest **stable** release from \`oven-sh/bun\` every day and can also be started manually.

## Pipeline

1. Reads the latest non-draft, non-prerelease GitHub Release from \`oven-sh/bun\`.
2. Checks out the exact upstream tag.
3. Applies the selected patch file with \`git apply --check\` before applying it.
4. Runs the TC39 HMR and Termux regression tests.
5. Builds six native targets:
   - Android ARM64 / Termux
   - Linux x64
   - Linux ARM64
   - Windows x64
   - macOS ARM64
   - macOS x64
6. Publishes binaries, SHA-256 files and a build manifest as \`bun-v<VERSION>-patched\` in this repository.

The workflow runs daily at 06:17 UTC. It skips a version if its patched release already exists. Use **Actions → Automatic stable Bun patched releases → Run workflow** and set \`force_rebuild=true\` to rebuild and replace an existing release.

## Patch maintenance is intentionally fail-closed

This workflow does **not** invent or silently rewrite patches when upstream Bun changes. It tries the configured patch against the new upstream source. If the patch does not apply, a test fails, or a build fails:

- the release job does not run;
- no partially patched binary is published;
- an issue is opened (or an existing open issue for that Bun version is updated).

A maintainer must port the intended source changes to the new Bun version, update the patch file and regression tests, then rerun the workflow. This is deliberate: blindly adapting source patches can change semantics or produce a binary that builds but no longer fixes the original defect.

## Current patch input

The default patch is \`patches/bun-1.4.5-termux-combined.patch\`, the current combined patch set in this repository. When porting the patch to a newer upstream version, update that patch file (or choose another existing patch file through the manual workflow input).

The Android job follows the existing repository build configuration: Android NDK r27c, Android API 28 target, and Bun's \`--abi=android\` build mode.

## Important verification boundary

A green workflow means the source patch applied, the configured regression tests passed, and the requested binaries compiled. It does **not** prove that every binary was exercised on physical hardware or every supported OS configuration. In particular, the Android/Termux binary still benefits from a real-device smoke test before being recommended for general use.
