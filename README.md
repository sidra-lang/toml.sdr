# toml.sdr

Pure-Sidra TOML v1.0 parser, canonical serializer, and comment-preserving `patch`, built on [`parsec`](https://github.com/sidra-lang/parsec.sdr) and `std.codec`.

## Installation

Add `toml` to your `sidra.toml`:

```toml
[deps]
toml = { git = "github.com/sidra-lang/toml.sdr", version = "0.1.0" }
```

## Quick Example

```sidra
use std.result.{Result, Ok, Err}
use std.codec.{Value, VObj, VStr}
use toml.{parse, stringify, patch, decodeString}

def main(): Void = {
    let raw = "# Config\nname = \"sidra\"\nport = 8080\n";
    match parse(raw) {
        Ok(val) -> printLn(stringify(val)),
        Err(msg) -> printLn(msg),
    }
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
