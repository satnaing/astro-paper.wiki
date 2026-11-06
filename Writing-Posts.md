# Writing Posts

## Table of Contents

- [Creating a post file](#creating-a-post-file)
- [Subdirectory organization](#subdirectory-organization)
- [Frontmatter reference](#frontmatter-reference)
- [Sample frontmatter](#sample-frontmatter)
- [Table of contents](#table-of-contents-in-posts)
- [Headings](#headings)
- [Callouts](#callouts)
- [Tables](#tables)
- [Syntax highlighting](#syntax-highlighting)
- [Images](#images)
- [VS Code snippets](#vs-code-snippets)

## Creating a Post File

Create a `.md` or `.mdx` file inside `src/content/posts/`. The filename becomes part of the post URL.

```bash
src/content/posts/my-first-post.md  →  /posts/my-first-post
```

MDX (`.mdx`) files support importing and using Astro/React components inside the content.

## Subdirectory Organization

You can organize posts into subdirectories. The subdirectory name becomes part of the URL:

```bash
src/content/posts/my-post.md             →  /posts/my-post
src/content/posts/2025/my-post.md        →  /posts/2025/my-post
src/content/posts/_2026/my-post.md       →  /posts/my-post  (underscore prefix strips segment)
src/content/posts/docs/_legacy/guide.md  →  /posts/docs/guide
src/content/posts/Example Dir/Post.md    →  /posts/example-dir/post
```

**Underscore prefix:** Directories prefixed with `_` are excluded from routing. The subdirectory segment is dropped from the URL. Use this to group posts by year or category without affecting URLs, or to store draft files out of the way.

## Frontmatter Reference

Frontmatter is YAML at the top of the file, between `---` delimiters.

| Field          | Type                   | Required | Default                   | Description                                                                                            |
| -------------- | ---------------------- | -------- | ------------------------- | ------------------------------------------------------------------------------------------------------ |
| `title`        | `string`               | Yes      | —                         | Post title. Used as the `<h1>` heading and in meta tags.                                               |
| `description`  | `string`               | Yes      | —                         | Short post description. Used in post excerpts and SEO meta.                                            |
| `pubDatetime`  | `Date` (ISO 8601)      | Yes      | —                         | Publication date and time in ISO 8601 format.                                                          |
| `modDatetime`  | `Date` (ISO 8601)      | No       | `null`                    | Last modified date. Only add when the post has been edited after publication.                          |
| `author`       | `string`               | No       | `site.author`             | Post author name. Overrides the global default.                                                        |
| `featured`     | `boolean`              | No       | `false`                   | Display this post in the "Featured" section on the home page.                                          |
| `draft`        | `boolean`              | No       | `false`                   | Mark as draft. Draft posts are not included in the build output.                                       |
| `tags`         | `string[]`             | No       | `["others"]`              | Array of tags for the post.                                                                            |
| `ogImage`      | `string` or image path | No       | dynamic or `site.ogImage` | OG image for social sharing. Can be a relative image path (processed by Astro) or a remote URL string. |
| `canonicalURL` | `string`               | No       | auto                      | Absolute canonical URL for duplicate-content scenarios (e.g. cross-posting).                           |
| `hideEditPost` | `boolean`              | No       | `false`                   | Hide the "Edit page" link for this specific post, overriding the global `features.editPost` config.    |
| `hideToc`      | `boolean`              | No       | `false`                   | Hide the table of contents on this post. Can't turn it on when `features.toc` is `false`.              |
| `timezone`     | `string`               | No       | `site.timezone`           | IANA timezone for this post's date display. Overrides the global `site.timezone` for this post only.   |

Only `title`, `description`, and `pubDatetime` are required.

> **Tip:** Get an ISO 8601 datetime string by running `new Date().toISOString()` in the browser console.

> **Scheduling:** A `pubDatetime` in the future hides the post from all listings until it's due. Publishing is **day-granular** — the post appears on the calendar day its byline shows, in `site.timezone`, not at the time of day in `pubDatetime`. It also needs a build to run on that day. See [Scheduled posts](Configuration#scheduled-posts).

## Sample Frontmatter

```yaml
---
title: My Example Post
description: A short description of what this post is about.
pubDatetime: 2025-06-01T10:00:00Z
modDatetime: 2025-06-05T08:30:00Z
author: Your Name
featured: false
draft: false
tags:
  - tutorial
  - astro
ogImage: ../../assets/images/my-post-cover.jpg
canonicalURL: https://yourotherblog.com/original-post
---
```

## Table of Contents in Posts

A post with 2 or more `h2`/`h3` headings gets a table of contents automatically, so you don't need to add anything. Set `hideToc: true` in the frontmatter to hide it on one post.

Older versions added one only where a post had a `## Table of contents` heading. That heading is deprecated and stops working in v8, so you can remove it from your posts.

## Headings

The post `title` from frontmatter serves as the `<h1>`. Use `h2` through `h6` (`##` to `######`) for all headings inside the post body. This is not enforced but is recommended for visual consistency, accessibility, and SEO.

## Callouts

AstroPaper supports callouts via `rehype-callouts` (Obsidian-style syntax), available since v6.1.

```md
> [!NOTE]
> Supplementary information.

> [!TIP]
> Helpful advice.

> [!WARNING]
> Something that could go wrong.

> [!DANGER]
> Serious risk.

> [!INFO]
> Neutral context.

> [!SUCCESS]
> Confirmation that something worked.
```

### Collapsible callouts

Add `-` after the type to collapse by default, or `+` to expand but allow collapsing:

```md
> [!WARNING]- Collapsed by default
> This content is hidden until expanded.

> [!TIP]+ Expanded, but collapsible
> Starts open and can be collapsed.
```

### Custom titles

```md
> [!NOTE] Did you know?
> The text after the type becomes the callout heading.
```

Full list of supported types: `NOTE`, `ABSTRACT`, `INFO`, `TODO`, `TIP`, `SUCCESS`, `QUESTION`, `WARNING`, `FAILURE`, `DANGER`, `BUG`, `EXAMPLE`, `QUOTE`. Many accept aliases (e.g. `HINT` for `TIP`, `CAUTION` for `WARNING`).

## Tables

Write tables with normal Markdown syntax. On small screens, a table wider than the post scrolls sideways inside its own box, so the page itself doesn't. Keyboard users can Tab to the table and scroll it with the arrow keys.

### `ResponsiveTable` (MDX only)

In `.mdx` posts, you can wrap a table in the `ResponsiveTable` component to change its style. It also keeps the table at least `36rem` wide, so columns don't get squeezed on small screens (the table scrolls instead).

```mdx
import ResponsiveTable from "@/components/ResponsiveTable.astro";

<ResponsiveTable variant="striped">

| Name | Description |
| ---- | ----------- |
| Foo  | Lorem ipsum |
| Bar  | Dolor sit   |

</ResponsiveTable>
```

Variants:

- no `variant`: default borders
- `minimal`: no borders
- `striped`: every other row tinted
- `striped-minimal`: every other row tinted, no borders

## Syntax Highlighting

AstroPaper uses [Shiki](https://shiki.style/) with the `min-light` (light) and `night-owl` (dark) themes. The following transformers are active:

- **Filename/title label** — add `file="filename"` to a code fence:

  ````md
  ```ts file="src/config.ts"
  const x = 1;
  ```
  ````

- **Highlighted lines** — `// [!code highlight]` on a line
- **Diff lines** — `// [!code ++]` and `// [!code --]`
- **Word highlights** — `// [!code word:text]`

## Images

### Option 1: `src/assets/` (recommended)

Images in `src/assets/` are processed and optimized by Astro's Image Service.

```md
![alt text](@/assets/images/example.jpg)

<!-- or relative path -->

![alt text](../../assets/images/example.jpg)
```

> **Note:** `<img>` tags and the `<Image>` component do not work in plain `.md` files. Use MDX if you need component-based images with custom styles.

### Option 2: `public/`

Images in `public/` are served as-is without optimization. Use absolute paths:

```md
![alt text](/assets/images/example.jpg)
```

### OG image recommendations

The recommended OG image size is **1200×640 px**. Compress images before adding them (tools: [TinyPNG](https://tinypng.com/), [TinyJPG](https://tinyjpg.com/)).

If no `ogImage` is specified in frontmatter, AstroPaper generates one dynamically (when `features.dynamicOgImage` is enabled).

## VS Code Snippets

AstroPaper ships with workspace snippets in `.vscode/astro-paper.code-snippets`:

- **`frontmatter`** — inserts the recommended frontmatter block
- **`template`** — inserts a basic post template including a TOC heading

These are automatically available when you open the project in VS Code or Cursor.
