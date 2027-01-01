# `rdf_turtle` — Pure Blood W3C RDF 1.1 Turtle, TriG, N-Triples, N-Quads & RDF-star

<!-- blood-libs:header:start -->
<p align="left"><a href="https://github.com/Blood-Libs/rdf-turtle/actions/workflows/ci.yml"><img src="https://github.com/Blood-Libs/rdf-turtle/actions/workflows/ci.yml/badge.svg" alt="CI"></a> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/blood-v0026.svg" alt="Blood v0.0.26"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/caps-empty.svg" alt="caps: []"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/unsafe-zero.svg" alt="0 unsafe"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/wasm-freestanding.svg" alt="wasm32 0 imports"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/license-mit.svg" alt="MIT"> <a href="https://nerdofertas.com/"><img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/sponsor-nerd-ofertas.svg" alt="sponsor: Nerd Ofertas"></a></p>

> **Install (`Blood v0.0.26`):** `blood pkg add github:Blood-Libs/rdf-turtle@v0.1.0 --name rdf_turtle`
> **Docs & Benchmarks:** [blood-libs.github.io/rdf-turtle/](https://blood-libs.github.io/rdf-turtle/) · **Catalog:** [Blood-Libs Catalog](https://github.com/Blood-Libs/.github/blob/main/CATALOG.md) · **All 340 benchmarks:** [Blood-Libs/benchmarks](https://github.com/Blood-Libs/benchmarks) · **Category:** Parsers, Queries & Languages

| Target | Blood `v0.0.26` | Rust `1.101` | Delta |
|---|---:|---:|---|
| Native x86_64 | 0.622 ms | 2.952 ms | **Blood 4.75× faster** |
| WASM32 `Oz` gz | 36.6 KiB | N/A (bindgen) | Blood only |
| Native ELF / RSS | 256.7 KiB / 2152 KiB | 472.2 KiB / 2420 KiB | -46% ELF |
| LLVM Tests | 30/30 passed (1.10s) | N/A | `0 failed` |
<!-- blood-libs:header:end -->

Zero-dependency, `caps: []`, `0 unsafe`, freestanding `wasm32-unknown-unknown`-compatible parser, RFC 3986 / RFC 3987 IRI resolver, and canonical serializer for the W3C RDF 1.1 terse serialization family in **Blood `v0.0.26`**.

## Highlights

- **100% Pure Blood:** `caps: []`, `0 unsafe`, `0 extern service`, zero external dependencies (only `std`), zero disk/network I/O, `0` host imports on `wasm32-unknown-unknown`.
- **Designed for Throughput:**
  - Direct `[u8]` slice scanning with `const` 256-byte ASCII lookup tables and SIMD `std.bytes.find_byte*` fast paths for unescaped strings, IRIs, and `#` comments.
  - Flat iterative nesting stack (`MAX_DEPTH = 128`) for `[ ... ]` blank node property lists and `( ... )` RDF collections — zero recursion overhead, exact `oxttl` emission order.
  - Streaming borrow callbacks (`parse_turtle_each`, `parse_trig_each`, `parse_ntriples_each`, `parse_nquads_each`) reuse subject and predicate across `;` and `,` lists with zero clones.
  - Hybrid prefix map: linear scan with length/first-byte filter up to 16 prefixes, upgrading automatically to HashDoS-safe `std.SecureMap` (SipHash-1-3).
  - Zero-allocation built-in XSD literal variants (`string`, `boolean`, `integer`, `decimal`, `double`) and zero-allocation `a` (`rdf:type`) / `rdf:first` / `rdf:rest` / `rdf:nil` handling.

## Installation

Add `rdf_turtle` to your `package.blood` (with `caps: []`):

```blood
Package {
    name: "my_app"
    src: "."
    caps: []
    deps: [
        Dep { name: "rdf_turtle", caps: [] }
    ]
}
```

## Quick Start

### Parsing Turtle 1.1

```blood
namespace example

pub fn count_people(doc: [u8]) -> u64 fails { rdf_turtle.RdfError } {
    let count: u64 = 0u64
    rdf_turtle.parse_turtle_each(doc, rdf_turtle.ParseOptions.default()) { _s, p, o =>
        if p.iri == rdf_turtle.RDF_TYPE && o == rdf_turtle.Term.named_unchecked("http://schema.org/Person") {
            count += 1u64
        }
    }?
    count
}
```

### Parsing TriG 1.1, N-Triples, N-Quads & RDF-star

```blood
let triples: Vec<rdf_turtle.Triple> = rdf_turtle.parse_turtle(ttl_bytes)?
let quads: Vec<rdf_turtle.Quad> = rdf_turtle.parse_trig(trig_bytes)?
let nt_triples: Vec<rdf_turtle.Triple> = rdf_turtle.parse_ntriples(nt_bytes)?
let nq_quads: Vec<rdf_turtle.Quad> = rdf_turtle.parse_nquads(nq_bytes)?

// Enable RDF-star quoted triples (`<< s p o >>`)
let star_triples: Vec<rdf_turtle.Triple> =
    rdf_turtle.parse_turtle_with(star_bytes, rdf_turtle.ParseOptions.with_rdf_star())?
```

### RFC 3986 Relative IRI Resolution

```blood
let resolved: str = rdf_turtle.resolve_iri("http://a/b/c/d;p?q", "../g")?
// -> "http://a/b/g"
```

### Canonical Serialization

```blood
let nt: str = rdf_turtle.to_ntriples(triples.view_of())
let nq: str = rdf_turtle.to_nquads(quads.view_of())

let wopts: rdf_turtle.TurtleWriteOptions = rdf_turtle.TurtleWriteOptions {
    prefixes: [("schema", "http://schema.org/"), ("ex", "http://example.org/")],
    base_iri: .None,
    group_by_subject: true,
    abbreviate_rdf_type: true,
}
let ttl: str = rdf_turtle.to_turtle(triples.view_of(), wopts)
let trig: str = rdf_turtle.to_trig(quads.view_of(), wopts)
```

## Parity & Coverage vs `oxttl` / `oxrdf`

| Feature | `rdf_turtle` v0.1.0 | `oxttl` 0.2.6 / `oxrdf` 0.3.6 | Notes |
|---|---|---|---|
| W3C RDF 1.1 N-Triples parser & serializer | Full | Full | Strict line grammar, escapes `\t\b\n\r\f\"\'\\\u\U`, comments |
| W3C RDF 1.1 N-Quads parser & serializer | Full | Full | Default, named IRI, and blank node graph names |
| W3C RDF 1.1 Turtle parser & serializer | Full | Full | `@prefix`/`PREFIX`, `@base`/`BASE`, `a`, `;`, `,`, `[...]`, `(...)`, numbers, booleans, `'...'`/`"..."`/`'''...'''`/`"""..."""`, `PN_LOCAL` escapes |
| W3C RDF 1.1 TriG parser & serializer | Full | Full | `GRAPH`, `<g> { }`, `_:b { }`, `[] { }`, `{ }`, top-level default triples |
| RFC 3986 / 3987 IRI validation & §5.2 resolution | Full | Full (via `oxiri`) | All 42 RFC 3986 §5.4 normal & abnormal vectors verified |
| BCP-47 language tag validation & lowercasing | Full | Full (via `oxilangtag`) | Lowercase normalization + subtag rules |
| RDF-star quoted triples `<< s p o >>` | Full (`rdf_star: true`) | RDF 1.2 feature (`rdf-12`) | Subject/object + nested up to `max_depth` |
| Freestanding `wasm32-unknown-unknown` (`0` host imports) | **Yes** | No (`oxrdf` pulls `rand`/`getrandom`) | Deterministic collision-free blank nodes without OS RNG |
| Streaming chunked `Read`/async I/O & N3 formulas | Not in v0.1.0 | Yes | Slice-based streaming callback (`*_each`) provided for pure `caps: []` |
| RDF 1.2 directional language tags (`@ar--rtl`) & annotation `{| ... |}` | Not in v0.1.0 | Behind `rdf-12` feature | Planned for future release |

## Known Limitations

- `rdf_turtle` operates strictly on in-memory `[u8]` slices (no file/socket streaming readers) to preserve `caps: []` purity and freestanding WASM32 portability.
- Notation3 (N3) formulas/variables (`?x`, `=>`) and RDF 1.2 directional language tags (`--ltr`/`--rtl`) / annotation blocks (`{| ... |}`) are out of scope for `v0.1.0`.

<!-- blood-libs:benchmarks:start -->
## Benchmarks (Blood `v0.0.26` / pkg `v0.1.0` vs Rust `1.101`)

Measured on Linux x86_64 (AMD Ryzen 9 9950X3D, Ubuntu 24.04 Docker, Clang 18.1.3, LLD/`wasm-ld` 18.1.3, `rustc 1.101.0`, Node.js v22.24.0 V8, `wasm-opt` 108, `gzip -9 -n`) against `oxrdf` 0.3.6 + `oxttl` 0.2.6 using identical fixtures, identical FNV-1a 64-bit output checksums (`10559884600919326557`), ABBA interleaving, and `5×` liveness gates. Full harness and all 108 libraries: [`Blood-Libs/benchmarks`](https://github.com/Blood-Libs/benchmarks).

**Workload:** 103-rdf-turtle Benchmark Workload (W3C RDF 1.1 Turtle Parsing & IRI Resolution)

| Metric | Blood `v0.0.26` (`0 unsafe`) | Rust `1.101` (`lto=fat`) | Comparison |
|---|---:|---:|---|
| **Native x86_64 speed** (median, 15 ABBA) | 0.622 ms/call | 2.952 ms/call | **Blood 4.75× faster** |
| **Native Peak RSS** (`/usr/bin/time -v`) | 2152 KiB | 2420 KiB | -11% |
| **Native ELF binary** (stripped release) | 256.7 KiB | 472.2 KiB | -46% |
| **Release build time** (cold) | 3.0s | 8.3s | 2.8× faster Blood build |
| **WASM32 speed** (Node V8, 0 host imports) | 1.192 ms/call | N/A (not freestanding) | Only Blood runs freestanding |
| **WASM32 `speed` size** (raw / `gzip -9 -n`) | 133.3 KiB / **43.9 KiB** | N/A | Freestanding Blood only |
| **WASM32 `size + wasm-opt -Oz`** (raw / gz) | 90.7 KiB / **36.6 KiB** | N/A | Freestanding Blood only |
| **Native LLVM test suite** (`--engine native`) | `ok listed=0 picked=30 executed=30 passed=30 failed=0 skipped=0 refused=0` (1.10s) | — | 0 failed, 0 refused |

> **Honest note:** **Blood is 4.75× faster natively** (`0.622 ms` vs `2.952 ms`) and Blood runs **100% freestanding in WASM32** (`1.192 ms`, `36.6 KiB` `Oz` gz, `0` host imports), whereas `oxrdf` 0.3.6 + `oxttl` 0.2.6 fails freestanding `wasm32-unknown-unknown`, with `0 unsafe`, `caps: []`, -46% native ELF, and -11% Peak RSS.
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

Inspired by [Oxigraph](https://github.com/oxigraph/oxigraph) (`oxttl` and `oxrdf`, MIT OR Apache-2.0) and the W3C RDF 1.1 specifications. See `NOTICE.md` for full attributions and `LICENSE` (MIT).
