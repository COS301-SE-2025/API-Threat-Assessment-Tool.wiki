# AT-AT Docs — Wiki 


## 1-Home 

**What this is**

AT-AT’s documentation site is a static site built with **Astro (Starlight)** and deployed to **Cloudflare Pages**. Content is written in Markdown/MDX, builds to `dist/`, and is deployed manually for now via Wrangler CLI.

**Working directory**

All commands assume you are on the **`documentation`** branch and inside the **`documentation/`** folder:

```bash
git checkout documentation
cd documentation
```

---

**Sections**

* Local dev: see **2) Getting Started**
* Writing pages: see **3) Writing Pages**
* Manual deployment: see **4) Deployment (Manual)**
* CI/CD (placeholder): see **5) Coming Soon — CI/CD**
* Style & structure: see **6) Style Guide**
* Troubleshooting: see **7) Troubleshooting**

---

## 2-Getting Started — Local Development

### Prerequisites

* **Node.js** ≥ 18.x (LTS recommended)
* **pnpm** ≥ 8.x
  Install: `npm i -g pnpm`

### Install & run (from the `documentation/` folder)

```bash
# Ensure branch and folder
git checkout documentation
cd documentation

# Install dependencies
pnpm install

# Start dev server (hot reload)
pnpm dev

# Build static site to dist/
pnpm build

# Preview the built site
pnpm preview
```

**Dev URL**: `http://localhost:4321` (Astro default).

**Build output**: `dist/` (ignored by Git).

### Repo layout (inside `documentation/`)

```
astro.config.mjs                 # Starlight config (sidebar, site title, GitHub link)
src/content/docs/index.mdx       # Splash home page
src/content/docs/reference/      # Main docs; sidebar autogenerates under “Requirements”
src/content/docs/guides/         # Optional guide pages
public/images/                   # Static assets referenced as /images/...
```

> The sidebar autogenerates from `src/content/docs/reference/` via `astro.config.mjs`.

---

## 3-Writing Pages — Content Structure & Frontmatter


### Create a new page

1. Choose a folder:

   * `src/content/docs/reference/` (appears under the **Requirements** sidebar group)
   * `src/content/docs/guides/` (optional, currently not in use)
2. Create `my-page.md` or `index.mdx`.
3. Add frontmatter, then write content.

### Frontmatter (common)

```yaml
---
title: "Page Title"
description: "One-sentence summary."
---

```

### Authoring

* Start headings at `##` (title is rendered from frontmatter).
* Use fenced code blocks (`bash, `ts).
* Images in `public/images/` and referenced as `/images/...`.
* Use relative links between pages.

### Sidebar

* Files in `reference/` show automatically.
* Use `sidebar.order` to adjust order if needed.

---

title: "Page Title"
description: "One-sentence summary for SEO and sidebar hover."

# Optional per-page controls

sidebar:
label: "Short label"
order: 10

draft: false           # set true to hide until ready
editUrl: "[https://github.com/COS301-SE-2025/API-Threat-Assessment-Tool/edit/main/src/content/docs/reference/my-page.md](https://github.com/COS301-SE-2025/API-Threat-Assessment-Tool/edit/main/src/content/docs/reference/my-page.md)"
---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

````

### Authoring tips

- Start headings at `##` (Starlight renders the page title automatically from frontmatter).
- Keep sections short; use tables and lists where clear.
- Use fenced code blocks with language hints (```bash, ```ts).
- Place images in `public/images/` and reference with `/images/...`.
- Cross-link with relative paths, e.g., `[Install](../reference/install/)`.

### Sidebar organization

- Files in `src/content/docs/reference/` show under **Requirements** automatically.
- Use `sidebar.order` to nudge ordering if needed.

---
# Required basics

title: "Page Title"
description: "One-sentence summary for SEO and sidebar hover."

# Optional: control page behavior
sidebar:
  label: "Short label in the sidebar"   # falls back to title
  order: 3                               # lower shows first
  collapsed: false                       # if section grouping is used

toc:                                     # in-page table of contents
  minHeadingLevel: 2
  maxHeadingLevel: 4

draft: false                             # true = hide from prod
editUrl: "https://github.com/<org>/<repo>/edit/main/src/content/docs/.../index.mdx"

# Optional: banners, hero blocks, badges (if theme supports)
# banner:
#   content: "New: Demo 4 report format!"
# hero:
#   tagline: "Scan APIs. Catch threats."
#   actions:
#     - text: "Get started"
#       link: "/getting-started/"
---
````

### Authoring tips

* **Headings**: Start with a single `#` for the page title (Auto-rendered by theme). Use `##`, `###`, etc., for sections.
* **Short sections**: Prefer many short sections over long walls of text.
* **Code blocks**: Use fenced blocks with language hints, e.g., ` ```bash ` or ` ```ts `.
* **Cross-links**: Use relative links, e.g., `[Deploy](../deployment/)`.
* **Images**: Put assets in `public/` and reference with root paths, e.g., `![Alt](/images/…png)`.
* **MDX components**: If the site includes React/Vue components, import at top of the file and use inline.

### Sidebar organization

* Use `sidebar.label` and `sidebar.order` per page for simple control.
* For larger sites, there may be a central sidebar config in `astro.config.mjs` or theme config; follow that file’s examples.

---

## 4) Deployment (Manual) — Wrangler Pages CLI

### One-time project creation (only if not already created)

```bash
git checkout documentation
cd documentation
pnpx wrangler login
pnpx wrangler pages project create AT-ATDocs
```

### Build & deploy (manual)

```bash
git checkout documentation
cd documentation

# Build the site (outputs to dist/)
pnpm build

# Deploy dist/ to Cloudflare Pages
pnpx wrangler pages deploy dist --project-name=AT-ATDocs
```

**Notes**

* Ensure `dist/` exists (run `pnpm build` first).
* Wrangler will print preview and production URLs.
* Deploy runs from the `documentation/` folder.

---

## 5) Coming Soon — CI/CD

CI/CD is not configured yet. Once finalized, this section will document the workflow for building and publishing `documentation/dist/` to Cloudflare Pages on merges to `main`.

---

## 6) Style Guide — Writing Conventions

**Voice & tone**

* Clear, concise, and task-focused.

**Headings**

* One page title via frontmatter; use `##`, `###` for sections.

**Code**

* Provide copy-pasteable blocks with language hints.

**Links**

* Use relative links within docs; meaningful link text.

**Images**

* Keep small where possible; include alt text.

**Frontmatter**

* Always include `title` and `description`.

---

## 7) Troubleshooting — Common Issues

**`pnpm: command not found`**
Install pnpm globally: `npm i -g pnpm`.

\*\*`dist` folder missing`**  
Run `pnpm build`from the`documentation/\` folder before deploying.

**Wrangler auth errors**
Run `pnpx wrangler login`; verify the correct Cloudflare account is selected.

**Wrong Node version**
Use Node 18+ (preferably 20). Check with `node -v`.

**Broken links after build**
Use relative links; ensure paths are valid. If a custom base is used, set `base` in `astro.config.mjs`.

---

## 8) How to Deploy Your Change (Step-by-Step)

1. **Sync**: `git pull origin main`
2. **Branch**: `git checkout -b docs/<slug>`
3. **Edit**: Create/modify pages under `src/content/docs/...`
4. **Preview**: `pnpm dev` and browse `http://localhost:4321`
5. **Build**: `pnpm build` (ensure it passes)
6. **Commit**: `git add -A && git commit -m "docs: <summary>"`
7. **Push**: `git push -u origin docs/<slug>`
8. **PR**: Open a PR, request review
9. **Merge**: After approval and CI green, merge to `main`
10. **Deploy**:

    * If using CI: deployment happens automatically
    * If manual: run `pnpx wrangler pages deploy dist --project-name AT-ATDocs`

---

## 9) Release & Versioning (Optional)

If you need docs versioning (e.g., `v1`, `vNext`):

* Keep folders like `src/content/docs/v1/...` and `src/content/docs/vNext/...`.
* Add a top-level switcher or clear links between versions.
* Only version pages that differ; avoid duplicating unchanged content.

---

## 10) Governance — What Must Exist Before Merge

* Page has `title` & `description`.
* Links checked locally.
* Screenshots (if UI behavior matters).
* Lint/build succeeds (`pnpm build`).
* At least one reviewer approved.

---

## 11) Appendix — Useful Commands

```bash
# Install deps
pnpm install

# Develop
pnpm dev

# Build (outputs dist/)
pnpm build

# Manual deploy to Cloudflare Pages
pnpx wrangler pages deploy dist --project-name AT-ATDocs

# Optional: list projects
pnpx wrangler pages project list

# Optional: create project (one-time)
pnpx wrangler pages project create AT-ATDocs
```

---
