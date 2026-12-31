# Changelog

## v0.1.0 (2026-12-31)

- Initial pure Blood (`v0.0.26`) port of `ammonia 4.2.8` (`caps: []`, `0 unsafe`, zero external dependencies, freestanding `wasm32-unknown-unknown` compatible).
- Implemented exact `ammonia 4.2.8` default allowlists: 75 HTML tags, `script` + `style` content-stripped tags, 25 allowed URL schemes, 18 per-tag attribute sets, generic `lang`/`title` attributes, and automatic `rel="noopener noreferrer"` link injection.
- Implemented full configurable `Builder` API (`tags`, `clean_content_tags`, `tag_attributes`, `tag_attribute_values`, `set_tag_attribute_values`, `generic_attributes`, `generic_attribute_prefixes`, `url_schemes`, `url_relative` with `Deny`/`PassThrough`/`RewriteWithBase`/`RewriteWithRoot`, `link_rel`, `allowed_classes`, `strip_comments`, `id_prefix`, `filter_style_properties`, `Builder.empty()`, and `Builder.validate()`).
- Implemented HTML5-aware fragment lexer, flat-arena DOM tree builder (void tags, RAWTEXT/RCDATA/Script/PlainText modes, implicit `<tbody>` / `<p>` / `<li>` / `<colgroup>` rules, first-wins attribute deduplication, HTML5 character reference decoding with Windows-1252 C1 replacement, foreign SVG/MathML namespace tracking and mXSS namespace-switch guards), and HTML5 serializer (`&amp;`, `&lt;`, `&gt;`, `&quot;`, `&nbsp;`).
- Implemented SIMD `u8x32` byte scanners for zero-allocation `is_html`, `clean_text_into`, URL-scheme validation, and plain-text `clean_into` fast path.
- Added unit tests, `@budget(max_heap_allocs: 0)` proofs, and `std.Tape` security/idempotence/robustness property tests.
