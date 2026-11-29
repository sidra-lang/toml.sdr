# toml.gsa

Pure-Geisha TOML v1.0 parser, canonical serializer, and comment-preserving `patch`, built on [`parsec`](https://github.com/geisha-lang/parsec.gsa) and `std.codec`.

## Installation

Add `toml` to your `geisha.toml`:

```toml
[deps]
toml = { git = "github.com/geisha-lang/toml.gsa", version = "0.1.0" }
```

## Quick Example

```geisha
use std.result.{Result, Ok, Err}
use std.codec.{Value, VObj, VStr}
use toml.{parse, stringify, patch, decodeString}

def main(): Void = {
    let raw = "# Config\nname = \"geisha\"\nport = 8080\n";
    match parse(raw) {
        Ok(val) -> printLn(stringify(val)),
        Err(msg) -> printLn(msg),
    }
}
```

## Verification

```sh
MACOSX_DEPLOYMENT_TARGET=14.0 geisha fmt --check
MACOSX_DEPLOYMENT_TARGET=14.0 geisha check
MACOSX_DEPLOYMENT_TARGET=14.0 geisha verify
MACOSX_DEPLOYMENT_TARGET=14.0 geisha doc toml
MACOSX_DEPLOYMENT_TARGET=14.0 geisha test
```
