# Provenance and licensing

The skills, references and repository additions are licensed under MIT.
Each imported skill preserves its upstream MIT notice. The original snapshot
date in [imports.json](provenance/imports.json) applies to the initial collection.
Later entries carry capture dates in `sources` and original paths in `source_path`.
Source hashes cover the bytes before adaptation. UI metadata created locally
is outside the upstream inventory.

## Project documentation

The [project README guide](skills/project-readme/SKILL.md) is original material.
Its photo comparison tool is a fictional example.

## Web and publishing

- [Solid 2.0.5](https://registry.npmjs.org/solid-js/-/solid-js-2.0.5.tgz)
  supplies `skills/solid-2.0/SKILL.md` and the MIT license. The installed files
  matched the integrity-checked npm archive. The portable name `solid-2` follows
  the collection’s skill naming rules. The entry explains how to prefer the
  consuming project’s own version and optional references.
- The [six Astro skills](https://github.com/incluud/astro-agent-skills/tree/4b4355ecea8ef4f68c9025f3de5a73c27df59310/skills)
  retain their MIT license in each package. Names are scoped to Astro. The
  adaptations cover version checks, redacted diagnostic queries, integration
  setup and consistent handling of drafts in static paths and listings.
- [Astrok](skills/astrok/SKILL.md) is a locally written consumer guide.
  Its examples target [Astrok 0.2.0-beta.1](https://github.com/f1b0-gh/astrok/tree/v0.2.0-beta.1).
  It covers a plain static reader, audience-specific publication checks and
  the distinction between semantic and structural paths. The disclosure checks
  describe application responsibilities.

## Python

The [Python application guide](skills/python/SKILL.md) is original material.
Its Pydantic example is conditional on the consuming project using that library.
The separate [Astral skills](https://github.com/astral-sh/agent-plugins/tree/5909ea5a409ca1c5cd089c5129fcd0c3467cf67f/plugins/astral/skills)
come from the uv, Ruff and ty packages under their MIT option. Their entry
points respect configured project tooling and qualify version-dependent commands.
The standalone ty package leaves editor setup to the consumer.

## Lean 4

The [skill-only distribution](https://github.com/cameronfreer/lean4-skills/tree/3f913c66251b8712bb58e6ce83a453fa96e3f94f/plugins/lean4/skills/lean4)
includes the upstream entry, UI metadata and all references, plus the repository’s
MIT license. The adapted entry explains how to work with a local Lean toolchain
and omits the optional contribution prompts. Links in two references to command
files outside the package point to the source revision. The plugin runtime,
command registration and hooks remain upstream.

## Rust reference

The reference originates in [leonardomso/rust-skills](https://github.com/leonardomso/rust-skills),
at revision `fd2a861ab0406a4ac536a55274d14ea6fd1ca9c9`. It was maintained in LO before
this extraction; the portable copy in rsigma-antalya matched that source subset.

- [LICENSE](skills/rust-skills/LICENSE) covers the Rust reference and local
  contributions under MIT, retaining the original upstream copyright notice.
- [UPSTREAM.json](skills/rust-skills/UPSTREAM.json) records original upstream hashes,
  including files omitted from this portable package. It is historical import
  metadata, not a checksum manifest of the current edited tree.
- [imports.json](provenance/imports.json) records the local source snapshot hashes
  before this extraction's edits, with explicit modified and omitted paths.
  Trailing-whitespace normalization is listed separately; it is not a claim of
  substantive review of every affected file.

The extraction moves the full index into a reference, removes unconditional
release-profile defaults from the entry point, and corrects reviewed examples
involving unsafe preconditions, overflow, SIMD indexing, resource lifetimes,
async termination, traits and manifest syntax. It also corrects several numerical
and representation claims. Original rule IDs remain stable. A changed file does
not imply that every statement or example in that file has been runtime-tested.

## Rust discipline

This skill extracts reusable LO rules. Domain-specific invariants, LO package
names and LO validation scripts remain project concerns. The shared skill supplies
strict defaults and chooses checks according to the consuming project's actual
change. Resource guidance refers to the shared Rust references instead of a
second project-specific campaign guide.

## ClickHouse SQL

This skill came from a locally installed package developed alongside Antalya
work; it was not taken from a versioned `rsigma-antalya/skills/clickhouse-sql` path.
Its source hashes are recorded in the import manifest. Publication clarifies
ordinary SQL scope, exact-result requirements and historical observation limits.

The Antalya version strings and regression SQL are retained where informative.
Original image digests and measurement captures are not part of this package.
Unreproducible optimizer anecdotes are expressed as candidate experiments rather
than universal behavior. Links to current upstream code explain mechanisms;
they do not establish the identity of a historical downstream binary.
