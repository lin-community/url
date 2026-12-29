# url

[English](README.md) | 简体中文

面向 [Lin](https://github.com/linlang-dev/lin) 编程语言的纯 Lin RFC 3986 URL、查询字符串、百分号编码与 `application/x-www-form-urlencoded` 解析器与构建器。

## 功能特性

- **RFC 3986 URL 解析与序列化**：支持 scheme、`username:password@` userinfo、IPv4/域名/IPv6（`[::1]:8080`）authority、严格数字端口校验（拒绝如 `: 80` 的含空白端口）、路径、查询参数、片段、不透明 URI（`mailto:`）以及控制字符/CRLF 注入检查。
- **Query 与 Form（`Values`）**：多值 `ParseQuery` 与 `ParseForm`（`application/x-www-form-urlencoded`），提供按键确定性排序的 `Encode()`。
- **百分号编码**：提供 `QueryEscape` / `QueryUnescape`（空格编码为 `+`）与 `PathEscape` / `PathUnescape`；query/form 编解码委托给基于 `Slice[U8]` 的 `std.encoding` 并提供零分配安全快路径，热点解析/格式化路径使用原生 `s[a..b]` 切片与 `WithCapacity` 预分配。
- **路径与引用解析**：实现 RFC 3986 §5.2 `Resolve`、§5.2.4 `CleanPath`（含零分配快路径）、`JoinPath` 以及面向 `std.http` 的 `RequestUri`。
- **高效纯 Lin 内部实现**：采用 `.rodata` ASCII 字符分类查找表（LUT）与 `@NoGC` 辅助函数，常见输入扫描与编码保持零额外分配。
- **结构化错误类型**：可失败 API（`Parse`、`Query`、`ParseQuery`、`ParseForm`、`QueryUnescape`、`PathUnescape`）统一返回 `! UrlError`，包含 `UrlErrorKind`（`InvalidInput`、`InvalidScheme`、`InvalidHost`、`InvalidPort`、`InvalidEncoding`、`InvalidPath`）。

## 安装

请通过 `lin add lin-community/url` 添加至 `lin.toml`：

```toml
[dependencies]
"lin-community/url" = "0.2.1"
```

需要 Lin `>=0.22.0`。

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
