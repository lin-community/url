# url

[English](README.md) | 简体中文

面向 [Lin](https://github.com/linlang-dev/lin) 编程语言的纯 Lin RFC 3986 URL、查询字符串、百分号编码与 `application/x-www-form-urlencoded` 解析器与构建器。

## 功能特性

- **RFC 3986 URL 解析与序列化**：单趟 `@NoGC` 结构扫描解析器（`Parse`），支持严格 IPv6/端口（`0..65535`）/userinfo/CRLF 校验与 SSRF 安全主机提取（`SafeHost`、`SafePublicHost`、`IsPrivateOrLoopbackHost`），并提供单次分配栈缓冲区格式化（`ToString`）与零分配 `Url.AppendTo(dst)`。
- **Query 与 Form（`Values`）**：多值分批解析 `ParseQuery` / `ParseQueryInto` 与 `ParseForm` / `ParseFormInto`（`application/x-www-form-urlencoded`），提供按键确定性排序的 `Encode()` 与 `EncodeInto(dst)`。
- **百分号编码**：基于 256 项 `.rodata` 分类/十六进制查找表与 `core.simd.U8x16` 扫描实现 `QueryEscape` / `QueryEscapeInto` / `QueryUnescape` / `QueryUnescapeInto`（空格编码为 `+`）及 `PathEscape` / `PathEscapeInto` / `PathUnescape` / `PathUnescapeInto`，安全输入零分配直通。
- **路径与引用解析**：实现 RFC 3986 §5.2 `Resolve`、§5.2.4 `CleanPath` / `CleanPathInto`（栈上单次分配快路径 + 零分配复用接口）、`JoinPath` 以及面向 `std.http` 的 `RequestUri`。
- **结构化错误类型**：可失败 API（`Parse`、`Query`、`ParseQuery`、`ParseQueryInto`、`ParseForm`、`ParseFormInto`、`QueryUnescape`、`QueryUnescapeInto`、`PathUnescape`、`PathUnescapeInto`）统一返回 `! UrlError`，包含 `UrlErrorKind`（`InvalidInput`、`InvalidScheme`、`InvalidHost`、`InvalidPort`、`InvalidEncoding`、`InvalidPath`）。

## 性能基准

Apple Silicon（`aarch64-macos`），`Lin 0.22.0-rc.1`（`--opt speed`），8 条混合 URL 语料与查询/路径/百分号编解码基准：

| 场景 | `url 0.2.2` | `url 0.2.3` | 加速比 | Python `3.15` `urllib.parse` | Go `1.27.5` `net/url` |
| --- | ---: | ---: | ---: | ---: | ---: |
| `Parse`（8 条混合 URL，单条均值） | 683.0 ns | **335.4 ns** | **2.04×** | 938.0 ns | 136.9 ns |
| `Parse + ToString`（单条均值） | 1,194.3 ns | **630.0 ns** | **1.90×** | 1,316.2 ns | 192.7 ns |
| `Values.Encode`（8 组键值） | 2,274.0 ns | **1,445.1 ns** | **1.57×** | 3,895.0 ns | 271.8 ns |
| `QueryEscape`（纯安全 51 B） | 75.5 ns | **21.7 ns**（`0 allocs`） | **3.48×** | 273.3 ns | 14.1 ns |
| `QueryUnescape`（混合 UTF-8） | 418.4 ns | **195.0 ns**（`Into 173.5 ns`） | **2.15×** | 1,984.6 ns | 126.1 ns |
| `CleanPath`（含 `.`/`..` 路径） | 722.8 ns | **209.7 ns**（`Into 149.6 ns`） | **3.45×** *（Into 4.83×）* | 73.1 ns | 63.8 ns |

## 安装

请通过 `lin add lin-community/url` 添加至 `lin.toml`：

```toml
[dependencies]
"lin-community/url" = "0.2.3"
```

需要 Lin `>=0.22.0-rc.1`。

```bash
lin fetch
```

## 使用示例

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

## 许可证

Apache-2.0
