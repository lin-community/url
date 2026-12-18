# url

Pure-Lin RFC 3986 URL, query string, percent-encoding, and `application/x-www-form-urlencoded` parser and builder for the [Lin](https://github.com/mogud/lin) programming language.

## Features

- **RFC 3986 URL parsing & serialization**: schemes, `username:password@` userinfo, IPv4/domain/IPv6 (`[::1]:8080`) authorities, ports, paths, queries, fragments, opaque URIs (`mailto:`), and control-character injection checks.
- **Query & Form (`Values`)**: multi-value `ParseQuery` and `ParseForm` (`application/x-www-form-urlencoded`) with deterministic key-sorted `Encode()`.
- **Percent-encoding**: `QueryEscape` / `QueryUnescape` (`+` as space) and `PathEscape` / `PathUnescape`.
- **Path & Reference resolution**: RFC 3986 §5.2 `Resolve`, §5.2.4 `CleanPath`, `JoinPath`, and `RequestUri` for `std.http`.

## Installation

```toml
[dependencies]
"lin-community/url" = "0.1.0"
```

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
