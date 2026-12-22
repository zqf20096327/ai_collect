# bengubler.com

Welcome to my personal website!

**Built with:**

- https://v0.dev (UI design)
- TanStack Start + React 19
- Tailwind CSS v4
- TypeScript
- `fig-content` + `content-pipeline` (Markdoc + Highlight.js)
- shadcn/ui + Radix UI
- Vite dev and production builds

**Features:**

- Dark mode
- View transitions
- Giscus comments
- RSS feeds
- Reading time + auto TOC
- Validated custom content tags

## Translations

Import GT helpers from `gt-tanstack-start`. This is a pnpm workspace alias for
our Fig adapter. GT v12's extractor recognizes that import path and skips
inline messages imported from the adapter's own package name.

Use tagged templates for immediate messages, `msg("Home")` for labels rendered
later with `useMessages()`, and `<T>` for rich markup. For example, a share
button can use the following label.

```ts
const gt = useGT();
const label = gt`Share on ${{ name }}`;
```

Run `pnpm translate --dry-run` to check extraction without sending files.

The checked-in catalogs were migrated locally to v12. Before the first platform
translation on v12, run `pnpm exec gt migrate --dry-run` with GT credentials,
then `pnpm exec gt migrate` to carry over the platform translations.
Skipping platform migration can cause GT to translate the same messages again.
