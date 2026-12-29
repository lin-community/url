# url

English | [简体中文](README.zh-CN.md)

Pure-Lin RFC 3986 URL, query string, percent-encoding, and `application/x-www-form-urlencoded` parser and builder for the [Lin](https://github.com/linlang-dev/lin) programming language.

## Features

- **RFC 3986 URL parsing & serialization**: schemes, `username:password@` userinfo, IPv4/domain/IPv6 (`[::1]:8080`) authorities, strict numeric ports (whitespace ports such as `: 80` are rejected), paths, queries, fragments, opaque URIs (`mailto:`), and control-character/CRLF injection checks.
- **Query & Form (`Values`)**: multi-value `ParseQuery` and `ParseForm` (`application/x-www-form-urlencoded`) with deterministic key-sorted `Encode()`.
- **Percent-encoding**: `QueryEscape` / `QueryUnescape` (`+` as space) and `PathEscape` / `PathUnescape`; query/form codecs delegate to `std.encoding` over `Slice[U8]` with allocation-free safe fast paths, and hot parsing/formatting paths use native `s[a..b]` slices plus `WithCapacity` preallocation.
- **Path & Reference resolution**: RFC 3986 §5.2 `Resolve`, §5.2.4 `CleanPath` (with zero-alloc fast path), `JoinPath`, and `RequestUri` for `std.http`.
- **Fast pure-Lin internals**: `.rodata` ASCII character class lookup table (LUT) and `@NoGC` classification helpers keep scanning and encoding allocation-free on common inputs.
- **Typed structured errors**: fallible APIs (`Parse`, `Query`, `ParseQuery`, `ParseForm`, `QueryUnescape`, `PathUnescape`) return `! UrlError` with `UrlErrorKind` (`InvalidInput`, `InvalidScheme`, `InvalidHost`, `InvalidPort`, `InvalidEncoding`, `InvalidPath`).

## Installation

```toml
[dependencies]
"lin-community/url" = "0.2.1"
```

Requires Lin `>=0.22.0`.

```bash
lin fetch
```

## Usage

```lin
import url

pub fun Main() -> I64 {
	let base = match url.Parse("https://api.example.com:8443/v1/") {
		.Ok(u) => u
		.Err(_) => return 1
	}
	var q = url.Values.New()
	q.Set("q", "lin lang")
	q.Add("tag", "web")
	q.Add("tag", "wasm")

	let target = base.JoinPath(["search", "packages"]).WithQuery(q)
	Println(target.ToString())
	// https://api.example.com:8443/v1/search/packages?q=lin+lang&tag=web&tag=wasm
	0
}
```

## License

Apache-2.0
