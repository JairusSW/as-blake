<h1 align="center"><pre>╔═╗╔═╗  ╔╗ ╦  ╔═╗ ╗╔╗╔═╗
╠═╣╚═╗══╠╩╗║  ╠═╣ ╠╣ ╠═ 
╩ ╩╚═╝  ╚═╝╚═╝╩ ╩ ╝╚╝╚═╝</pre></h1>

Portable BLAKE3 for AssemblyScript, with a 128-bit Wasm SIMD fast path for large inputs and a compact SWAR fallback for non-SIMD builds.

`as-blake` exposes BLAKE-family one-shot hashing, raw pointer hashing, keyed hashing, key derivation, and incremental streaming. When compiled with `--enable simd`, large messages use degree-4 SIMD: four BLAKE3 chunks are compressed in parallel inside one `v128`.

<details>
<summary>Table of Contents</summary>

- [Install](#install)
- [Usage](#usage)
- [API](#api)
- [Performance](#performance)
- [Development](#development)
- [License](#license)
- [Contact](#contact)

</details>

## Install

```bash
npm install as-blake
```

Compile with SIMD for the fast path:

```bash
asc assembly/index.ts --enable simd --enable bulk-memory
```

Compile without SIMD for a SWAR-only binary:

```bash
asc assembly/index.ts --enable bulk-memory
```

The package `asconfig.json` enables SIMD and bulk memory by default.

## Usage

```ts
import { blake3 } from "as-blake";

const digest = blake3.hash(data); // ArrayBuffer -> 32-byte ArrayBuffer
```

For hot paths, write into a caller-owned output buffer:

```ts
import { blake3 } from "as-blake";

blake3.hashUnsafe(inPtr, inLen, outPtr); // writes 32 bytes at outPtr
```

Incremental hashing uses `Hasher`:

```ts
import { blake3 } from "as-blake";

const h = new blake3.Hasher();
h.update(ptr0, len0);
h.update(ptr1, len1);
h.finalize(outPtr);
```

## API

```ts
hash(data: ArrayBuffer): ArrayBuffer;
hashUnsafe(inPtr: usize, inLen: usize, outPtr: usize): void;
hashSWAR(inPtr: usize, inLen: usize, outPtr: usize): void;
hashKeyed(keyPtr: usize, inPtr: usize, inLen: usize, outPtr: usize): void;
deriveKey(
  contextPtr: usize,
  contextLen: usize,
  materialPtr: usize,
  materialLen: usize,
  outPtr: usize,
): void;

class Hasher {
  static create(): Hasher;
  static createKeyed(keyPtr: usize): Hasher;
  static createDeriveKey(contextPtr: usize, contextLen: usize): Hasher;
  update(ptr: usize, len: usize): void;
  finalize(outPtr: usize): void;
}
```

Notes:

- `hash` allocates and returns a 32-byte digest.
- `hashUnsafe`, `hashKeyed`, and `deriveKey` write a 32-byte digest to `outPtr`.
- `hashKeyed` expects a 32-byte key at `keyPtr`.
- `hashSWAR` forces the non-SIMD path even in a SIMD build.
- One-shot scratch-backed functions are not reentrant. Use `Hasher` for independent concurrent instances.
- Inputs are raw `(ptr, len)` pairs into little-endian Wasm memory.

## Performance

One-shot throughput in MiB/s for as-blake 0.2.0. Each cell shows SWAR → SIMD.
Both hosts ran byte-identical Wasm modules. V8 ran through d8 with optimizing
compilation, and the V8 versions and background workloads differed by host.

| Host | Runtime | 6 KiB | 8 KiB | 1 MiB |
| --- | --- | ---: | ---: | ---: |
| M4 Max | V8 | 1,064 → 1,782 | 1,074 → 1,497 | 1,060 → 1,864 |
| M4 Max | WAVM | 1,198 → 2,205 | 1,214 → 1,748 | 1,204 → 2,039 |
| M4 Max | wazero | 981 → 1,368 | 978 → 1,102 | 978 → 1,369 |
| Ryzen 7 7800X3D | V8 | 848 → 1,460 | 847 → 1,348 | 840 → 2,028 |
| Ryzen 7 7800X3D | WAVM | 962 → 1,890 | 961 → 1,832 | 948 → 2,987 |
| Ryzen 7 7800X3D | wazero | 895 → 1,153 | 895 → 1,002 | 888 → 1,369 |

The SIMD path uses four-wide batches above 4 KiB and a two-chunk kernel for the
tail. One-shot inputs in the ranges (5 KiB, 6 KiB] and (7 KiB, 8 KiB] compress
one scalar chunk alongside four SIMD chunks, saving a scalar pass in the tail.
This size-based schedule is the default on both ARM64 and x64. Inputs up to
2 KiB use the scalar stream.

[Full results and toolchain versions](./docs/benchmarks/v0.2.0/results.json) ·
[M4 Max charts](./docs/benchmarks/v0.2.0/m4-max/) ·
[Ryzen charts](./docs/benchmarks/v0.2.0/ryzen-7800x3d/)

<p align="center">
<img src="https://raw.githubusercontent.com/JairusSW/blake-as/refs/heads/main/docs/benchmarks/v0.2.0/ryzen-7800x3d/blake3-wavm.png" alt="BLAKE3 SWAR and SIMD throughput in WAVM on Ryzen 7 7800X3D">
</p>

## Development

```bash
npm install
npm test
npm run verify
```

Run benchmarks:

```bash
npm run bench -- blake3-swar
npm run bench -- blake3-simd
npm run bench:summary
```

Optional runtime-specific benchmarks:

```bash
npm run bench -- --wavm blake3-simd
npm run bench -- --wazero blake3-simd
```

## License

This project is distributed under an open source license. Work on this project is done by passion, but if you want to support it financially, you can do so by making a donation to the project's [GitHub Sponsors](https://github.com/sponsors/JairusSW) page.

You can view the full license using the following link: [License](./LICENSE)

## Contact

Please send all issues to [GitHub Issues](https://github.com/JairusSW/json-as/issues) and to converse, please send me an email at [me@jairus.dev](mailto:me@jairus.dev)

- **Email:** Send me inquiries, questions, or requests at [me@jairus.dev](mailto:me@jairus.dev)
- **GitHub:** Visit the official GitHub repository [Here](https://github.com/JairusSW/json-as)
- **Website:** Visit my official website at [jairus.dev](https://jairus.dev/)
- **Discord:** Contact me at [My Discord](https://discord.com/users/600700584038760448) or on the [AssemblyScript Discord Server](https://discord.gg/assemblyscript/)
