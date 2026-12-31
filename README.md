<!-- SPDX-License-Identifier: GPL-3.0-or-later -->
# Image-PNG

This InfiltratorOS starter demonstrates the **Image v1** ABI for a future PNG provider. It exports `infiltratr_image_provider_v1` from `build/sample-image-png.so`. The calling program selects the provider and supplies the input bytes.

**Sample only.** Real PNG files are unsupported. This module advertises no filename extensions and has no install target.

## Try the sample

Run `make check` on Linux with GNU Make, binutils, coreutils, a C11 compiler and a C++20 compiler. The module has no runtime library dependencies. The C test program loads it and checks the returned function table.

The sample record consists of the ASCII string `sample-image-png`, one line feed and two data bytes. The bytes give the grey levels of two neighbouring pixels. The test uses bytes `20 e0` in hexadecimal. Opening a ninth simultaneous reader returns `INFILTRATR_FILE_LIMIT`. Closing a reader frees its slot. Unimplemented optional functions are null.

## Format work

Validate PNG chunks and render the image with its alpha channel. Keep the sample identity until real files, invalid inputs and resource limits have been tested. Run `make clean` to remove the build outputs.

The [published ABI](https://github.com/Infiltrator-Projects/Libraries/blob/6c8afb0a16d3aa74ee05d486f06afc63dd8b8ecf/docs/Provider-ABIs-v1.md) and headers come from Libraries 1.19.99. `make check` verifies the bundled headers against `CONTRACT.sha256` and audits the module's imports and exports.

Licensed under [GPL-3.0-or-later](LICENSE).
