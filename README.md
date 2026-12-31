# ammonia (Blood)

Pure Blood (`v0.0.26`) port of [`ammonia 4.2.8`](https://github.com/rust-ammonia/ammonia) — allowlist-based HTML5 XSS sanitizer with a flat-arena DOM scrubber, HTML5 character reference decoding, URL scheme validation, `srcset`/inline CSS `style` filtering, mXSS namespace guards, and SIMD `u8x32` fast paths.

- **100% pure Blood:** `caps: []`, `0 unsafe`, `0 extern service`, `0` external dependencies (`std` only)
- **Freestanding WASM:** compiles cleanly to `wasm32-unknown-unknown` with zero host imports
- **Exact `ammonia 4.2.8` defaults:** 75 allowed HTML tags, `script`/`style` content stripping, 25 URL schemes, 18 per-tag attribute allowlists, `lang`/`title` generic attributes, and automatic `rel="noopener noreferrer"` on `<a>`
- **Zero-allocation hot paths:** `is_html`, `clean_text_into`, URL-scheme validation, and plain-text `clean_into` are proven `@budget(max_heap_allocs: 0)`

## Quick Start

```blood
namespace example

pub fn sanitize_comment(raw: str) -> str {
    ammonia.clean(raw)
}
```

### Custom Policy with `Builder`

```blood
namespace example

pub fn sanitize_article(raw: str) -> str {
    let b: ammonia.Builder = ammonia.Builder.new()
    b.add_allowed_classes("span", ["badge", "highlight"])
    b.add_generic_attribute_prefixes(["data-"])
    b.set_url_relative(.Deny)
    b.set_id_prefix(.Some("user-"))
    b.clean_str(raw)
}
```

### Buffer-Reusing & Strict Escaping APIs

```blood
namespace example

pub fn demo(raw: str) -> (bool, str, str) {
    let has_markup: bool = ammonia.is_html(raw)
    let escaped: str = ammonia.clean_text(raw)
    let out: std.bytes.Bytes = std.bytes.Bytes.with_capacity(raw.len())
    ammonia.clean_into(raw, mut out)
    (has_markup, escaped, out.into_str_lossy())
}
```

## Parity & Coverage vs `ammonia 4.2.8`

| Feature | Status | Notes |
|---|---|---|
| `clean(src)` / `clean_into(src, mut out)` | Supported | Exact `ammonia 4.2.8` defaults + SIMD `u8x32` plain-text fast path |
| `clean_text(src)` / `clean_text_into(src, mut out)` | Supported | Exact 14-character strict HTML escaper |
| `is_html(input)` | Supported | Zero-allocation HTML5 token detection (tags, comments, doctypes, NUL) |
| Default allowlists (`75` tags, `18` tag attribute maps, `25` URL schemes, `script`/`style` clean-content) | Supported | 1-to-1 verified against `ammonia 4.2.8` |
| `Builder` (`new`, `default`, `empty`, `tags`, `clean_content_tags`, `tag_attributes`, `tag_attribute_values`, `set_tag_attribute_values`, `generic_attributes`, `generic_attribute_prefixes`, `url_schemes`, `link_rel`, `allowed_classes`, `strip_comments`, `id_prefix`, `filter_style_properties`, `validate`) | Supported | Includes `try_clean_into` returning typed `ConfigError` |
| `UrlRelative` (`Deny`, `PassThrough`, `RewriteWithBase`, `RewriteWithRoot`) | Supported | Full `std.url.Url` resolution + `srcset` and `ping` rewriting |
| HTML5 serialization parity | Supported | Attribute order preserved, `rel` appended last, `&amp;`/`&lt;`/`&gt;`/`&quot;`/`&nbsp;` escaping, void elements, implicit `<tbody>`/`<colgroup>`/`<p>`/`<li>` |
| Security & mXSS defenses | Supported | First-wins duplicate attributes, HTML5 entity decoding before scheme validation, control-byte stripping, `<svg>`/`<math>` namespace-switch guard, `<selectedcontent>` drain |
| `Builder.attribute_filter` / `UrlRelative::Custom` dynamic trait callbacks | Phase 2 | Blood `v0.0.26` does not store capturing closures inside structs; filter policies are configured declaratively on `Builder` |
| Full HTML5 Adoption Agency Algorithm & full ~2,125 HTML5 named entity table | Partial | Handles all numeric decimal/hex entities (with Windows-1252 C1 mapping) and ~100 common/XSS-relevant named entities; misnested formatting elements close cleanly without AAA cloning |
| `Builder.clean_from_reader` (`io::Read`) | N/A | Core is `caps: []` freestanding; read UTF-8 at the host boundary and pass `str` into `clean_into` |

## Zero-Allocation Budget Proofs

Verified via `@budget(max_heap_allocs: 0)` in `budget_property_tests.blood`:
- `is_html` (plain text and markup inputs via SIMD `u8x32`)
- `extract_url_scheme_buf`, `is_safe_url_scheme`, `is_default_safe_url_scheme`, `is_url_relative`
- `clean_text_into` (into pre-allocated `std.bytes.Bytes`)
- `clean_into` plain-text SIMD fast path (ASCII and multi-byte UTF-8)

## Verification

```sh
blood check
blood lint
blood test --engine vm
```

## Credits & License

Independent pure Blood port of [`ammonia 4.2.8`](https://github.com/rust-ammonia/ammonia) by Michael Howell and The ammonia Developers. See [NOTICE.md](NOTICE.md) and [LICENSE](LICENSE) (MIT).
