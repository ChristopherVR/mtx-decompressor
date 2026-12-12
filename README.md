# mtx-decompressor

[![npm version](https://img.shields.io/npm/v/mtx-decompressor.svg)](https://www.npmjs.com/package/mtx-decompressor)
[![CI](https://github.com/ChristopherVR/mtx-decompressor/actions/workflows/ci.yml/badge.svg)](https://github.com/ChristopherVR/mtx-decompressor/actions/workflows/ci.yml)
[![license](https://img.shields.io/npm/l/mtx-decompressor.svg)](LICENSE)

**mtx-decompressor** extracts **TrueType (`.ttf`)** and **OpenType/CFF (`.otf`)** fonts from Embedded OpenType (`.eot`) files, including those compressed with MicroType Express (MTX). It runs in browsers and Node.js with no runtime dependencies.

[Live demo](https://christophervr.github.io/mtx-decompressor/#live-demo) · [Getting started](https://christophervr.github.io/mtx-decompressor/getting-started) · [API reference](https://christophervr.github.io/mtx-decompressor/api) · [npm](https://www.npmjs.com/package/mtx-decompressor)

[![MTX Decompressor homepage with an illustrated lowercase a and the EOT file drop area](https://raw.githubusercontent.com/ChristopherVR/mtx-decompressor/main/.github/assets/mtx-demo.png)](https://christophervr.github.io/mtx-decompressor/)

## Demo

Drop an `.eot` file into the [live demo](https://christophervr.github.io/mtx-decompressor/#live-demo) or choose one from your device. Try your own preview text, open **Font details** to see the glyph count and compression settings, then download the extracted `.ttf` or `.otf`. **Your file stays in your browser.**

On the [homepage](https://christophervr.github.io/mtx-decompressor/), select the layered **a** to compress and expand it. The animation respects your device’s reduced motion setting.

## Install

```bash
npm install mtx-decompressor
```

## Quick start

Pass the bytes of an entire `.eot` file to `eotToTtf`. The result is a `Uint8Array` you can load with `FontFace` or save to disk.

```typescript
import { eotToTtf } from 'mtx-decompressor';

// In a browser, file is the .eot File selected by the user.
const eotBytes = new Uint8Array(await file.arrayBuffer());
const fontBytes = eotToTtf(eotBytes);
```

`eotToTtf` parses the EOT header, locates the embedded font data, and applies
the container's compression and encryption flags. For fonts with `CFF ` or `CFF2`
outlines, it preserves the `OTTO` signature that rasterisers such as Apple's CoreText expect.

If you already have the MTX blob (or want the metadata), the lower-level API is
still available:

```typescript
import { parseEotMetadata, decompressMtx, decompressEotFont } from 'mtx-decompressor';

// Inspect the container and slice out the font data yourself
const meta = parseEotMetadata(eotBytes);
const fontData = eotBytes.subarray(meta.fontDataOffset, meta.fontDataOffset + meta.fontDataSize);
const ttf = decompressMtx(fontData, { compressed: meta.compressed, encrypted: meta.encrypted });

// Or, with an already-extracted blob and explicit flags:
const ttf2 = decompressEotFont(fontData, /* compressed */ true, /* encrypted */ false);

// XOR-obfuscated data
const decrypted = decompressMtx(encryptedData, { encrypted: true, compressed: true });
```

Errors are thrown as `EotError` with a machine-readable `code` (see
`EotErrorCode`) so corrupt vs. truncated vs. unsupported inputs can be told
apart.

## API

### `eotToTtf(eotBytes, options?)`

Parse a raw EOT container and return the reconstructed sfnt font binary (TrueType, or OpenType/CFF with an `OTTO` signature when the outlines are CFF). Handles
header parsing, font-data extraction, and the container's compression/encryption
flags. Throws `EotError` on a corrupt or truncated container.

Pass `{ onWarn: (message) => console.warn(message) }` to receive diagnostics
for recovered header-version mismatches and other non-fatal diagnostics, or
`onWarning` to receive `{ code, message }` objects (`code` is an `EotErrorCode`
such as `WarnBadVersion`, `WarnNotSfnt`, `WarnMaxpVersion` or `WarnMissingTable`).

Input may be a `Uint8Array`, `ArrayBuffer` or any typed-array view. `options.maxOutputBytes`
(default 128 MiB) caps the reconstructed font size to guard against decompression
bombs; it also bounds the intermediate LZCOMP streams as they are decoded. In browsers, `eotToTtfAsync(blobOrFile)` accepts a `Blob`/`File` directly.

Any failure surfaces as an `EotError` (with the original error as `cause` when the
failure was unexpected). The library uses no Node-only APIs (enforced by a test) and
is exercised on the current Node LTS in CI.

### `inspectEotProtection(eotBytes)`

Inspect protection metadata without decompressing the font. Returns
`encryption` (`'none'` or `'xor-0x50'`), `passwordProtection`
(`'not_supported_by_eot'`), `embeddingPermissions` (the raw `fsType` bits),
and `rootString` (URL restrictions).

EOT specifies fixed-key XOR obfuscation, which `eotToTtf` detects and removes
automatically. It has no password-based encryption mechanism. A password on an
enclosing Office document or archive must be handled before extracting the EOT;
this API cannot detect that password from the extracted font. Embedding permission
bits and URL restrictions are separate from encryption.

### `parseEotMetadata(eotBytes)`

Parse just the EOT header. Returns an `EotMetadata` object: `version`, `flags`,
`compressed`, `encrypted`, `familyName` / `styleName` / `versionName` /
`fullName`, `fontDataOffset`, `fontDataSize`, `permissions`, and more. Includes
libeot's version-retry logic for files whose declared version disagrees with
their layout (`metadata.badVersion` is set rather than throwing). Throws
`EotError` on corrupt input.

### `canLegallyEdit(metadata)`

Given an `EotMetadata`, returns whether the font's `fsType` embedding
permissions allow editing.

### `decompressMtx(fontData, options?)`

Decompress an MTX-compressed font into an sfnt font binary (TrueType, or OpenType/CFF with an `OTTO` signature when the outlines are CFF).

| Parameter            | Type                         | Description                                                                   |
| -------------------- | ---------------------------- | ----------------------------------------------------------------------------- |
| `fontData`           | `Uint8Array`                 | Raw font bytes (MTX-compressed, optionally encrypted)                         |
| `options.encrypted`  | `boolean` (default: `false`) | If `true`, XOR-decrypt with key `0x50` before decompression                   |
| `options.compressed` | `boolean` (default: `true`)  | If `false`, skip decompression and return the (possibly decrypted) data as-is |
| `options.onWarn`     | `(message: string) => void`  | Optional hook called for each non-fatal diagnostic; the font is still produced |
| `options.onWarning`  | `(w: EotWarning) => void`    | Same diagnostics with a machine-readable `code`                                |
| `options.maxOutputBytes` | `number` (default 128 MiB) | Reject fonts that would reconstruct larger than this                         |
| **Returns**          | `Uint8Array`                 | A valid sfnt font binary (.ttf, or .otf for CFF)                                     |

### `decompressEotFont(fontData, compressed, encrypted)`

Convenience wrapper around `decompressMtx` taking explicit boolean parameters; returns an sfnt font binary (TrueType or OpenType/CFF).

### `unpackMtx(data, size, maxOutputBytes?)`

Low-level: unpack an MTX blob into three LZCOMP-decompressed streams. Returns `{ streams: Uint8Array[], sizes: number[] }`.
The optional `maxOutputBytes` caps the combined size of the three streams; it is enforced while decoding, before oversized buffers are allocated.

The exported `SFNTContainer` and `SFNTTable` types describe the reconstructed font tables. `EotError` / `EotErrorCode` provide machine-discriminable error handling.

## How it works

The pipeline: EOT container parsing (little-endian header → font-data offset + flags) → optional XOR decryption → MTX header parsing (splits into three LZCOMP blocks) → LZCOMP decompression (sliding-window LZ with adaptive Huffman coding) → CTF parsing (reconstructs TrueType tables from the three Compact TrueType Font streams) → SFNT assembly (table directory, alignment, checksums).

Reconstruction automatically promotes short `loca` offsets to the long format
when the expanded glyph data exceeds 131,070 bytes, updating `head` accordingly.
The assembled font has a sorted table directory and recalculated checksums.

The decoder reconstructs `hdmx` and `VDMX` metric tables, including their
prediction-error encoding and raw fallback form. Malformed metric data throws
`EotError` instead of silently omitting a table. The legacy `droppedTables` field
is retained in the type for compatibility but is no longer populated.

The metric encodings and XOR behavior are documented in the
[MTX](https://www.w3.org/submissions/MTX/) and
[EOT](https://www.w3.org/submissions/EOT/) specifications.

## Provenance

A TypeScript port of the MTX decompression code from [libeot](https://github.com/umanwizard/libeot) by Brennan Vincent (MPL-2.0). The original C implementation is based on the [MicroType Express specification](http://www.w3.org/Submission/MTX/) submitted to the W3C by Monotype Imaging.

## License

[MPL-2.0](LICENSE). As a TypeScript port of the MPL-2.0-licensed libeot, this library inherits the Mozilla Public License 2.0 — modifications to the licensed files must remain open under the same terms.
