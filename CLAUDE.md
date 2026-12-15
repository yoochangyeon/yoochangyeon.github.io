# CLAUDE.md

## Project Overview

Korean-language tech blog ("개발하는 유에녹") built on the AstroWind template. Static site using Astro 5 + Tailwind CSS 3, deployed to GitHub Pages via GitHub Actions on push to `main`.

Live site: https://yoochangyeon.github.io

## Commands

| Command | Purpose |
|---|---|
| `npm run dev` | Dev server at localhost:4321 |
| `npm run build` | Production build to `./dist/` |
| `npm run preview` | Preview production build locally |
| `npm run check` | Run all checks (astro + eslint + prettier) |
| `npm run check:astro` | Type checking only |
| `npm run check:eslint` | Lint only |
| `npm run check:prettier` | Format check only |
| `npm run fix` | Auto-fix lint + formatting |

## Architecture

### Configuration System

The site is configured through `src/config.yaml`, which is loaded by a custom Astro integration (`vendor/integration/`). This integration creates a Vite virtual module `astrowind:config` that exposes `SITE`, `I18N`, `METADATA`, `APP_BLOG`, `UI`, and `ANALYTICS` as importable constants throughout the codebase.

Key settings in `src/config.yaml`: site metadata, SEO defaults, blog permalink patterns, Giscus comment system config, and analytics IDs.

### Content & Blog Posts

- Posts live in `src/data/post/` as `.md` or `.mdx` files (NOT in `src/content/` directly)
- Content collection is defined in `src/content/config.ts` using Astro's `glob` loader pointing to `src/data/post`
- Post frontmatter schema: `title` (required), `publishDate`, `updateDate`, `draft`, `excerpt`, `image`, `category`, `tags`, `author`, `metadata`
- Posts with `draft: true` are filtered from production builds
- Post permalink pattern is configured in `src/config.yaml` under `apps.blog.post.permalink` (currently `/%slug%`)
- Blog utility functions in `src/utils/blog.ts` handle fetching, sorting (newest first), and generating static paths

### Routing

- `src/pages/index.astro` - Homepage with profile + latest posts
- `src/pages/[...blog]/` - Blog routes: list/posts (`index.astro`, `[...page].astro`), `[category]/[...page].astro`, `[tag]/[...page].astro`. Route bases (`blog`, `category`, `tag`) come from `apps.blog.*.pathname` in `src/config.yaml`
- `src/pages/category/` - Category listing
- `src/pages/about.astro` - About page
- `src/pages/rss.xml.ts` - RSS feed
- `src/pages/search-index.json.ts` - Search index for client-side search

### Layout Hierarchy

`Layout.astro` (base HTML) -> `PageLayout.astro` / `MarkdownLayout.astro` / `LandingLayout.astro`

### Styling

- Tailwind CSS 3 with `@tailwindcss/typography` plugin
- Dark mode via `class` strategy
- CSS custom properties defined in `src/components/CustomStyles.astro` (colors, fonts for light/dark)
- Font: Inter Variable
- Color variables: `--aw-color-primary`, `--aw-color-secondary`, `--aw-color-accent`, etc.
- Path alias: `~` maps to `src/` (configured in both `tsconfig.json` and `astro.config.ts`)

### Markdown Processing

Custom remark/rehype plugins in `src/utils/frontmatter.ts`:
- `readingTimeRemarkPlugin` - Calculates reading time and injects into frontmatter
- `responsiveTablesRehypePlugin` - Wraps tables in scrollable div
- `lazyImagesRehypePlugin` - Adds `loading="lazy"` to images

### Navigation

Site navigation (header links, footer links, social links) is defined in `src/navigation.ts`.

### Deployment

GitHub Actions workflow (`.github/workflows/deploy.yml`) builds and deploys to GitHub Pages on push to `main`. Uses Node 20. This is the only deploy path: `vercel.json`, `netlify.toml`, `Dockerfile`, `nginx/` are AstroWind template leftovers and are not used.

### Other Files

`scripts/extract-tistory.js`, `migrate-tistory.mjs`, `fix-excerpts.mjs` are one-off Tistory migration scripts. Design and SEO decisions are in `DESIGN_SPEC.md` and `SEO_GUIDE.md`.

## 새 글 쓰기

- File: `src/data/post/<slug>.mdx` (all existing posts are `.mdx`). The slug becomes the URL (`/%slug%`).
- Frontmatter: `title`, `publishDate` (e.g. `2021-04-09T00:00:00Z`), `author: "유창연"`, `category` (one of `Backend`, `Database`, `DevOps`, `Fundamentals`, `Machine Learning`, `Troubleshooting`), `tags` (lowercase, e.g. `["aws", "linux"]`), `draft`.
- Cover image: put files in `src/assets/images/posts/<slug>/` and reference as `image: "~/assets/images/posts/<slug>/image-0.png"`.
- MDX can import components, e.g. `import GitHubCard from '~/components/ui/GitHubCard.astro';`.

## Conventions

- UI language is Korean (i18n language: `ko`)
- ESLint flat config with TypeScript and Astro parsers
- Unused vars prefixed with `_` are allowed
- Prettier for formatting (with `prettier-plugin-astro`)
