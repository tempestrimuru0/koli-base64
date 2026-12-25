# koli-base64


Base64 (RFC 4648) for any bytes held in a `str`, the counterpart of the Rust crate `base64`.

| Signature | Meaning |
|---|---|
| `encode(s: str) -> str` | standard alphabet, padded |
| `decode(s: str) -> str!` | standard alphabet, padding required |
| `encode_url(s: str) -> str` | alphabet with `-` and `_`, no padding |
| `decode_url(s: str) -> str!` | alphabet with `-` and `_`, no padding accepted |

Decoding is strict. Errors are `invalid length N`, `invalid padding at byte I`, `invalid character at byte I` (white space included) and `non-zero trailing bits at byte I`. Positions start at 0.

## Example

```koli
use base64

fn main() {
    print(base64.encode("hello?>"))
    print(base64.encode_url("hello?>"))
    let text = base64.decode("aGVsbG8/Pg==") else err {
        print(err)
        return
    }
    print(text)
    base64.decode("aGVsbG8") else err {
        print(err)
    }
}
```

```output
aGVsbG8/Pg==
aGVsbG8_Pg
hello?>
invalid length 7
```

## Use it

This library is part of [koli](https://github.com/tempestrimuru0/koli) 0.2 and later: write `use base64` at the top of the file. There is nothing to download.

To change it for your project, copy `base64.koli` next to your program and write `use "base64.koli"`.

This file is written in koli alone. The version included in koli 0.2.2 gives the same results and is faster.

## Test

`koli run tests/base64.koli` must print the text of `tests/base64.out`.

## License

[MIT](LICENSE)
