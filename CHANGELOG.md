# tree-sitter-mvl Changelog

## [Unreleased]

## [0.1.7] — 2026-08-10

### Fixed

- **`integer_literal`/`float_literal` never supported hex/binary/octal
  literals, `_` digit-group separators, or scientific-notation exponents —
  decimal-only regexes (`/[0-9]+/`, `/[0-9]+\.[0-9]+/`), a real parsing bug
  independent of mvl-spec's EBNF documentation gap (mvl-lang/mvl-spec#38).
  `0xFF`, `1_000`, and `1e10` would all misparse under this grammar (the
  leading digit(s) matched as one token, the rest fell through as a
  separate, spurious token). Rewrote both regexes to match the corrected
  EBNF exactly: `integer_literal` gains `0x`/`0X`/`0b`/`0B`/`0o`/`0O`
  prefixed alternatives (each requiring a real digit before any `_`
  separator), `float_literal` gains an exponent suffix on both its
  fractional-part branch and a new dot-less branch (`1e10` is a valid float
  with no `.` at all). Base-prefixed alternatives are ordered before the
  plain-decimal one — JS regex alternation takes the first matching branch,
  not the longest, so `0x1F`'s leading `0` would otherwise short-match
  there. 7 new corpus cases in `test/corpus/basics.txt` (50/50 passing).

### Added

- **CI** — this repo had none. Three jobs: `generate` fails if `tree-sitter
  generate` produces any diff against committed `src/`; `test` runs the
  corpus (42/42); `rust-binding` builds and tests the Rust binding.
- Corpus test for return-position `where` refinements (`fn f(...) -> T where
  P { ... }`) — the exact construct the removed `return_type` conflict
  (below) existed to guard, and one that had never actually been tested.

### Fixed

- **`return_type`'s declared GLR conflict was a no-op.** `tree-sitter
  generate` warned "unnecessary conflicts: return_type"; the grammar's own
  comment said it was "retained pending audit." Audited: `type_expr`'s
  `refined_type` alternative already carries `prec(1)`, which resolves the
  `T where P` vs. `(T) where P` ambiguity between a type-level refinement and
  `return_type`'s own trailing `where` deterministically at LR-table
  construction — before any state is ever reached where GLR forking on
  `return_type` would apply. Confirmed empirically, not just by the warning
  going away: `src/parser.c` and `src/node-types.json` are byte-identical
  with the declaration present or removed. Only `src/grammar.json`'s
  recorded-conflicts metadata changed.

### Fixed

- **`devDependencies.tree-sitter-cli` was `^0.22.0`; the committed `src/`
  output was generated with `0.26.8`.** The old CLI couldn't even load the
  current `grammar.js` ("Failed to load grammar.js"), and its test runner
  rejected the committed parser with "Incompatible language version 15.
  Expected minimum 13, maximum 14." Anyone following the declared toolchain
  (`npm ci && npm test`) could not test this grammar at all. Pinned to
  `0.26.8` — the version that actually produced what's committed — rather
  than a floating range, so `generate` is reproducible until a version bump
  is a deliberate, tested decision.
- **`bindings/rust/lib.rs` imported `tree_sitter_language::LanguageFn`, but
  `Cargo.toml` never declared that crate.** `cargo build` failed outright
  (`unresolved import`). `Cargo.toml`'s `tree-sitter = ">=0.22.6"` had no
  upper bound, so it resolved to `0.26.11`, which moved `LanguageFn` out
  into its own `tree-sitter-language` crate — the binding template (already
  written against 0.26.8, per its own doc comment) expected that, but the
  manifest was never updated to match. Added `tree-sitter-language = "0.1"`
  as the real dependency; moved `tree-sitter` itself to `dev-dependencies`
  since the library only touches it in the binding's own test module —
  matching the standard tree-sitter-cli binding template shape.
- Added `package-lock.json` (there wasn't one — `npm ci` requires it) and
  gitignored `Cargo.lock`/`target/` (library crate convention: don't commit
  a resolved lockfile or build output for something meant to be depended on).

Both fixes were latent since whenever `grammar.js`/`src/` were last
regenerated with a global `tree-sitter` install newer than what the
manifests declared — undetectable without CI, which is exactly why this
had zero CI to begin with.

## [0.1.3] — 2026-07-22

### Fixed

- **Qualified constructor patterns** — `Enum::Variant(payload)`,
  `Enum::Variant { field: p, ... }`, and bare `Enum::Variant` (no
  payload) now parse.  `constructor_pattern` / `struct_pattern` accept
  a one- or two-segment head; a new `path_pattern` node covers the
  standalone bare-variant form.  Previously the grammar restricted the
  head to a single `IDENT`, throwing every `match` on qualified
  variants into an `ERROR` recovery cascade that broke highlighting for
  the rest of the file.
- **Method-call precedence inside match-arm expressions** — bumped the
  method-call branch of `expr` one precedence level above field-access
  so GLR prefers `foo.bar(...)` over `foo.bar` followed by an outer
  `(...)`.  Prior behaviour let a trailing `.concat(y)` in a match arm
  be misparsed as `field_access + tuple_pattern`, breaking arm parsing.
- **Struct construction / struct patterns** now accept an optional
  trailing comma after the last field, matching the compiler.

### Added

- Corpus tests covering: qualified constructor patterns, nested
  constructor patterns, method-call chains in match-arm RHS, and
  struct construction without a trailing comma.

## [0.1.0] — 2026-07-13

Initial release. Migrated from `mvl-lang/mvl/etc/tree-sitter-mvl/`.

### Added

- Full `grammar.js` derived from `grammar/grammar.ebnf`
- Highlight queries (`queries/highlights.scm`) covering keywords, totality modifiers, security modifiers, capability annotations, security labels, built-in generics, effects, and special forms
- Fold queries (`queries/folds.scm`)
- Test corpus (`test/corpus/`)
- Published under package name `tree-sitter-mvl` (npm)

### Compatibility

Tracks **mvl-spec >= 0.1.0, < 0.5.0**.

---

[Unreleased]: https://github.com/mvl-lang/mvl-spec/compare/tree-sitter-v0.1.0...HEAD
[0.1.0]: https://github.com/mvl-lang/mvl-spec/releases/tag/tree-sitter-v0.1.0
