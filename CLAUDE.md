# CLAUDE.md — MDN Web Docs Content Repository

This file provides essential context for AI assistants working in this repository.

## What This Repository Is

This is the **mdn/content** repository — the source of all English-language documentation
published at [developer.mozilla.org](https://developer.mozilla.org). Content is written in
Markdown and built using the [Yari](https://github.com/mdn/yari) platform. This repository
does **not** contain the site's frontend code or build infrastructure; it is purely content.

## Repository Layout

```
/
├── files/
│   ├── en-us/                  # All English content (the primary locale)
│   │   ├── _redirects.txt      # URL redirects — never edit manually
│   │   ├── _wikihistory.json   # Legacy wiki history metadata
│   │   ├── web/                # Web platform reference (HTML, CSS, JS, APIs…)
│   │   │   ├── api/            # Web APIs
│   │   │   ├── css/            # CSS reference
│   │   │   ├── html/           # HTML reference
│   │   │   ├── javascript/     # JavaScript reference
│   │   │   ├── http/           # HTTP reference
│   │   │   ├── svg/            # SVG reference
│   │   │   └── …               # Other web technology areas
│   │   ├── learn/              # Learning area / tutorials
│   │   ├── glossary/           # Glossary definitions
│   │   └── mdn/                # MDN project meta documentation
│   └── jsondata/               # Structured JSON data used by the build system
│       ├── GroupData.json
│       ├── InterfaceData.json
│       ├── SpecData.json
│       └── …
├── scripts/
│   ├── front-matter_linter.js  # Validates and auto-fixes front-matter in index.md files
│   └── front-matter_utils.js   # Utilities used by the linter
├── tests/
│   └── front-matter_linter.test.js  # Jest tests for the front-matter linter
├── .github/
│   └── workflows/              # CI workflows (lint, build, PR checks)
├── front-matter-config.json    # JSON schema defining valid front-matter fields/values
├── package.json                # Node.js project config and yarn scripts
├── .markdownlint-cli2.jsonc    # Markdownlint rules
├── .prettierrc.json            # Prettier config
├── .lintstagedrc.json          # Lint-staged hooks (runs on pre-commit)
└── .editorconfig               # Editor formatting baseline
```

Every document in `files/en-us/` is an `index.md` file inside a folder whose path
corresponds to the page's URL slug. Images referenced by a page live alongside the
`index.md` in the same folder.

## Document Structure (index.md)

Each page is an `index.md` file that begins with a YAML **front-matter** block:

```yaml
---
title: JavaScript
slug: Web/JavaScript
page-type: landing-page
status:
  - experimental
browser-compat: javascript.builtins.Array
spec-urls: https://tc39.es/ecma262/
---
```

### Required front-matter fields

| Field | Required | Description |
|-------|----------|-------------|
| `title` | Yes | Page title (max 120 chars), used for SEO and the `<h1>` |
| `slug` | Yes | URL path relative to `/en-US/docs/` |
| `page-type` | Usually | Type of the page (see below) |
| `short-title` | No | Short version for sidebars (max 60 chars) |
| `status` | No | Array: `deprecated`, `experimental`, `non-standard` |
| `browser-compat` | No | BCD key(s) for the compat table |
| `spec-urls` | No | Specification URL(s) |

### Attribute order

Front-matter attributes **must appear in this order** (enforced by the linter):

1. `title`
2. `short-title`
3. `slug`
4. `page-type`
5. `status`
6. `browser-compat`
7. `spec-urls`

### page-type values by slug prefix

The valid `page-type` values depend on the `slug` prefix:

| Slug prefix | Allowed page-types |
|-------------|-------------------|
| `Glossary/` | `glossary-definition`, `glossary-disambiguation` |
| `Learn/` | `guide`, `landing-page`, `learn-topic`, `learn-module`, `learn-module-chapter`, `learn-module-assessment`, `learn-faq` |
| `MDN/` | `landing-page`, `mdn-community-guide`, `mdn-writing-guide` |
| `Web/API/` | `web-api-overview`, `web-api-interface`, `web-api-constructor`, `web-api-instance-method`, `web-api-instance-property`, `web-api-instance-event`, `web-api-static-method`, `web-api-static-property`, `web-api-event`, `web-api-global-function`, `web-api-global-property`, `webgl-extension`, `webgl-extension-method`, `guide`, `landing-page` |
| `Web/CSS/` | `css-property`, `css-function`, `css-at-rule`, `css-at-rule-descriptor`, `css-combinator`, `css-keyword`, `css-media-feature`, `css-module`, `css-pseudo-class`, `css-pseudo-element`, `css-selector`, `css-shorthand-property`, `css-type`, `guide`, `landing-page` |
| `Web/HTML/` | `html-element`, `html-attribute`, `html-attribute-value`, `guide`, `landing-page` |
| `Web/JavaScript/` | `javascript-class`, `javascript-constructor`, `javascript-error`, `javascript-function`, `javascript-global-property`, `javascript-instance-method`, `javascript-instance-accessor-property`, `javascript-instance-data-property`, `javascript-language-feature`, `javascript-namespace`, `javascript-operator`, `javascript-statement`, `javascript-static-method`, `javascript-static-accessor-property`, `javascript-static-data-property`, `guide`, `landing-page` |
| `Web/HTTP/Headers/` | `http-header`, `guide` |
| `Web/HTTP/Status/` | `http-status-code` |
| `Web/HTTP/Methods/` | `http-method` |
| `Web/SVG/` | `svg-element`, `svg-attribute`, `guide`, `landing-page` |

Any slug not covered by a specific prefix accepts: `guide`, `landing-page`, `how-to`,
`tutorial`, `tutorial-chapter`.

## Development Setup

**Requirements:** Node.js ≥ 18.16.0, Yarn 1 (Classic).

```bash
# Install dependencies
yarn

# Start local dev server (live preview at http://localhost:5042/)
yarn start

# Optionally set preferred editor for the "Open in editor" button:
echo 'EDITOR=code' >> .env
```

The `yarn start` command runs an up-to-date check for the `@mdn/yari` package before
starting the server.

## Key yarn Scripts

| Script | Purpose |
|--------|---------|
| `yarn start` | Start local preview server at `http://localhost:5042/` |
| `yarn build` | Full site build (CI use) |
| `yarn lint:md` | Lint all Markdown (markdownlint + prettier) |
| `yarn fix:md` | Auto-fix all Markdown formatting issues |
| `yarn lint:fm` | Lint front-matter across all content files |
| `yarn fix:fm` | Auto-fix front-matter issues |
| `yarn lint:js` | Lint JS files (prettier) |
| `yarn fix:js` | Auto-fix JS files |
| `yarn lint:json` | Lint JSON/JSONC files |
| `yarn lint:yml` | Lint YAML files |
| `yarn test:front-matter-linter` | Run Jest tests for the front-matter linter |
| `yarn content <subcommand>` | Content management tool (move, delete, add-redirect) |
| `yarn filecheck` | Validate images/attachments |

## Content Management Commands

Do **not** manually rename, move, or delete content files. Use the `yarn content` tool:

```bash
# Move a page (and its whole subtree) and auto-update redirects
yarn content move <from-slug> <to-slug> [locale]

# Delete a page (use --recursive for trees) and create a redirect
yarn content delete <slug> [locale] --redirect <redirect-slug-or-url>
yarn content delete <slug> --recursive --redirect <redirect-slug-or-url>

# Add a redirect without moving a file
yarn content add-redirect /en-US/docs/old/path /en-US/docs/new/path

# Fix flaw errors reported by the local preview
yarn content flaws <page_slug>
```

> **Important:** Never edit `files/en-us/_redirects.txt` by hand. Always use
> `yarn content move`, `yarn content delete`, or `yarn content add-redirect`.

> **Important:** Never delete files or folders manually. The `yarn content delete`
> command also updates `_wikihistory.json`.

## Linting and Formatting

Three tools enforce formatting on every commit (via Husky pre-commit + lint-staged):

1. **Markdownlint** (`.markdownlint-cli2.jsonc`) — enforces Markdown style rules
2. **Front-matter linter** (`scripts/front-matter_linter.js`) — validates YAML front-matter
   against the schema in `front-matter-config.json`
3. **Prettier** (`.prettierrc.json`) — formats Markdown (and other files)

The pre-commit hook runs `lint-staged`, which applies all three tools to changed files.
To fix issues manually before committing:

```bash
yarn fix:md   # markdownlint --fix + front-matter linter --fix + prettier
yarn fix:fm   # front-matter linter only
```

### Markdownlint rules summary

Key rules in `.markdownlint-cli2.jsonc`:

- Unordered lists must use `-` (dash) style
- Unordered list indent is 2 spaces
- No hard tabs (2 spaces per tab)
- Line length is **not** enforced
- Ordered lists must use sequential numbering (`1. 2. 3.`)
- Fenced code blocks must specify a language
- Code block style must be fenced (not indented)
- Emphasis uses `_underscores_`, strong uses `**asterisks**`
- No curly quotes (`"` `"` `'` `'`) — use straight quotes
- No non-breaking spaces
- Use em-dash `—` instead of ` -- `
- Internal links must start with `/` (not `en-US/docs/...`)
- No relative paths (`../`) in links
- Do not link to `developer.mozilla.org` (use `/en-US/...` paths instead), except for blog posts
- Spell `email` not `e-mail`; `website` not `web site`

### EditorConfig baseline

All files: 2-space indent, LF line endings, UTF-8, trim trailing whitespace, final newline.
Exception: Markdown files (`*.md`) do **not** trim trailing whitespace (two trailing spaces
create a `<br>`).

## CI Workflows

Pull requests against `main` trigger several checks:

| Workflow | Trigger | What it does |
|----------|---------|--------------|
| `pr-check-lint_content.yml` | PR changing `*.md` or `files/**/*.md` | Runs markdownlint, front-matter linter, prettier; posts inline review suggestions via reviewdog |
| `pr-test.yml` | PR changing `files/en-us/**` | Builds changed pages, checks for flaws, validates attachments; uploads build artifact for preview |
| `pr-check_javascript.yml` | PR changing `*.js` | Runs prettier check |
| `pr-check_json.yml` | PR changing `*.json` | Runs prettier check |
| `pr-check_yml.yml` | PR changing `*.yml` | Runs prettier check |
| `pr-check_redirects.yml` | PR changing `_redirects.txt` | Validates redirects |
| `markdown-lint.yml` | Push to `main` | Full markdownlint run |
| `interfacedata-updater.yml` | Schedule | Auto-updates `InterfaceData.json` |

All CI checks must pass before a PR can be merged. The `BUILD_FLAW_LEVELS` setting in
`pr-test.yml` treats `unsafe_html` as a hard error and all other flaws as warnings.

## Writing Conventions

### Markdown features

- All standard CommonMark Markdown is supported.
- MDN uses macro calls like `{{jsSidebar}}`, `{{Glossary("term")}}`, `{{HTTPMethod("GET")}}`
  — these are processed by the Yari build system and should not be altered without understanding
  their effect.
- Callouts/Notes use `> **Note:**`, `> **Warning:**`, `> **Callout:**` blockquote syntax.
- Code examples must use fenced blocks with a language identifier (e.g., ` ```js `).

### Linking

- Always use root-relative paths: `[text](/en-US/docs/Web/JavaScript)` — never
  `https://developer.mozilla.org/en-US/...` and never relative paths like `../`.
- Exception: MDN blog posts may use absolute `developer.mozilla.org` URLs.

### Adding a new page

1. Create a directory at the appropriate path under `files/en-us/`.
2. Add an `index.md` with valid front-matter (`title`, `slug`, and usually `page-type`).
3. Place any images for the page in the same directory.
4. Verify the page locally with `yarn start`, then click "Show flaws" to catch issues.

### Page title and slug relationship

The `slug` value determines the URL: a document with `slug: Web/JavaScript/Closures` is
served at `/en-US/docs/Web/JavaScript/Closures` and its source lives at
`files/en-us/web/javascript/closures/index.md`.

## Testing

```bash
# Run Jest tests for the front-matter linter
yarn test:front-matter-linter
```

Test fixtures live in `tests/front-matter_test_files/`. Each fixture pair has an invalid
file (e.g., `attribute_order.md`) and a valid reference (e.g., `attribute_order.valid.md`).

## Pull Request Guidelines

- PRs must target the `main` branch.
- Keep each PR focused on a **single logical change** (one topic area or one type of fix).
- Reviewer assignments are handled automatically via CODEOWNERS.
- Do **not** use `git rebase` of `main` over your feature branch — merge instead.
- Do **not** re-open PRs closed by a reviewer.
- After merge, changes are published to the live site within ~24 hours.

## CODEOWNERS / Topic Review Areas

Content areas have designated review owners:

| Content area | Team/reviewers |
|---|---|
| Web accessibility | `@ericwbailey` |
| General learning | `@chrisdavidmills` |
| CSS reference | `@yari-content-css` |
| HTML reference | `@yari-content-html` |
| JavaScript reference | `@yari-content-javascript` |
| Web API reference | `@yari-content-web-api` |
| HTTP reference | `@yari-content-http` |
| SVG reference | `@yari-content-svg` |
| Mozilla Add-ons | `@yari-content-mozilla-add-ons` |
| MDN meta docs | `@yari-content-mdn` |
| Everything else | `@core-yari-content` |

## Common Pitfalls for AI Assistants

- **Never edit `_redirects.txt` directly.** Always use `yarn content` commands.
- **Never delete files or folders manually.** Use `yarn content delete`.
- **Front-matter attribute order matters** — the linter enforces the order shown above.
- **The `page-type` value must match the slug prefix** — wrong values fail CI.
- **Links must use root-relative `/en-US/docs/...` paths**, not `developer.mozilla.org` URLs.
- **Fenced code blocks must declare a language** — bare ` ``` ` blocks fail markdownlint.
- **Do not use curly/smart quotes** in Markdown text; use straight ASCII quotes.
- **Do not use `--`** in prose; use the em-dash `—` instead.
- **Do not run `git add .` blindly** — this repository has no `.env` file risk but large
  binary blobs should be avoided; prefer adding specific file paths.
- **The `short-title` field is optional** but when present must be ≤ 60 characters.
- **`spec-urls` must be valid URIs** (the JSON schema enforces `format: uri`).
