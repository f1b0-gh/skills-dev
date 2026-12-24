# skills-dev

When a team works on several projects, it can end up explaining the same
rules to an AI coding assistant over and over. **skills-dev** collects those
instructions in short guides called *skills*. Teams can share a guide across
projects and keep each project's own rules alongside its code.

The assistant reads the `SKILL.md` file for the task and follows links to
more detail as needed. For example, the [README guide](skills/project-readme/SKILL.md)
asks the assistant to trace one real example through a project. That gives
newcomers a way to understand the idea and specialists a way to check a claim
against the code or tests.

## Try a README review

From the root of this repository, ask an assistant that can read local files
to review the collection itself.

> Read `skills/project-readme/SKILL.md` and review `README.md` without editing
> it. What problem does the collection solve? How does an assistant use a
> skill? What can a team verify before adopting one? Point to the passages
> that answer each question and flag any gaps.

The review should distinguish the checks you can run on a skill from the
judgment needed to assess its advice. For example, the [validator](scripts/validate.py)
can catch a broken local link, while a trial review shows whether the guide
helps the assistant spot a misleading claim. See [validation](#validate-changes)
for the checks and their limits.

## Choose a skill

| Skill | Purpose |
|---|---|
| [project-readme](skills/project-readme/SKILL.md) | Explain why a project exists and how it works, with enough detail for specialists to judge fit |
| [rust-discipline](skills/rust-discipline/SKILL.md) | Strict production defaults: safe Rust, typed failures, bounded ownership, focused validation |
| [rust-skills](skills/rust-skills/SKILL.md) | Selective access to 265 Rust rules and memory/concurrency review guidance |
| [clickhouse-sql](skills/clickhouse-sql/SKILL.md) | Query correctness, physical access, workload measurement and scoped optimization |
| [astrok](skills/astrok/SKILL.md) | Publish OKF sources, check reader editions and trace graph evidence |
| [solid-2](skills/solid-2/SKILL.md) | Review Solid 2 reactivity, hydration and migrations |
| [astro-best-practices](skills/astro-best-practices/SKILL.md) | Review Astro site architecture, performance and accessibility |
| [astro-create-component](skills/astro-create-component/SKILL.md) | Build components, layouts, pages and islands |
| [astro-content-collection](skills/astro-content-collection/SKILL.md) | Define loaders, validate entries and generate matching routes |
| [astro-add-integration](skills/astro-add-integration/SKILL.md) | Configure Astro integrations and deployment adapters |
| [astro-migrate](skills/astro-migrate/SKILL.md) | Migrate sites and qualify Astro upgrades |
| [astro-docs-lookup](skills/astro-docs-lookup/SKILL.md) | Verify version-sensitive Astro behavior |
| [python](skills/python/SKILL.md) | Review Python applications, typed data, packaging and CLI tests |
| [uv](skills/uv/SKILL.md) | Manage Python project environments, locks and tools |
| [ruff](skills/ruff/SKILL.md) | Lint and format Python and assess proposed changes |
| [ty](skills/ty/SKILL.md) | Check Python types and review diagnostic rules |
| [lean4](skills/lean4/SKILL.md) | Develop and review Lean 4 proofs and search mathlib |

Use **rust-discipline** as the policy entry point for our Rust projects, with
**rust-skills** as its reference library. Imported examples never override a
consumer's explicit constraints. ClickHouse guidance scales from a short SQL
explanation to a measured optimization review.

Start with **astrok** for OKF publishing and graph work. Add the relevant Astro
guide for framework tasks and **solid-2** for reactive controls. For Python, use
the application guide and select only the tools used by the project.
The **lean4** package follows the upstream skill-only installation. The skills
leave compilers, language servers, hooks and plugin registration to the host.

## Use the skills

Clone the repository and pin a commit when two developers or CI jobs need
the same rules.

```sh
git clone https://github.com/f1b0-gh/skills-dev.git
```

Each directory under `skills/` is a skill package. Install whole directories,
including references and license files, using your agent's skill installer or
supported local skill directory. Install the two Rust skills together for full
reference access; `rust-discipline` still states its core contract without the
companion. ClickHouse is independent. Keep an existing installation until you
have compared it with the version you intend to install.

The [Rust eBPF guide](skills/rust-discipline/references/ebpf.md) covers Aya
hook selection, verifier and attachment checks, and application throughput.

An agent with repository access can also read the entry points directly. For
example, adapt these paths to the consuming project's checkout:

```text
For Rust implementation and review, read ../skills-dev/skills/rust-discipline/SKILL.md,
then the relevant references in ../skills-dev/skills/rust-skills/.
For project READMEs, read ../skills-dev/skills/project-readme/SKILL.md.
For ClickHouse SQL, read ../skills-dev/skills/clickhouse-sql/SKILL.md.
For Astrok, read ../skills-dev/skills/astrok/SKILL.md.
For Solid 2, read ../skills-dev/skills/solid-2/SKILL.md.
For Astro, start with ../skills-dev/skills/astro-best-practices/SKILL.md.
For Python, read ../skills-dev/skills/python/SKILL.md.
For Lean 4, read ../skills-dev/skills/lean4/SKILL.md.
Project-specific commands, targets and contracts remain in this project's instructions.
```

Example requests:

- “Use rust-discipline to review this parser's errors and cancellation behavior.”
- “Use rust-skills to inspect whether this queue really bounds retained memory.”
- “Use clickhouse-sql to check this rewrite before accepting its benchmark claim.”
- “Use astrok to explain which source supports this inverse relationship.”
- “Use astro-content-collection to check draft handling on nested routes.”
- “Use python to check how my CLI handles false, missing and malformed inputs.”
- “Use lean4 to resolve this goal and check the theorem’s axioms.”

Installed copies stay at the version you chose until you update them.
Review changes before updating. See the [license](LICENSE) and
[source notes](PROVENANCE.md).

## Validate changes

Structural checks require Python 3.11 or later:

```sh
python3 scripts/validate.py
```

They check required metadata, local file links, declared import changes and the
265-rule index. They do not validate remote links, Markdown anchors, SQL execution
or every technical statement.

The executable checks use Python, Rust and Cargo. The runtime dependencies are
pinned in `tests/runtime/Cargo.toml` and its lockfile. To run the full selected
suite, provision the toolchains first:

```sh
rustup toolchain install 1.99.1 --profile minimal
rustup toolchain install nightly-2026-10-29 --profile minimal
RUSTUP_TOOLCHAIN=1.99.1 cargo fetch --locked --manifest-path tests/runtime/Cargo.toml
RUSTUP_TOOLCHAIN=1.99.1 SKILLS_DEV_NIGHTLY=nightly-2026-10-29 SKILLS_DEV_RUNTIME=1 \
  python3 -m unittest discover -s tests -v
```

The tests extract actual Markdown examples. They cover raw-pointer API contracts,
division overflow, matrix dimensions, lock/commit ordering, macro export, SIMD
slice alignment/tails, arena reuse, stream termination, broadcast recovery and
watch notification races.
Repository-check tests exercise malformed packaging and references. Optional
nightly/runtime tests report skips if their environment flags are absent.
Test scratch is owned under `/tmp/skills-dev/`; no source project build is needed.

This is focused evidence, not an exhaustive qualification of all 265 rules, every
snippet, toolchain, target or dependency. Some imported examples are illustrative
fragments. Historical Antalya findings are diagnostic leads; their original
runtime evidence is not bundled and no ClickHouse service is required by this
repository's checks.

## Maintain the collection

Review each entry point against the distributed skill directory. For source-only skills, use the default branch as the reference. Keep instructions in English, put the shortest working example first and keep work plans outside the installed skill.
Preserve user scope, project policy and dependency constraints. Correct concrete
failures rather than adding universal rules for every anecdote. For behavioral
changes to guidance, exercise realistic tasks; passing a metadata check does not
prove that an agent will make the right decision.

Record imported changes in [provenance/imports.json](provenance/imports.json).
Keep source hashes immutable and update the `modified`/`omitted` inventory when
intentionally changing that import. The original upstream manifest is separate.
See [PROVENANCE.md](PROVENANCE.md) and [NOTICE](NOTICE) for attribution and licensing.
