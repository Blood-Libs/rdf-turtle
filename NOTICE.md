# Third-Party Notices & Attributions

`rdf_turtle` (`Blood-Libs/rdf-turtle`) is an independent, clean-room implementation in pure Blood (`v0.0.26`) inspired by the architecture, API semantics, and W3C test coverage of Oxigraph's `oxttl` and `oxrdf` crates, and written to conform to the W3C RDF 1.1 and IETF specifications listed below.

## Upstream Reference Studied

- **Repository:** `https://github.com/oxigraph/oxigraph` (`lib/oxttl/` and `lib/oxrdf/`)
- **Commit SHA studied:** `b3b209d73d7d600cc34ec31e77933054c92fb540` (workspace `0.6.0-dev`, `oxttl` `0.3.0-dev` / crates.io release `oxttl 0.2.6` + `oxrdf 0.3.6`)
- **Upstream Author:** Thomas Pellissier Tanon (`Tpt <thomas@pellissier-tanon.fr>`) and Oxigraph contributors
- **Upstream License:** Dual-licensed under `MIT OR Apache-2.0`

## Specifications Implemented

- **W3C RDF 1.1 Concepts and Abstract Syntax** (2014) — `https://www.w3.org/TR/rdf11-concepts/`
- **W3C RDF 1.1 Turtle: Terse RDF Triple Language** (2014) — `https://www.w3.org/TR/turtle/`
- **W3C RDF 1.1 TriG: RDF Dataset Language** (2014) — `https://www.w3.org/TR/trig/`
- **W3C RDF 1.1 N-Triples** (2014) — `https://www.w3.org/TR/n-triples/`
- **W3C RDF 1.1 N-Quads** (2014) — `https://www.w3.org/TR/n-quads/`
- **W3C RDF-star and SPARQL-star Community Group Report** — quoted triple syntax (`<< s p o >>`)
- **IETF RFC 3986** — Uniform Resource Identifier (URI): Generic Syntax (§5.2 Reference Resolution & §5.2.4 Remove Dot Segments)
- **IETF RFC 3987** — Internationalized Resource Identifiers (IRIs)
- **IETF BCP 47 / RFC 5646** — Tags for Identifying Languages

## License

This Blood implementation is released under the **MIT License** (see `LICENSE`), compatible with the upstream `MIT OR Apache-2.0` license.
