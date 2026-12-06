# Bun Runtime Patch

A consolidated patch for [Bun](https://github.com/oven-sh/bun) **1.4.5**, based on upstream commit `a7733435cf40429e3b35c36072769df2052b80f1`.

## Purpose

This patch combines two focused sets of changes:

- **TC39 decorators and HMR:** makes the decorator helpers available through the synthetic `bun:wrap` module in client-side and server-side Hot Module Replacement (HMR).
- **Android / Termux compatibility:** addresses path handling in shared storage, opening URLs, and package-binary installation behavior, including symlink protection.

It also includes regression tests covering the affected decorator, HMR, path-handling, and package-installation behavior.

The patch is intended for the specified Bun 1.4.5 source revision.
