# Changelog

All notable changes to this project are documented here. Format follows
[Keep a Changelog](https://keepachangelog.com/); versions follow
[SemVer](https://semver.org/).

## [0.2.0] - 2026-12-04

### Changed

- One-shot SIMD hashing now interleaves one scalar chunk with four SIMD chunks
  for inputs just above 5 KiB through 6 KiB and just above 7 KiB through 8 KiB.
  The same size-based schedule is used on ARM64 and x64.
- Refreshed the throughput benchmarks and added 6 KiB and 8 KiB inputs to
  exercise the mixed path.

### Added

- Digest checks at each boundary of the mixed SIMD/scalar path.

## [0.1.1] - 2026-06-08

### Changed

- chore: rename to `as-blake` since `blake-as` was too similar to `blake-js`. Frick low-quality npm packages.

## [0.1.0] - 2026-06-08

First release. Portable, SIMD-accelerated BLAKE3 for AssemblyScript.

### Added
- BLAKE3 hashing: friendly `hash(ArrayBuffer)`, the allocation-free `hashUnsafe`
  (raw pointers), plus `hashKeyed`, `deriveKey`, and a streaming `Hasher`.
- Two compression paths - **SWAR** (8×u64 message loads) and **SIMD** (degree-4 above 4 KiB plus a degree-2 kernel for the 2–4 KiB band, via 128-bit Wasm SIMD).
- `hash` dispatches to SIMD or SWAR **at compile time** from the
  `ASC_FEATURE_SIMD` flag; a no-SIMD build dead-code-eliminates the v128 kernel
  (zero `v128` opcodes, ~10 KB). `hashSWAR` remains importable
  directly.
- Namespaced family root `assembly/index.ts` exposing the `blake3` namespace;
  sibling BLAKE2 namespaces are planned.
- Cross-runtime benchmarks (V8, WAVM, wazero) and a chart pipeline
  (`scripts/charts/blake3.mjs`). SIMD degree-4 reaches ~2.95 GB/s on WAVM.
- Correctness: official BLAKE3 test vectors in-wasm, plus cross-validation of
  the SWAR and SIMD paths against `@noble/hashes`.

[0.2.0]: https://github.com/JairusSW/blake-as/compare/8fe38da...cb45b1d
[0.1.0]: https://github.com/JairusSW/as-blake/releases/tag/v0.1.0
