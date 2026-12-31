# Changelog

All notable changes to `rdf_turtle` will be documented in this file.

## [0.1.0] - 2026-12-31

### Added
- **Core RDF 1.1 & RDF-star Data Model (`model.blood`):**
  - `NamedNode`, `BlankNode`, `Literal` (`Simple`, `Boolean`, `Integer`, `Decimal`, `Double`, `Lang`, `Typed` with zero-allocation XSD built-ins and BCP-47 lowercase normalization), `QuotedTriple` (`Box<QuotedTriple>`), `Subject`, `Term`, `GraphName`, `Triple`, `Quad`, and `ParseOptions`.
  - W3C vocabulary constants (`RDF_TYPE`, `RDF_FIRST`, `RDF_REST`, `RDF_NIL`, `RDF_LANG_STRING`, `XSD_STRING`, `XSD_BOOLEAN`, `XSD_INTEGER`, `XSD_DECIMAL`, `XSD_DOUBLE`, `MAX_DEPTH = 128`).
- **RFC 3986 / RFC 3987 IRI Validator & Resolver (`iri.blood`):**
  - Strict IRI and IRI-reference validation (forbidden ASCII controls/delimiters, percent-encoding, IP-literal / port validation, RFC 3987 Unicode scalars).
  - Full RFC 3986 §5.2 relative IRI resolution and §5.2.4 `remove_dot_segments` with zero-dot-segment fast path.
- **SIMD-Accelerated Byte Scanner & Lookup Tables (`tables.blood`, `scanner.blood`):**
  - Constant 256-byte ASCII classification tables, full W3C `PN_CHARS_BASE` / `PN_CHARS_U` / `PN_CHARS` Unicode predicates, BCP-47 language tag validator, and `std.bytes.find_byte*` SIMD scanners for strings, IRIs, and comments.
- **N-Triples & N-Quads Parsers (`ntriples.blood`):**
  - `parse_ntriples`, `parse_ntriples_with`, `parse_ntriples_each`, `parse_nquads`, `parse_nquads_with`, `parse_nquads_each`.
- **Turtle 1.1 & TriG 1.1 Parsers (`turtle.blood`):**
  - `parse_turtle`, `parse_turtle_with`, `parse_turtle_each`, `parse_trig`, `parse_trig_with`, `parse_trig_each`.
  - Direct non-recursive iterative parser with hybrid small-table + `std.SecureMap` prefix table, zero-clone subject/predicate borrowing across `;` and `,` lists, exact `oxttl` triple emission order for `[ ... ]` and `( ... )`, and optional RDF-star (`<< s p o >>`).
- **Canonical W3C Serializers (`serializer.blood`):**
  - `to_ntriples`, `to_ntriples_into`, `to_nquads`, `to_nquads_into`, `to_turtle`, `to_turtle_into`, `to_trig`, `to_trig_into` with prefix compaction, subject/predicate grouping, `a` abbreviation, and lossless escaping.
- **Test Suites (`*_tests.blood`):**
  - 30 unit, W3C conformance, RFC 3986 §5.4 vector, round-trip, and `std.Tape` fuzz/property tests passing 100% on the BIR VM (`0` lint findings, `caps: []`, `0 unsafe`).
