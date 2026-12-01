# Current release

- Status — Local package verified.
- Package — KingdomCharters 0.1.5
- Game — Super Fantasy Kingdom 0.8.071
- ZIP filename — KingdomCharters-0.1.5.zip
- ZIP SHA-256 — 9a79ceb7bef950feca3e7340c85720f0334c1fc8b31cc04de4068f9cef0b0714
- DLL SHA-256 — d89e2016f2b38a132e9f0afd5082a41dac45e1e40b25eacefe2d87c6ec0e2869
- Verified on — 2026-12-01
- Evidence scope — Installed game checks, package verification and managed-code equivalence with the live-tested candidate.

## Build and package inputs

- [Build project](../../KingdomCharters.csproj), [package recipe](../../package.py), [manifest](../../thunderstore/manifest.json), [player guide](../../thunderstore/README.md), and [icon](../../thunderstore/icon.png).
- Source revision e0c5613f37fb4b82d90437190603f9cd4eb3f7b2. The package was built from an isolated clean revision against Steam build 27039786 and the BepInEx 5 loader.

## Verification

- Checked manifest, plugin name and version, archive member inventory, icon, README and license bytes.
- Compared the release DLL with the candidate. Managed signatures, method bodies, exception handlers, dependency references, and embedded resources matched after allowing for version metadata.
- The prior-version DLL loaded in the combined Human and Undead gameplay and Continue checks.
