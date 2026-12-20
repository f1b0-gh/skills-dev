# Graph and provenance

Use the [Gamma reference](https://github.com/f1b0-gh/astrok/blob/v0.2.0-beta.1/examples/graph/knowledge/gamma34/reference.md) with the installed `@astrokjs/okf/graph` declarations. Treat the compiled graph as a deterministic view of approved OKF sources.

## Review a relationship

- Separate open OKF `type`, compiler document kind and semantic `graph_kind`. Documents opting into `graph_model: gamma34/0.1` declare `event`, `thing` or `concept` locally. Preserve opaque extensions and test malformed known declarations independently of core OKF conformance.
- Markdown references and directory containment are structural. An authored `graph_relations` entry requires a resolvable target, relation and family. Preserve the source path, fragment, entry and evidence. Keep inferred links distinct with explicit origin, confidence and supporting evidence.
- Check the family and inverse consistently across the bundle. `similar` normalizes to symmetric `near` with type 0. `leads_to`, `contains` and `expresses` use 1, 2 and 3. Incoming traversal reverses the label and sign for directed links. Count an assertion once. Test a self-link and inverse traversal.
- Preserve the host’s exact predicate and direction. A citation, disagreement or grant needs a reviewed mapping before assignment to a Gamma family. Keep unmatched predicates in domain metadata. The baseline compiler permits mixed-kind links. Document any narrower domain profile separately.

## Check retrieval

The [SDK fixture](https://github.com/f1b0-gh/astrok/tree/v0.2.0-beta.1/examples/graph/knowledge) illustrates a bounded query. Run from a project containing that fixture and the released package.

```js
import { KnowledgeGraph } from '@astrokjs/okf/graph'

const graph = await KnowledgeGraph.open('examples/graph/knowledge')
const result = graph.neighbors('gamma34/sdk-client', {
  family: 'contains', context: 'example-sdk', direction: 'out', limit: 8,
})
for (const { node, label, evidence } of result.items) {
  console.log(label, node.id, evidence.map(item => item.sourceUrl))
}
console.log({ truncated: result.truncated })
```

Expect a link to `gamma34/token-store` with source evidence. Match context labels exactly. An empty bounded query cannot prove absence beyond the approved coverage. Check truncation, cycles, unknown IDs, dangling links and deleted documents. Path search minimizes hops. Weights do not indicate probabilities.

Try the inverse lookup on `gamma34/token-store` with `direction: 'in'` and no context. In this example both the directory and the SDK client have the label `part_of` and signed type −2. Inspect `edge.relation` to distinguish `structural:contains` from `semantic:contains`. Match the original edge ID and its evidence. Choosing the first neighbor by label alone produces the wrong source.

For changes to serialization or storage, rebuild from the same inputs and compare source hashes, IDs, canonical evidence, inverse labels and bounded paths across supported memory, JSON and SQLite readers. Allow search ranking to vary by engine. Keep SQLite behind the supported Node-specific export. Test the browser path without Node modules when the consumer targets the browser.
