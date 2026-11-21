# Upgrading

## Table of Contents

- [Updating npm dependencies](#updating-npm-dependencies)
- [Updating the AstroPaper template](#updating-the-astropaper-template)
- [Version history](#version-history)

## Updating npm Dependencies

Use [npm-check-updates](https://www.npmjs.com/package/npm-check-updates) for a controlled upgrade process.

**1. Install globally:**

```bash
npm install -g npm-check-updates
```

**2. Check available updates:**

```bash
ncu
```

**3. Apply patch updates (safest):**

```bash
ncu -u --target patch
pnpm install
```

**4. Apply minor updates (usually safe — check release notes):**

```bash
ncu -i --target minor
pnpm install
```

**5. Check remaining major updates:**

```bash
ncu -i
```

Major version updates (e.g. Astro v5 → v6) are likely to include breaking changes. Read the release notes for each package before upgrading. After each batch of updates, run `pnpm build` to verify nothing broke.

## Updating the AstroPaper Template

When AstroPaper releases a new version, you may want to pull in the upstream changes. There are two approaches:

### Option A: Manual file replacement

Compare the release diff on GitHub and manually copy changed files into your project. Skip files you've customized:

- `src/content/posts/` — your blog posts
- `astro-paper.config.ts` — your site config
- `src/content/pages/about.md` — your About page
- `src/styles/theme.css` — if you've customized colors
- `src/custom/` — your own head tags, scripts and post-page widgets (v7.2.0+)
- `public/` — your assets

This is tedious but safe if you have many customizations.

### Option B: Git merge from upstream

> Only do this if you are comfortable resolving merge conflicts.

**1. Add AstroPaper as a remote:**

```bash
git remote add astro-paper https://github.com/satnaing/astro-paper.git
```

**2. Create a branch for the update:**

```bash
git checkout -b update/astro-paper-vX
```

**3. Pull the latest changes:**

```bash
git pull astro-paper main
```

If you see `fatal: refusing to merge unrelated histories`:

```bash
git pull astro-paper main --allow-unrelated-histories
```

**4. Resolve conflicts** — keep your content, config, styles and `src/custom/`; accept upstream changes for components, layouts, and utilities.

**5. Test thoroughly:**

```bash
pnpm build && pnpm preview
```

**6. Merge to main once satisfied.**

## Version History

### v7.2.1 (2026-11-21)

- Smooth scrolling respects reduced motion. In-page links, the table of contents, Back to top and the skip link now jump straight to their target when reduced motion is on in the OS.
- Content in `src/custom/PostEnd.astro` stays out of search. Before, text like an author bio was indexed with every post, so a search for it matched all of them.
- **To upgrade from v7.2:** copy the theme's `src/layouts/Layout.astro`, `src/components/Header.astro` and `src/pages/posts/[...slug]/index.astro`. If you've edited them, make the changes by hand: on `<html>` in `Layout.astro`, change `scroll-smooth` to `motion-safe:scroll-smooth`. In `Header.astro`'s skip link script, change `target.scrollIntoView({ behavior: "smooth" })` to `target.scrollIntoView()`. In the post page, wrap `<PostEnd {post} />` in `<div data-pagefind-ignore>`.

### v7.2.0 (2026-11-15)

- New `src/custom/` folder: three empty components the theme always renders, for your own code. `Head.astro` renders at the end of `<head>` and `BodyEnd.astro` at the end of `<body>`, on every page. `PostEnd.astro` renders on post pages after the share links, and gets the `post`. They render nothing until you add something, so your site's output doesn't change. See [Custom slots](Customization#custom-slots).
- **To upgrade from v7.1:** copy the `src/custom/` folder and the theme's `src/layouts/Layout.astro` and `src/pages/posts/[...slug]/index.astro`. If you've edited those two files, add the imports and the `<CustomHead />`, `<CustomBodyEnd />` and `<PostEnd />` lines from this release by hand.
- `src/custom/` is yours from now on: AstroPaper won't change, move or rename these files. If you've added code to theme files (analytics in `Layout.astro`, comments in the post page), moving it to these slots makes the next update easier. The [Integrations](Integrations) recipes now use them.
- **Heads-up, `@astrojs/mdx` 8:** nothing changes if your `astro.config.ts` calls `mdx()` with no options, like the theme's. If you pass `remarkPlugins`, `rehypePlugins` or `extendMarkdownConfig: false` to `mdx()`, remove them, or `.mdx` posts lose callouts, table wrappers and the inline table of contents.

### v7.1.0 (2026-11-06)

- Posts with 2 or more `h2`/`h3` headings get a table of contents on upgrade: beside the post from 1280px, behind a floating button below that. Turn it off with `features.toc: false`, or per post with `hideToc: true`.
- **Deprecated, removed in v8:**
  - The `## Table of contents` heading in posts. With the theme's current `astro.config.ts`, the build warns about posts that still have it. Remove the heading. The warning may miss some: a heading written with underlines or emphasis (`## **Table of contents**`), and any heading in `src/content/pages/`.
  - The `remark-toc` and `remark-collapse` packages. The theme no longer uses them, but they stay installed so a customised `astro.config.ts` importing them still builds. Until you remove them, a post with that heading shows both tables of contents. To fix that, copy `markdown.processor` and its imports from the theme's `astro.config.ts`, which replaces both plugins.
  - Leaving out the new `post.tableOfContents` and `a11y.skipTableOfContents` labels in a locale file. Missing labels show in English until v8, when they become required.
- **Known limits:**
  - In a post that still has the `## Table of contents` heading:
    - With JavaScript off, its list is hidden.
    - With `features.toc: false`, its list leaves out an `h1` in the post body.
    - Removing the heading from the table of contents relies on Astro's non-public `file.data.astro.headings`. If a later Astro changes that, the side table of contents could show a dead "Table of contents" link.
  - Without popover support (Safari before 17), the floating button does nothing below 1280px.
  - Widening the window past the floating button's range closes its open list, and keyboard focus moves to the page body.

### v7.0.0 (2026-10-30) — Breaking changes

**Breaking changes:**

- Node.js ≥ 22.23.4 is required (Astro 7.4). Check your host's Node version too, eg: `NODE_VERSION=24` on Cloudflare Pages
- Astro v7 strips whitespace between inline elements by default (`compressHTML: 'jsx'`). Add `{" "}` where spaces go missing in your own components
- Astro's new compiler fails the build on unclosed HTML tags

See Astro's [v7 upgrade guide](https://docs.astro.build/en/guides/upgrade-to/v7/) for the full list.

**Fixes:**

- Prev/next post links point the right way
- Markdown table column alignment
- Skip-to-content moves focus to the main content
- Duplicate `view-transition-name` when posts share the same title

### v6.1.0 (2026-06-06)

- Added callout support (Obsidian-style, via `rehype-callouts`)
- Added accessible image lightbox for post images
- Fixed post title sanitization for view transition names
- Fixed RSS link
- Various bug fixes

### v6.0.0 (2026-05-17) — Breaking changes

**Breaking changes:**

- User configuration moved to `astro-paper.config.ts`; `src/config.ts` is now internal only
- Blog content moved from `src/data/blog/` to `src/content/posts/`
- Pages content moved to `src/content/pages/`

**New features:**

- Typed user-facing configuration with `defineAstroPaperConfig()`
- MDX support
- Pagefind static full-text search
- Archives page
- Table of contents (collapsible)
- Share links on post pages
- "Edit page" link
- "Back" button on posts
- Per-post timezone support
- RTL language direction support
- Shiki code transformers (diff, highlight, word highlight, filename)
- Astro Fonts API integration (Google Sans Code)
- Base path support
- Upgraded to Astro v6

### v5.x (2025)

- Added Shiki transformers for enhanced code blocks
- Added sitemap and RSS improvements
- Various accessibility and style fixes

### v4.x (2024)

- Added MDX support (v4.0)
- Dynamic OG image generation
- VS Code snippets
- GitHub Actions for date automation

### v3.x (2023)

- Added search (fuzzy search with Fuse.js, later replaced by Pagefind in v6)
- Added sitemap integration
- Performance improvements

### v2.x (2023)

- Draft post support
- Pagination
- Tag system improvements

### v1.x (2022)

- Initial release with core blog functionality
- Light/dark mode
- RSS feed
- Dynamic OG image generation (v1.4.0)
