---
name: astrok
description: Use when authoring OKF for Astrok, integrating @astrokjs packages, building static reader editions or reviewing Gamma graph, JSON, SQLite and provenance behavior.
---

# Astrok

Start with the consuming project’s instructions, lockfile, Astro config and actual bundle root. Identify the host, the intended reader and which artifacts the project already publishes. Astrok can serve plain Astro, Starlight or an interactive workspace. A change to one surface should preserve the other supported consumers.

This guide uses [Astrok 0.2.0-beta.1](https://github.com/f1b0-gh/astrok/tree/v0.2.0-beta.1) and [OKF 0.3](https://okf.md/spec/). Check package exports and the matching release guide for other versions. Use the consumer’s installed `@astrokjs/*` exports. Keep builds independent of sibling repositories.

## Choose the source

- Edit the canonical Markdown bundle. For a generated bundle, change the upstream authoring input or exporter and regenerate. Treat the rendered HTML, public copies, search and graph files as outputs.
- Preserve unknown YAML fields, domain-specific `type` values, explicit titles, relative paths and stable concept IDs. Check the special rules for `index.md` and `log.md`. Keep a document’s original bytes available to an approved raw-source reader. Render the parsed body without the YAML header.
- Resolve Markdown paths and fragments relative to the source file. Test nested paths, encoded characters, an index and the deployed base URL. Distinguish an OKF conformance error from an optional link policy or semantic diagnostic.
- When reviewing an integration or user interface, follow [publication and rendering](references/publication.md). For relationships, graph exports, queries or evidence, use [graph and provenance](references/graph.md).

## Inspect a local bundle

From an ESM consumer with `@astrokjs/okf` installed, use this read-only check on an approved local fixture. Replace the root if the project uses a different path.

```js
import { readBundle } from '@astrokjs/okf'
import { projectGraph } from '@astrokjs/okf/graph'

const bundle = await readBundle('knowledge')
const graph = projectGraph(bundle)
console.log({
  documents: bundle.documents.length,
  warnings: bundle.warnings.length,
  edges: graph.edges.length,
  explicit: graph.edges.filter(edge => edge.origin === 'explicit').length,
})
```

A directory may appear as a graph node. A page can link to several other pages while contributing zero semantic assertions. Review diagnostics and source provenance before drawing conclusions.

## Verify the affected contract

Use the repository’s declared checks. In the Astrok source tree inspect `BUILDING.md` and the relevant project guides. Select `npm run validate:okf`, `npm run test:graph`, `npm run build:docs` or the workspace build as appropriate. In a consumer, use its own scripts. Check the final output inventory and at least one source-to-page round trip. Report the package versions, tested surfaces, remaining warnings and any skipped checks.
