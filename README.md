<!-- SPDX-License-Identifier: GPL-3.0-or-later -->
# Image-PNG

Standalone PNG decoder for the InfiltratorOS [Image v1 ABI](https://github.com/Infiltrator-Projects/Libraries/blob/6c8afb0a16d3aa74ee05d486f06afc63dd8b8ecf/docs/Provider-ABIs-v1.md). The module implements the decoder directly in C++20. It has no external library imports and uses the amd64 Linux kernel's anonymous memory mappings for storage.

## Try it

Install either [release package](https://github.com/Infiltrator-Projects/Image-PNG/releases/latest), then open [coast.png](tests/coast.png) or another PNG file with [Image Viewer](https://github.com/Infiltrator-Projects/Image-Viewer/releases/latest).

```sh
/Programs/image-viewer tests/coast.png
```

## Decoding

The decoder validates the PNG signature, chunk sequence, CRCs, zlib header and Adler-32 checksum. Its own DEFLATE decoder supports stored, fixed and dynamic blocks. The decoder reconstructs all five row filters and the seven Adam7 passes. It handles greyscale, indexed, RGB, grey with alpha and RGBA images, including the valid 1, 2, 4, 8 and 16-bit encodings and tRNS transparency.

The destination uses eight bits per channel. Higher precision values are rounded to the nearest 8-bit value. The default image of an animated PNG is displayed as a still. ICC profiles and gamma correction are outside this implementation.

The provider probes the file contents and supplies the required open, render and close operations. Output uses straight-alpha `0xAARRGGBB` pixels. Up to eight readers can be open at once. Inputs are limited to 128 MB and 67,108,864 pixels, with additional bounds on temporary storage.

## Saving

Writes 8-bit RGBA images with the Paeth filter, a compressed DEFLATE stream, per-chunk CRC and Adler-32. Alpha is preserved. The existing Image v1 `write` function accepts straight ARGB pixels and a caller-owned sink. A new encoding contains pixels only. File metadata is not copied. A caller must discard partial output on error or cancellation. Run `make check` to exercise encoding and readback.

## Packaging and verification

The package `infiltrator-image-png` upgrades the existing module in place at `/System/Resources/DataTypes/Images/sample-image-png.so`. The filename and provider ID remain stable for compatibility with InfiltratorOS 1.0.178. The display name is now PNG.

- `make check` builds the module and its C test host. It checks the pinned ABI headers, the single public entry point, zero imports, absence of linked libraries, valid pixels, cancellation, truncation and resource bounds.
- `make release` builds a portable amd64 Debian package and a native installer from a clean committed checkout. The native installer fetches the pinned commit and compiles it for the local CPU.
- `make check-package` tests both packages, upgrade and removal using a temporary package database. Building requires a C11 and C++20 toolchain, Make, binutils, coreutils, Git, Bash and dpkg. No codec development packages are required.

The checks cover an interlaced RGBA landscape, a 2-bit palette with transparency and an invalid chunk checksum. GitHub Actions installs both builds on a disposable host and checks the displayed colours in the actual Image Viewer window. The GUI test tools are only used by CI. Screenshots are retained in the workflow's `viewer-windows` artifact.

Licensed under [GPL-3.0-or-later](LICENSE).
