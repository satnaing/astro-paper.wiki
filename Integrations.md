# Integrations

## Table of Contents

- [Giscus comments](#giscus-comments)
- [LaTeX equations (KaTeX)](#latex-equations-katex)
- [Mermaid diagrams](#mermaid-diagrams)
- [Google Analytics](#google-analytics)

## Giscus Comments

[Giscus](https://giscus.app/) enables comments on static sites backed by GitHub Discussions. The demo post [How to integrate Giscus comments into AstroPaper](https://astro-paper.pages.dev/posts/how-to-integrate-giscus-comments/) walks through the setup in more detail.

### Prerequisites

- The repository must be **public**
- The [Giscus GitHub App](https://github.com/apps/giscus) must be installed on the repository
- GitHub **Discussions** must be enabled for the repository

### Option 1: Simple script tag

1. Go to [giscus.app](https://giscus.app/), configure your settings, and copy the generated `<script>` tag.

2. Open `src/custom/PostEnd.astro` and paste the script tag below its frontmatter. AstroPaper renders this file on every post page, right after the share links, and theme updates never change it. Add `data-astro-rerun`: AstroPaper uses Astro's client-side routing, so without it the comments only load on the first post you open.

```astro
---
// ...
---

<script
  src="https://giscus.app/client.js"
  data-repo="your-username/your-repo"
  data-repo-id="YOUR_REPO_ID"
  data-category="YOUR_CATEGORY"
  data-category-id="YOUR_CATEGORY_ID"
  data-mapping="pathname"
  data-strict="0"
  data-reactions-enabled="1"
  data-emit-metadata="0"
  data-input-position="bottom"
  data-theme="preferred_color_scheme"
  data-lang="en"
  crossorigin="anonymous"
  async
  data-astro-rerun
></script>
```

On versions before v7.2.0 (no `src/custom/` folder), paste it after `<ShareLinks />` in `src/pages/posts/[...slug]/index.astro` instead.

This approach uses a static theme (`preferred_color_scheme`), which means Giscus will follow the OS preference but won't sync with AstroPaper's manual theme toggle.

### Option 2: React component with theme sync

This approach keeps Giscus in sync with AstroPaper's theme, whether it changes from the theme button or the OS setting.

**1. Install dependencies:**

```bash
pnpm astro add react
pnpm add @giscus/react
```

On v6 and v7.0.0, adding React makes `astro check` fail in the OG image routes ([#658](https://github.com/satnaing/astro-paper/issues/658)). Add `key: null` to the root object passed to `satori(...)` in `src/pages/og.png.ts` and `src/pages/posts/[...slug]/index.png.ts`. It's already fixed on `main`.

**2. Create `src/components/Comments.tsx`:**

AstroPaper sets the current theme as `data-theme` on the `<html>` element. The component watches that attribute with a `MutationObserver` and passes the matching theme to Giscus.

```tsx
import Giscus, { type GiscusProps, type Theme } from "@giscus/react";
import { useEffect, useState } from "react";

const GISCUS: GiscusProps = {
  repo: "your-username/your-repo",
  repoId: "YOUR_REPO_ID",
  category: "YOUR_CATEGORY",
  categoryId: "YOUR_CATEGORY_ID",
  mapping: "pathname",
  reactionsEnabled: "0",
  emitMetadata: "0",
  inputPosition: "bottom",
  lang: "en",
  loading: "lazy",
};

interface CommentsProps {
  lightTheme?: Theme;
  darkTheme?: Theme;
}

export default function Comments({
  lightTheme = "light",
  darkTheme = "dark",
}: CommentsProps) {
  const [theme, setTheme] = useState(
    () => document.documentElement.dataset.theme
  );

  useEffect(() => {
    const root = document.documentElement;
    const observer = new MutationObserver(() => {
      setTheme(root.dataset.theme);
    });

    observer.observe(root, { attributeFilter: ["data-theme"] });

    return () => observer.disconnect();
  }, []);

  return (
    <div className="mt-8">
      <Giscus theme={theme === "dark" ? darkTheme : lightTheme} {...GISCUS} />
    </div>
  );
}
```

Don't set `theme` in `GISCUS`: it overrides the `lightTheme` and `darkTheme` props.

**3. Add it to `src/custom/PostEnd.astro`** (instead of the Option 1 script):

```astro
---
// ...
import Comments from "@/components/Comments";
// ...
---

<Comments client:only="react" />
```

On versions before v7.2.0 (no `src/custom/` folder), add the import and `<Comments client:only="react" />` after `<ShareLinks />` in `src/pages/posts/[...slug]/index.astro` instead.

## LaTeX Equations (KaTeX)

AstroPaper supports LaTeX math via [KaTeX](https://katex.org/) using remark/rehype plugins.

**1. Install the plugins:**

```bash
pnpm add rehype-katex remark-math katex@^0.16
```

`rehype-katex` renders equations with KaTeX 0.16, so `katex` is pinned to the same version. This keeps the KaTeX CSS from step 3 in sync with the HTML it styles.

**2. Update `astro.config.ts`:**

```ts
import remarkMath from "remark-math";
import rehypeKatex from "rehype-katex";

export default defineConfig({
  markdown: {
    processor: unified({
      remarkPlugins: [remarkMath], // add this
      rehypePlugins: [
        rehypeHeadingIds,
        rehypeInlineToc,
        rehypeCallouts,
        rehypeTableWrapper,
        rehypeKatex, // add here
      ],
    }),
    // ...
  },
});
```

**3. Import the KaTeX CSS in `src/custom/Head.astro`**, which renders on every page:

```astro
---
// ...
import "katex/dist/katex.min.css";
// ...
---
```

The CSS and its fonts are bundled with your site at build time, so there's no CDN link to keep up to date.

**4. Give block equations the theme's text color**, in the same file. Without it, they keep the Tailwind Typography default color, which is hard to read in dark mode.

```astro
---
// ...
import "katex/dist/katex.min.css";
// ...
---

<style is:global>
  .app-prose .katex-display {
    color: var(--foreground);
  }
</style>
```

This is plain CSS on purpose: Tailwind's `@apply` doesn't work inside a component's `<style>` without extra setup.

On versions before v7.2.0 (no `src/custom/` folder), put the import and the `<style is:global>` block in `src/layouts/Layout.astro` instead.

**Usage in posts:**

Inline math (wrapped in `$...$`):

```md
The quadratic formula is $x = \frac{-b \pm \sqrt{b^2 - 4ac}}{2a}$.
```

Block math (wrapped in `$$...$$`):

```md
$$
\int_{-\infty}^{\infty} e^{-x^2} dx = \sqrt{\pi}
$$
```

## Mermaid Diagrams

[Mermaid](https://mermaid.js.org/) renders flowcharts, sequence diagrams, ER diagrams and more from fenced code blocks.

Mermaid is not bundled with AstroPaper. It is a large client-side library — the rendering engine and its layout dependencies add well over a megabyte of JavaScript to a build — and most blogs never draw a diagram. Adding it per-site keeps that cost with the sites that actually want it. The setup below is three small edits.

### 1. Install

```bash
pnpm add astro-mermaid mermaid
```

`astro-mermaid` handles the markdown transform and theme syncing. `mermaid` is its peer dependency and does the actual rendering.

### 2. Register the integration

In `astro.config.ts`, import it and place it **first** in `integrations`, before `mdx()`:

```ts
import mermaid from "astro-mermaid";

export default defineConfig({
  integrations: [
    mermaid({
      theme: "default", // light-mode theme; dark mode switches automatically
      autoTheme: true,
      enableLog: false, // silence per-diagram console.log output
    }),
    mdx(),
    sitemap({
      /* ... */
    }),
  ],
  // ...
});
```

Order matters: the integration has to transform mermaid code blocks before other markdown-processing integrations see them.

You do **not** need to touch `markdown.syntaxHighlight` — the integration excludes the `mermaid` language from Shiki on its own. It also works with AstroPaper's `markdown.processor: unified({ ... })` setup; leave that as it is.

### 3. Exclude diagrams from the copy-code button

**This step is required.** AstroPaper attaches a "Copy" button to every `<pre>` on a post page. Mermaid diagrams are also rendered from a `<pre>`, and the button's text gets appended to the element *before* Mermaid reads its source — so Mermaid parses the word `Copy` as diagram syntax and draws a stray extra node in your diagram.

In `src/pages/posts/[...slug]/index.astro`, narrow the selector inside `attachCopyButtons()`:

```js
function attachCopyButtons() {
  const copyButtonLabel = "Copy";

  // was: document.querySelectorAll("pre")
  const codeBlocks = Array.from(
    document.querySelectorAll("pre:not(.mermaid)")
  );

  // ...
}
```

### Usage

Write a fenced code block tagged `mermaid`:

````md
```mermaid
graph LR;
    A[Start] --> B(Process);
    B --> C{Decision};
    C -->|Yes| D[End];
    C -->|No| B;
```
````

This works in both `.md` and `.mdx` posts, and alongside MDX expressions and components in the same file.

All Mermaid diagram types are supported — flowcharts, sequence, class, state, ER, gantt, pie, mindmaps, timelines, and so on. See the [Mermaid docs](https://mermaid.js.org/intro/) for the syntax.

### Notes

**Diagrams are loaded lazily.** The integration checks for `pre.mermaid` on the page before importing Mermaid, so posts without diagrams download roughly 6 KB of glue code and nothing else. Only pages that actually contain a diagram pull in the full library.

**Theme switching re-renders diagrams.** Mermaid bakes colours into the generated SVG, so every toggle of the theme button re-renders each diagram on the page from source. That is fine for a post with one or two diagrams, but a page with many large diagrams will feel sluggish on toggle. This is inherent to client-side Mermaid rather than specific to this integration.

**To show raw Mermaid syntax** instead of a rendered diagram — for example, in a post explaining how to write Mermaid — tag the block `text` rather than `mermaid`:

````md
```text
graph LR;
    A[Start] --> B(Process);
```
````

**Verified with** `astro-mermaid` 2.1.0, `mermaid` 11.16.0, on AstroPaper v6.1.0 / Astro 7, in both `.md` and `.mdx` posts.

## Google Analytics

AstroPaper does not include Google Analytics by default. The recommended approach is to use Astro's [Partytown integration](https://docs.astro.build/en/guides/integrations-guide/partytown/) to run analytics in a web worker (avoids blocking the main thread).

**1. Install Partytown:**

```bash
pnpm astro add partytown
```

**2. Add the GA script to `src/custom/Head.astro`**, below its frontmatter. AstroPaper renders this file at the end of `<head>` on every page.

```astro
---
// ...
---

<script
  type="text/partytown"
  src="https://www.googletagmanager.com/gtag/js?id=G-XXXXXXXXXX"
></script>
<script type="text/partytown">
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());
  gtag('config', 'G-XXXXXXXXXX');
</script>
```

Replace `G-XXXXXXXXXX` with your Google Analytics Measurement ID. On versions before v7.2.0 (no `src/custom/` folder), put the scripts inside `<head>` in `src/layouts/Layout.astro` instead.

**3. Configure Partytown in `astro.config.ts`:**

```ts
import partytown from "@astrojs/partytown";

export default defineConfig({
  integrations: [
    partytown({ config: { forward: ["dataLayer.push"] } }),
    // ...
  ],
});
```
