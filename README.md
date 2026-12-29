# url

English | [简体中文](README.zh-CN.md)

Pure-Lin RFC 3986 URL, query string, percent-encoding, and `application/x-www-form-urlencoded` parser and builder for the [Lin](https://github.com/linlang-dev/lin) programming language.

## Features

- **RFC 3986 URL parsing & serialization**: single-pass `@NoGC` structural parser (`Parse`) with strict IPv6/port (`0..65535`)/userinfo/CRLF/SSRF-safe host extraction (`SafeHost`, `SafePublicHost`, `IsPrivateOrLoopbackHost`), plus single-allocation stack formatting (`ToString`) and zero-alloc `Url.AppendTo(dst)`.
- **Query & Form (`Values`)**: multi-value batched `ParseQuery` / `ParseQueryInto` and `ParseForm` / `ParseFormInto` (`application/x-www-form-urlencoded`) with deterministic key-sorted `Encode()` and `EncodeInto(dst)`.
- **Percent-encoding**: SIMD-accelerated `QueryEscape` / `QueryEscapeInto` / `QueryUnescape` / `QueryUnescapeInto` (`+` as space) and `PathEscape` / `PathEscapeInto` / `PathUnescape` / `PathUnescapeInto` using 256-entry `.rodata` classification & hex LUTs with zero-alloc safe fast paths.
- **Path & Reference resolution**: RFC 3986 §5.2 `Resolve`, §5.2.4 `CleanPath` / `CleanPathInto` (single-alloc stack fast path + zero-alloc clean path), `JoinPath`, and `RequestUri` for `std.http`.
- **Typed structured errors**: fallible APIs (`Parse`, `Query`, `ParseQuery`, `ParseQueryInto`, `ParseForm`, `ParseFormInto`, `QueryUnescape`, `QueryUnescapeInto`, `PathUnescape`, `PathUnescapeInto`) return `! UrlError` with `UrlErrorKind` (`InvalidInput`, `InvalidScheme`, `InvalidHost`, `InvalidPort`, `InvalidEncoding`, `InvalidPath`).

## Benchmarks

Apple Silicon (`aarch64-macos`), `Lin 0.22.0-rc.1` (`--opt speed`), mixed 8-URL suite & query/path/percent codecs:

| Workload | `url 0.2.2` | `url 0.2.3` | Speedup | Python `3.15` `urllib.parse` | Go `1.27.5` `net/url` |
| --- | ---: | ---: | ---: | ---: | ---: |
| `Parse` (8 mixed URLs, per URL) | 683.0 ns | **335.4 ns** | **2.04×** | 938.0 ns | 136.9 ns |
| `Parse + ToString` (per URL) | 1,194.3 ns | **630.0 ns** | **1.90×** | 1,316.2 ns | 192.7 ns |
| `Values.Encode` (8 pairs) | 2,274.0 ns | **1,445.1 ns** | **1.57×** | 3,895.0 ns | 271.8 ns |
| `QueryEscape` (plain 51 B) | 75.5 ns | **21.7 ns** (`0 allocs`) | **3.48×** | 273.3 ns | 14.1 ns |
| `QueryUnescape` (mixed UTF-8) | 418.4 ns | **195.0 ns** (`Into 173.5 ns`) | **2.15×** | 1,984.6 ns | 126.1 ns |
| `CleanPath` (dirty dot-segments) | 722.8 ns | **209.7 ns** (`Into 149.6 ns`) | **3.45×** *(4.83× Into)* | 73.1 ns | 63.8 ns |

## Installation

```toml
[dependencies]
"lin-community/url" = "0.2.3"
```

Requires Lin `>=0.22.0-rc.1`.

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
