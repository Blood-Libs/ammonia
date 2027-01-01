# ammonia (Blood)

<!-- blood-libs:header:start -->
<p align="left"><a href="https://github.com/Blood-Libs/ammonia/actions/workflows/ci.yml"><img src="https://github.com/Blood-Libs/ammonia/actions/workflows/ci.yml/badge.svg" alt="CI"></a> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/blood-v0026.svg" alt="Blood v0.0.26"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/caps-empty.svg" alt="caps: []"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/unsafe-zero.svg" alt="0 unsafe"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/wasm-freestanding.svg" alt="wasm32 0 imports"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/license-mit.svg" alt="MIT"> <a href="https://nerdofertas.com/"><img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/sponsor-nerd-ofertas.svg" alt="sponsor: Nerd Ofertas"></a></p>

> **Install (`Blood v0.0.26`):** `blood pkg add github:Blood-Libs/ammonia@v0.1.0`
> **Docs & Benchmarks:** [blood-libs.github.io/ammonia/](https://blood-libs.github.io/ammonia/) · **Catalog:** [Blood-Libs Catalog](https://github.com/Blood-Libs/.github/blob/main/CATALOG.md) · **All 340 benchmarks:** [Blood-Libs/benchmarks](https://github.com/Blood-Libs/benchmarks) · **Category:** Web, HTTP & Wire Protocols

| Target | Blood `v0.0.26` | Rust `1.101` | Delta |
|---|---:|---:|---|
| Native x86_64 | 0.611 ms | 1.891 ms | **Blood 3.09× faster** |
| WASM32 `Oz` gz | 77.6 KiB | 312.2 KiB | -75% |
| Native ELF / RSS | 496.3 KiB / 2368 KiB | 1632.6 KiB / 3824 KiB | -70% ELF |
| LLVM Tests | 20/20 passed (1.10s) | N/A | `0 failed` |
<!-- blood-libs:header:end -->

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

<!-- blood-libs:benchmarks:start -->
## Benchmarks (Blood `v0.0.26` / pkg `v0.1.0` vs Rust `1.101`)

Measured on Linux x86_64 (AMD Ryzen 9 9950X3D, Ubuntu 24.04 Docker, Clang 18.1.3, LLD/`wasm-ld` 18.1.3, `rustc 1.101.0`, Node.js v22.24.0 V8, `wasm-opt` 108, `gzip -9 -n`) against `ammonia` 4.2.8 using identical fixtures, identical FNV-1a 64-bit output checksums (`12533255327319987659`), ABBA interleaving, and `5×` liveness gates. Full harness and all 340 libraries: [`Blood-Libs/benchmarks`](https://github.com/Blood-Libs/benchmarks).

**Workload:** Workload — `336-ammonia` (Blood `ammonia` vs Rust `ammonia = "=4.2.8"`)

| Metric | Blood `v0.0.26` (`0 unsafe`) | Rust `1.101` (`lto=fat`) | Comparison |
|---|---:|---:|---|
| **Native x86_64 speed** (median, 15 ABBA) | 0.611 ms/call | 1.891 ms/call | **Blood 3.09× faster** |
| **Native Peak RSS** (`/usr/bin/time -v`) | 2368 KiB | 3824 KiB | -38% |
| **Native ELF binary** (stripped release) | 496.3 KiB | 1632.6 KiB | -70% |
| **Release build time** (cold) | 4.1s | 11.9s | 2.9× faster Blood build |
| **WASM32 speed** (Node V8, 0 host imports) | 1.373 ms/call | 2.955 ms/call | **Blood 2.15× faster** |
| **WASM32 `speed` size** (raw / `gzip -9 -n`) | 243.7 KiB / **90.7 KiB** | 1041.6 KiB / 345.7 KiB | -74% gzip |
| **WASM32 `size + wasm-opt -Oz`** (raw / gz) | 163.7 KiB / **77.6 KiB** | 744.5 KiB / 312.2 KiB | -75% gzip |
| **Native LLVM test suite** (`--engine native`) | `ok listed=0 picked=20 executed=20 passed=20 failed=0 skipped=0 refused=0` (1.10s) | — | 0 failed, 0 refused |

> **Honest note:** **Blood is 3.09× faster natively** (`0.611 ms` vs `1.891 ms`) and **Blood is 2.15× faster in WASM32** (-75% `Oz` gz), with `0 unsafe`, `caps: []`, -70% native ELF, and -38% Peak RSS.
<!-- blood-libs:benchmarks:end -->

<!-- blood-libs:sponsor:start -->
## Sponsor

<p align="center">
  <a href="https://nerdofertas.com/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-dark.svg">
      <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg">
      <img alt="Maintained and sponsored by Nerd Ofertas (nerdofertas.com)" src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg" width="100%">
    </picture>
  </a>
</p>

Maintained and sponsored by [Nerd Ofertas](https://nerdofertas.com/).
<!-- blood-libs:sponsor:end -->

## Credits & License

Independent pure Blood port of [`ammonia 4.2.8`](https://github.com/rust-ammonia/ammonia) by Michael Howell and The ammonia Developers. See [NOTICE.md](NOTICE.md) and [LICENSE](LICENSE) (MIT).
