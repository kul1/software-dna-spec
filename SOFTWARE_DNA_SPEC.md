# Software DNA Specification

**Version 1.0.0** · 4 December 2026
Copyright © 2026 Prateep Kul. Licensed under the Apache License, Version 2.0.

Software DNA is a portable, structured, human-readable and machine-interpretable
representation of software intent. A design is authored once, as a map. A core
program reads that map and runs it. The map changes whenever the design changes;
the core program does not change at all.

This document is the normative specification. It is the reference cited by the
doctoral dissertation *AI-Assisted Software Generation Using a Portable
"Software DNA" Representation* (Kul, Capitol Technology University). The
reference implementation is JindAI.

---

## Why

Five reasons a project adopts Software DNA. They are design rationale, not
claims about how widely the approach is used.

**1. One source of truth for the application.** The behaviour of the software is
stated in one place that a person can read. Not spread across source files,
configuration, and the memory of whoever wrote it.

**2. A change is a change to one small file.** New features and corrections are
made in the map, not in the core. This matters most where replacing the core is
expensive or impossible — firmware on a device, a shipped binary, an installed
application. A map is small enough to send as an update when the program around
it cannot be touched.

**3. A design can be re-expressed for languages that did not exist when it was
written.** The same design carried to a new target produces a working
application there, because the design holds no target-specific content (P7).
A design survives its implementation language, and can be carried forward and
varied without being rewritten.

**4. AI-written code needs something a human can check.** Code produced by a
model, with no stated design behind it, leaves nothing to verify against. The
person maintaining it later — and the next model asked to change it — have only
the code itself. Requiring a design, declared and legible before any code is
generated, gives both of them a fixed thing to check against. This is the
practical argument, and the one that applies whether or not any generation is
automated.

**5. Features compose.** Because behaviour is declared rather than coded, parts
of a design can be combined, replaced or switched off by changing declarations,
and the core applies them without new code (P2, P6).

---

## Part 1 — Principles

These nine principles define Software DNA. They are stable across the whole
version 1 line. Nothing in a 1.x release may contradict them (see Part 5).

The first three are the substance; the rest state what the representation must
provide for the first three to hold.

**P1. One authored source.** The design is authored once, in a single
human-readable map. Every other artifact — the intermediate representation, the
generated application, the menus, the documentation — is derived from that map
by a deterministic transformation. Nothing is authored downstream of the map.

The map is expected to change constantly. It is the design, and designs change.
Stability is not a property of the map and is not claimed for it.

**P2. The core does not change when the design changes.** A conforming core
executes any valid map without modification. New behaviour is added by editing
the map, never by writing new core code. This is what makes the map the single
source of truth: if a change to the design also required a change to the core,
the design would live in two places.

A core that needs new code to run a new map does not conform, however correct
its output.

**P3. Same design, equivalent application, in any language.** Given the same
map, any two conforming implementations produce applications that are
functionally equivalent, whatever target languages they are written in. The
target language is a property of the implementation, not a variable of the
design.

Functional equivalence, not textual identity: two implementations in different
languages cannot produce the same source text, and this specification does not
claim they do. What they produce is software that satisfies the same design.

**P4. State is declared, not discovered.** Every piece of application state is
declared with a name, a type, its permitted values, a default, the component
that owns it, the components permitted to write it, and the permitted
transitions between values.

**P5. Operations are declared with their effects.** Every operation is declared
with typed parameters, a result type, the state it reads, the state it writes,
the events it emits, its side-effect class, its timeout, and the errors it may
raise. An operation's effects are part of its declaration, not a property
discovered by reading its implementation.

**P6. Flow is data, not code.** Behaviour is expressed as ordered steps over a
small, closed instruction set. The instruction set is fixed by this
specification; a design cannot introduce a new instruction. This is what allows
P2: a core that implements a closed instruction set is complete, and never needs
extending for a new design.

**P7. The representation names no target.** No target language, toolkit,
framework or operating system appears anywhere in a design. Target selection
happens at generation time, outside the design.

**P8. Checkable before it runs.** A design is validated against the published
schema at build time. A malformed design fails before execution, not during it.

**P9. Legible by construction.** Every element carries a human-readable label
and the identifier of the node in the authored map that produced it, so any
runtime behaviour can be traced back to the line of the design responsible
for it.

---

## Part 2 — Normative schema

The machine-interpretable form is a single document, `dna.ir.json`, compiled
from the authored map. Its schema is `schema/dna_ir.schema.json` in this
repository, JSON Schema draft 2020-12, `ir_version: 2`.

Every field is always present. `null` means "none"; it never means "use a
default".

The document has seven top-level parts.

| Part | What it holds |
|---|---|
| `ir_version` | The schema version this document conforms to |
| `dna_spec` | The specification revision the design was authored against |
| `xvars` | Declared state (principle P2) |
| `contracts` | Declared operations (principle P3) |
| `phrases` | Human-readable text, held separately from logic |
| `holders` | Units of behaviour: what triggers a run, and its step list |
| `map` | The authored map, flattened, so every element can be traced to it (P7) |

An `xvar` carries `name`, `node`, `type`, `values`, `default`, `owner`,
`writers`, `transitions`, `persist`, `private` and `key`.

A `contract` carries `id`, `node`, `status`, `reviewed`, `params`, `result`,
`reads`, `writes`, `emits`, `effect`, `stream`, `gate`, `timeout_s`,
`cancellable`, `errors` and `env_require`.

A `holder` carries `key`, `label`, `node`, `status`, `summary`, `params`,
`run`, `entry` and `steps`. Its `run` block states `concurrency`, `timeout_s`,
`max_steps`, `gate_timeout_s`, `cleanup`, `cleanup_timeout_s`, `uses`,
`private`, `disabled` and `triggers`.

---

## Part 3 — The instruction set

Five instructions. The set is closed.

| Instruction | Carries | What it does |
|---|---|---|
| `call` | `primitive`, `args`, `into`, `none_cancels`, `next`, `on_error`, `call` | Invokes a declared operation and binds its result |
| `set` | `target`, `value`, `next` | Writes a value into declared state |
| `branch` | `when` / `then` / `else`, or `on` / `cases` / `else` | Chooses the next step from a condition or a value |
| `jump` | `to`, `status`, `error_code` | Transfers control, or ends the run with a status |
| `wait` | `until`, `timeout_s`, `on_timeout`, `on_error`, `next` | Suspends until a condition holds or a limit expires |

Conditions are built from `and`, `or`, `not`, `empty`, `in`, and the comparisons
`=`, `!=`, `<`, `<=`, `>`, `>=`, `contains` and `starts_with`.

Values are literals, references to declared state, or text templates with slots.
There is no expression language beyond this.

---

## Part 4 — Conformance

An implementation conforms to this specification when all of the following hold.

0. It runs any valid document without modification to itself (principle P2). An
   implementation that requires new code to run a new design does not conform.
1. It loads `dna.ir.json` and rejects any document that fails
   `schema/dna_ir.schema.json`.
2. It executes the five instructions of Part 3 and no others.
3. It enforces the declarations: it refuses a write by a component not listed in
   an `xvar`'s `writers`, refuses a transition not listed in `transitions`, and
   refuses a `call` whose arguments do not match the contract's `params`.
4. It performs no behaviour that is not reachable from a `holder` in the
   document.
5. It can report, for any step it executes, the `node` in the authored map that
   produced it.

An implementation that generates code rather than interpreting the document
conforms when the generated program satisfies conditions 2 through 5.

---

## Part 5 — Versioning

This specification uses semantic versioning, with one additional rule that binds
the major version to Part 1.

- **MAJOR** changes only when a principle in Part 1 changes. The dissertation
  cites a major line, not a release.
- **MINOR** adds declarations, instruction fields, or schema parts without
  contradicting Part 1. Existing conforming designs continue to load.
- **PATCH** clarifies wording, fixes errors, or extends the examples.

The practical consequence: **version 1 may be developed freely and released as
often as the work requires, and every 1.x release honours the same nine
principles.** Work that cannot be expressed without breaking a principle is a
version 2 question, and is recorded in `CHANGELOG.md` before any such release.

---

## Part 6 — Checking the claims

The principles in Part 1 are testable. Anyone may check them, and the
specification is published so that they can.

**P2, that the core does not change when the design changes.** Take a conforming
implementation, change the design, and run it again. If the implementation
needed no change, P2 held for that pair. If it needed new code, it did not.

**P3, that the same design yields equivalent applications in different
languages.** Take one map, run two conforming implementations written in
different target languages, and compare them against a suite of functional
tests expressed independently of either language. Equivalence is the proportion
of those tests that both satisfy.

The reference implementation, JindAI, carries a Python runtime and a Go runtime
driven from the same `dna/index.mm`, which is the pair this specification was
written from.

Publication of this specification makes the approach available and the claims
checkable. It is not itself evidence that the approach is used.


---

## Citing this specification

Cite the version, not the branch. Each release carries its own archived
identifier; the concept identifier always resolves to the latest version.

The reference implementation at the time of version 1.0.0 is tagged
`dna-spec-v1.0.0` in the JindAI repository.

## Copyright and licence

Copyright © 2026 Prateep Kul. All rights reserved.

Licensed under the Apache License, Version 2.0 (the "Licence"). You may not use
this specification except in compliance with the Licence. A copy is in `LICENSE`
and at http://www.apache.org/licenses/LICENSE-2.0

The Licence includes an express patent grant, so an implementation may be built
on this specification without further permission. It also requires that this
copyright notice and the `NOTICE` file be preserved in redistributions.

Unless required by applicable law or agreed to in writing, this specification is
distributed on an "AS IS" BASIS, WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND,
either express or implied.
