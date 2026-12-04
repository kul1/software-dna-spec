# Changelog

All notable changes to the Software DNA Specification.
The format follows Keep a Changelog; the versioning rule is in Part 5 of the
specification: the major version changes only when a principle changes.

## [1.0.0] — 2026-12-04

First published version.

- Part 1 states the nine principles. P1 to P3 are the substance: one authored
  source, a core that never changes when the design changes, and functional
  equivalence across target languages.
- Part 2 adopts `dna_ir.schema.json`, `ir_version` 2, as the normative schema.
- Part 3 fixes the instruction set at five instructions: `call`, `set`,
  `branch`, `jump`, `wait`.
- Part 4 states the five conformance conditions.
- Part 5 binds the major version to Part 1.

Reference implementation: JindAI, tag `dna-spec-v1.0.0`.
