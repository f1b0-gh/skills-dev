# Publication and rendering

Check the [release’s integration example](https://github.com/f1b0-gh/astrok/blob/v0.2.0-beta.1/knowledge/getting-started.md#use-it-in-your-astro-project). In the 0.2.0 beta, the integration comes from `@astrokjs/astro` and the page loader from `@astrokjs/okf/site`. Keep plain and Starlight setup distinct.

## Trace one complete page

1. Locate `okfIntegration`, the route or collection consuming the result, the Astro base URL and the output directories. Plain mode needs its own page route. Check the configured Starlight collection before changing a docs site.
2. Share approved publication settings between the integration and `loadSite`. Keep the root, policy, strict link handling and base consistent. For plain static paths, derive the slug from the canonical URL relative to the configured base. Verify the root, a nested page and a heading fragment.
3. Render `doc.body` through the project’s Markdown pipeline. Use `doc.sourceUrl` for the raw document. Check the source bytes, page heading, source link and manifest together. Treat active HTML and hypermedia as a separate trust decision. Inspect the consumer’s sanitization and content policy before accepting untrusted markup.
4. Keep essential reading and navigation in static HTML where the site promises static access. Hydrate only the controls that need it. Verify the installed Solid major, JSX compiler and renderer before adopting an integration. Test keyboard operation, narrow viewports, hydration, back navigation and the promised JavaScript-disabled behavior.
5. Check every generated file under the actual output root. Astro’s public directory can include unrelated files. Use an isolated output directory for each build and account for any other assets the host intentionally serves.

## Restricted editions

For a project with reader-specific material, define the approved input set before building. Use an independently approved inventory when the project requires one. Include paths, source bytes, metadata, assets and the publication policy in that review. Check that the integration and route both reject a changed source, an extra file or a missing page. Treat warning policy as a host decision.

Build each restricted edition from its approved inputs. Keep future or private text out of navigation, titles, raw Markdown, manifests, search, graph files, SQLite, scripts, source maps and caches. A context filter or disabled control cannot protect files already delivered. Compare two histories with identical public inputs and a withheld-only change. The visible bytes and diagnostics should match under identical build settings.

For a timeline, distinguish retrospective access from an observer limited to a historical cutoff. Verify that even the landing page and previous build artifacts respect the selected cutoff. Require access to both editions before offering a comparison.
