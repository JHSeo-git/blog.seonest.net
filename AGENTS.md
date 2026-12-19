## CRITICAL GUIDELINES

### NEVER CREATE BLOG POSTS WITHOUT CONSENT

- **Never create new blog posts without explicit consent from jhseo**
- Only modify or fix existing posts when explicitly requested

### Verification

- Do NOT rely on `bun run dev` for verification
- Always use `bun run build && bun run start` to verify changes

## Commands

```bash
bun install           # Install dependencies (Bun is the package manager)
bun run dev           # Dev server
bun run build         # Production build
bun run start         # Serve production build
bun run lint          # oxlint (type-aware via oxlint-tsgolint)
bun run lint:fix      # Auto-fix lint issues
bun run typecheck     # TypeScript check (tsc --noEmit)
bun run format:check  # Check oxfmt formatting (code, JSON, CSS; not md/mdx)
bun run format:write  # Apply oxfmt formatting
```

## Architecture

Minimal Next.js blog (App Router, Turbopack). A post is a page — no content layer.

- MDX: `@next/mdx` + Rust compiler (`experimental.mdxRs`, gfm). No remark/rehype plugins.
- Posts: `app/(blog)/<slug>/page.mdx` and `app/(notes)/<slug>/page.mdx` → served at
  `/<slug>`. Slugs must be unique across both groups. `_`-prefixed folders are excluded
  from routing and the post list. Each group needs at least one `page.mdx`, or the
  dynamic import glob in `lib/posts.ts` breaks the build.
- Unpublishing: move the post into the group's `_deprecated/` folder and `_`-prefix its
  slug folder, e.g. `app/(blog)/_deprecated/_old-post/page.mdx`. Content stays in the
  repo; restore by moving it back and dropping the prefix.
- `lib/posts.ts` scans both groups and reads each post's `metadata` export (dates come
  from `metadata.openGraph.publishedTime`/`modifiedTime`); home and sitemap build on it.
- `mdx-components.tsx`: styled MDX tags + global `PostMeta`/`Callout`/`Image`/`Video`
  (no import needed). Only fenced code blocks (`language-*`) get sugar-high; inline
  backticks stay plain.
- Post media: images live next to the post (`app/(blog)/<slug>/foo.webp`), statically
  imported in the MDX and rendered with `<Image src={foo} alt="..." />`. Videos can't
  be statically imported — put them in `public/post/<slug>/` and use
  `<Video src="/post/<slug>/foo.mp4" />`. Both take `wide` to break out to screen
  width (max 1100px).
- Styling: design tokens in `app/globals.css`, exposed as Tailwind colors via
  `@theme inline`. shadcn/ui on Base UI primitives (`bunx shadcn@latest add <name>`),
  lucide-react icons.
- Dark mode: next-themes class strategy (`@custom-variant dark` in globals.css).
- Fonts: reading text = Noto Serif KR (site default); UI elements opt into Pretendard
  with `font-sans`.
- `content/`: archive of old posts/images, not served. Posts using Tweet or mermaid
  stay archived until those features exist.

## Post Conventions

Each `page.mdx` exports:

```mdx
export const metadata = {
  title: "Post title",
  description: "One-line summary",
  alternates: { canonical: "/post-slug" },
  openGraph: {
    type: "article",
    publishedTime: "2026-08-18T00:00:00Z",
  },
}
```

- `publishedTime` (created at): ISO 8601 UTC — get it with `date -u +"%Y-%m-%dT%H:%M:%SZ"`.
  Add `modifiedTime` (updated at) only when a published post is meaningfully revised.
- Body starts with `# Post title` followed by
  `<PostMeta createdAt={metadata.openGraph.publishedTime} />`
  (publication date and author only; provided globally via `mdx-components.tsx`, no import needed).
  Keep `modifiedTime` in metadata for Open Graph and sitemap; it is not displayed in the meta row.
- Slug: kebab-case folder name
- Editing a post's prose, at any size: first read the Voice and Sources sections of
  `.agents/references/writing-principles.md`. Korean prose also goes through `natural-korean`.

## New Blog Post Workflow

1. Ask for topic/title if not provided, and whether it is a blog post or a note
2. Create branch with short slug from title
3. Create `app/(blog)/<slug>/page.mdx` (or `app/(notes)/<slug>/page.mdx`) following
   the Post Conventions above (`metadata`, `# title`, the `<PostMeta ... />` meta row)
4. Fill in `metadata` (including `openGraph.publishedTime`, ISO 8601 UTC) only
5. No body content or invented outline — leave for jhseo to write

## Conventions

- Commits: Conventional Commits with scopes (e.g., `feat(nav):`)
- Code style is config-driven (`.oxfmtrc.json`/`.oxlintrc.json`) — just run the commands above.
  oxfmt moves side-effect imports (CSS) to the end of the import block; keep CSS imports last.
- Node 26 LTS (`.nvmrc`), Bun 1.5 as package manager (`packageManager`); cold builds download fonts (network)

## Dependency Pins

- `oxlint`, `oxfmt`, and `oxlint-tsgolint` are pinned to exact versions (oxfmt is still
  0.x); bump them together and rerun `lint` and `format:check`.
- `typescript` stays on `^6`: lint no longer depends on it (tsgolint bundles its own
  TypeScript), but Next.js's build-time type check has not been verified on TS 7.
