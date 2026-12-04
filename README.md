# Software DNA Specification

A portable, structured, human-readable and machine-interpretable representation
of software intent. A design is authored once, as a map; a conforming runtime in
any programming language executes that same design.

- **[SOFTWARE_DNA_SPEC.md](SOFTWARE_DNA_SPEC.md)** — the specification.
- **[schema/dna_ir.schema.json](schema/dna_ir.schema.json)** — the normative
  schema, JSON Schema draft 2020-12.
- **[CHANGELOG.md](CHANGELOG.md)** — what changed, and when.

## Status

Version 1.0.0. The nine principles in Part 1 hold for every 1.x release, so
this repository can be developed and released freely without the principles
moving. See Part 5.

## Relationship to JindAI

JindAI is the reference implementation, not the specification. The specification
holds the design theory; JindAI is one instantiation of it and changes far more
often. The implementation state corresponding to specification 1.0.0 is tagged
`dna-spec-v1.0.0`.

## Citing

Cite a released version, not the branch. See "Citing this specification" in the
specification itself.

## Copyright and licence

Copyright © 2026 Prateep Kul.

Licensed under the Apache License, Version 2.0 — see [LICENSE](LICENSE) and
[NOTICE](NOTICE). You may use, modify and redistribute this specification and
build implementations of it, provided the copyright notice and the NOTICE file
are preserved.
