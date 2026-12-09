# Content Layer Systems Demo

An Astro site on Cloudflare Workers (https://content.cntmgmt.com) that shows four ways to keep
content in a repository, side by side, and serves as a test site for cntmgmt.

## Content Systems Compared

| System                        | Format           | Admin UI           | Best For                      |
| ----------------------------- | ---------------- | ------------------ | ----------------------------- |
| **Astro content collections** | Markdown         | No (cntmgmt)       | Sites built on Astro          |
| **Keystatic**                 | Markdoc          | Yes (`/keystatic`) | Team content editing          |
| **Velite**                    | Markdown, others | No                 | Custom loaders and transforms |
| **EditorJS** (via Velite)     | JSON blocks      | `/editorjs`        | Block-based, headless content |

Contentlayer was part of the demo until the move from Next.js to Astro (March 2026), and is gone.

## Quick Start

```bash
bun install
bun run dev      # Velite in watch mode plus astro dev, on PORT from .env.development
bun run build    # Velite, then astro build
bun run check    # prettier check, eslint, astro check (what CI runs)
bun run prep     # format and lint fix
```

## Project Structure

```
├── src/
│   ├── content/posts/        # Markdown posts for Astro content collections
│   ├── content.config.ts     # The Astro collections
│   ├── pages/                # index, posts/[id], editorjs, api/editorjs, cntmgmt-preview
│   ├── components/           # HomeView, PostView, EditorJSApp
│   └── lib/                  # posts, keystatic, markdown, schema; cntmgmt/ (vendored helper)
├── content/
│   ├── keystatic/posts/      # Markdoc posts for Keystatic
│   └── velite/               # posts, articles (EditorJS), pages, html, jekyll-posts, config, data, files
├── keystatic.config.ts       # Keystatic schema
├── velite.config.ts          # Velite schema and the EditorJS loader
├── cntmgmt.config.json       # What cntmgmt edits
└── wrangler.toml             # The Worker and its preview deployment
```

## Content Layer Details

### Astro content collections

**Config:** `src/content.config.ts` (schema in `src/lib/schema.ts`)

Posts in `src/content/posts/*.md`, loaded with Astro's `glob` loader and rendered at
`/posts/<id>`. cntmgmt edits them as the "Astro posts" collection, with a live preview (below).

### Keystatic

**Config:** `keystatic.config.ts`

- Visual admin interface at `/keystatic` (under `astro dev` only: it writes local files)
- Git-backed local storage
- Markdoc format with component support
- Field validation and defaults, array fields for tags

### Velite

**Config:** `velite.config.ts`

- Custom EditorJS loader using `defineLoader`
- Image processing with blur placeholders
- Metadata extraction (word count, reading time), table of contents, excerpts
- Computed permalink fields

### EditorJS via Velite

**Files:** `*.editorjs` + `*.meta.json` in `content/velite/articles/`

- Block-based JSON content, turned into HTML at build time with `editorjs-html`
- Companion metadata files for extended fields
- An editor at `/editorjs` (under `astro dev` only)

Supported block types: paragraph, header (H1-H6), code, lists, quotes, images

## Adding New Content

### Astro post

Create `src/content/posts/my-post.md` with the front matter in `src/lib/schema.ts`.

### Keystatic Post

Use the admin UI at `/keystatic`, or create `content/keystatic/posts/my-post.mdoc`:

```markdown
---
title: my-post
publishedDate: 2024-12-28
description: Post description
author: Your Name
featured: false
tags:
  - tag1
  - tag2
---

Your markdoc content here...
```

### Velite Post

Create `content/velite/posts/my-post.md`:

```markdown
---
title: 'My Velite Post'
date: 2024-12-28
description: 'Post description'
author: 'Your Name'
tags: ['velite', 'demo']
cover: ../files/cover.jpeg
---

Your markdown content here...
```

### EditorJS Article

1. Create `content/velite/articles/my-article.editorjs`:

```json
{
  "time": 1735200000000,
  "blocks": [
    {
      "id": "intro",
      "type": "paragraph",
      "data": { "text": "Your content here" }
    },
    {
      "id": "heading",
      "type": "header",
      "data": { "text": "Section Title", "level": 2 }
    }
  ],
  "version": "2.30.7"
}
```

2. Create `content/velite/articles/my-article.meta.json`:

```json
{
  "title": "Article Title",
  "slug": "my-article",
  "description": "Article description",
  "author": "Your Name",
  "array": ["tag1", "tag2"],
  "date": "2024-12-28T10:00:00.000Z",
  "object": { "key": "value" },
  "cover": {
    "src": "/static/cover.jpeg",
    "height": 529,
    "width": 816
  }
}
```

## Tech Stack

- **Astro 7** with the Cloudflare adapter, deployed as a Worker
- **React 19** for the EditorJS island
- **TypeScript 5**, **Tailwind CSS 4**
- **@keystatic/core** and **@keystatic/astro**
- **velite** with **editorjs-html**

## Generated Files

- `.velite/`: Velite's types and data (posts.json, articles.json), gitignored and rebuilt on each build.

## cntmgmt live preview

This site is cntmgmt's test site for the live preview (design 04 paths 1 and 2), with the
`@cntmgmt/astro` helper vendored in `src/lib/cntmgmt/`.

- **Path 1, on the site:** `https://content.cntmgmt.com/cntmgmt-preview/<token>/` (home page)
  and `…/posts/<id>` render the Astro posts (`src/content/posts/*.md`) with the editor's drafts,
  Markdown rendered on request (`src/pages/cntmgmt-preview/[...path].astro`, `src/lib/posts.ts`).
- **Path 2, a separate deployment:** the same site built with `CNTMGMT_PREVIEW_DEPLOYMENT=1`
  renders every page on request: the Worker `content-preview` on
  `https://preview.content.cntmgmt.com/<token>/…` (built with `CLOUDFLARE_ENV=preview`, then
  `wrangler deploy`: the second step of the deploy workflow). Switch `site.preview.url` in `cntmgmt.config.json` to it to test path 2.
- **Velite, Keystatic and the other collections show as built.** They need a build step, so
  their drafts belong to the build preview (path 3), not to these paths.
- Locally: run cntmgmt's stub preview API (`packages/astro/test/stub-server.ts`) and put
  `CNTMGMT_ENDPOINT=http://127.0.0.1:<port>` in `.dev.vars`; `astro preview` serves the built
  Worker (build with `CNTMGMT_PREVIEW_DEPLOYMENT=1 CLOUDFLARE_ENV=preview` for path 2).
- The EditorJS demo and Keystatic's admin write local files, so they work under `astro dev` only;
  the deployed Workers answer 404 for them.

## License

MIT
