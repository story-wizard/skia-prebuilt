# skia-prebuilt

Prebuilt static archives of [Skia](https://skia.org) for the Wizard build. Each
release holds one archive per platform. The build downloads the archive and
checks its SHA-256.

## Releases

| Release                  | Skia                                                                                                              | Platforms                 |
| ------------------------ | ----------------------------------------------------------------------------------------------------------------- | ------------------------- |
| `skia-m160-02ef1ed07282` | `chrome/m160` at [`02ef1ed07282`](https://github.com/google/skia/commit/02ef1ed07282ca4fcc0a0651e867b95efa18e963) | macOS arm64, macOS x86_64 |

## Contents of an archive

- `lib/`: Skia with the Ganesh Metal backend, SkParagraph, SkShaper, SkUnicode,
  skcms, and the HarfBuzz and ICU copies that Skia pins.
- `include/`: the public headers.
- `licenses/`: the license of each component.
- `BUILD_CONFIGURATION.txt`: the Skia revision and the GN arguments.

No source is changed. The archives are built from the upstream revision with the
GN arguments in `BUILD_CONFIGURATION.txt`.

## Licenses

Skia and skcms use the BSD 3-Clause license. HarfBuzz uses the MIT license. ICU
uses the Unicode License v3. The full texts are in [`licenses/`](licenses) and
in each archive.
