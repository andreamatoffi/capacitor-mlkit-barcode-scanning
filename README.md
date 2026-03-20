# @capacitor-mlkit/barcode-scanning fork

This repository contains a standalone fork of `@capacitor-mlkit/barcode-scanning`, extracted from the upstream `capacitor-mlkit` monorepo at version `7.5.0`.

It exists so the project can keep using the `7.5.0` plugin line while applying repository-specific fixes and installing the package directly from GitHub.

## Current baseline

- Upstream package: `@capacitor-mlkit/barcode-scanning`
- Upstream version used as base: `7.5.0`
- Repository type: standalone package repo
- Package name: `@capacitor-mlkit/barcode-scanning`

## Why this repo exists

The upstream source is maintained in a monorepo. Installing only the `barcode-scanning` package from that monorepo through a simple GitHub dependency is inconvenient, because the repository root is not the package itself.

This repository keeps only the `barcode-scanning` package at the root, so it can be versioned, patched, and consumed directly as a Git dependency.

## Repository layout

The root of this repository is the plugin package itself.

Important files and folders:

- `package.json`: package metadata, scripts, dependency entry point
- `src/`: TypeScript source
- `android/`: Android plugin implementation
- `ios/`: iOS plugin implementation
- `CapacitorMlkitBarcodeScanning.podspec`: CocoaPods definition

## Installation in the app

Example:

```bash
npm install github:andreamatoffi/capacitor-mlkit-barcode-scanning#main
npx cap sync
```

For reproducible builds, prefer pinning a specific commit instead of a moving branch:

```bash
npm install github:andreamatoffi/capacitor-mlkit-barcode-scanning#<commit-sha>
npx cap sync
```

## Development workflow

Install dependencies:

```bash
npm install
```

Build the package:

```bash
npm run build
```

Useful commands:

```bash
npm run verify
npm run verify:android
npm run verify:ios
npm run verify:web
```

The `prepare` script runs `npm run build`, so installing this package from GitHub also generates `dist/` automatically.

## Updating from upstream

When a newer upstream version is needed, the expected process is:

1. Take the upstream `@capacitor-mlkit/barcode-scanning` package from the target version.
2. Compare it against this repository.
3. Reapply or port any local changes that still matter.
4. Update the package version if needed.
5. Validate the plugin in the app and run `npx cap sync`.

If the upstream project eventually provides a better distribution path for this package, this repository can be retired in favor of that source.

## Notes

- This repository is intentionally not the full `capacitor-mlkit` monorepo.
- The goal is to keep the package easy to inspect, patch, and consume from GitHub.
- The initial import in this repository was created from upstream `7.5.0`.
