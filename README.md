# toml.sdr

Pure-Sidra TOML v1.0.0 parser, zero-copy 8-byte flat-tape `TomlDoc`, canonical serializer, and comment-preserving `patch`, built on [`parsec`](https://github.com/sidra-lang/parsec.sdr) and `std.codec`.

- **100% Official BurntSushi `toml-test` v2.2.0 (`-toml=1.0`) Compliant**: `205/205` valid + `474/474` invalid = **`679/679` (100.0%)** gated in CI.
- **Zero-Copy High-Throughput `TomlDoc` (`toml.doc`)**: Pure functional zero-`Cell`, zero-`while`, zero-`unsafe` 8-byte flat-tape DOM (`std.vec.Vec`), Z3-verified bit-packing & SWAR/SIMD scanners (`sidra verify`), L1 `QueryOut` / `ChildVisit` effects, and O(1) indexed `[[array.of.tables]]` queries.
- **Full `std.codec` + Comment-Preserving `patch`**: `parse`, `decodeString`, `stringify`, `toToml`, and `patch`.

## Installation

Add `toml` to your `sidra.toml`:

```toml
[deps]
toml = { git = "github.com/sidra-lang/toml.sdr", version = "0.3.0" }
```

## Quick Example (`TomlDoc` Zero-Copy API)

```sidra
use sys.fs.mmapBytes
use std.eff.{Fail, runFail, failFromResult}
use toml.{parseDoc, getPathStr, getPathInt}

def loadPort(path: String): Int / Fail String = {
    let raw = failFromResult(mmapBytes(path));
    let doc = parseDoc(raw);
    getPathInt(doc, "services.0.port")
}
```

## Verification

```sh
MACOSX_DEPLOYMENT_TARGET=14.0 sidra fmt --check
MACOSX_DEPLOYMENT_TARGET=14.0 sidra check
MACOSX_DEPLOYMENT_TARGET=14.0 sidra verify
MACOSX_DEPLOYMENT_TARGET=14.0 sidra doc toml
MACOSX_DEPLOYMENT_TARGET=14.0 sidra test
```
