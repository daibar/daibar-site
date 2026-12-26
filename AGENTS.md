# Site

This is a personal site built with Astro and Tailwind CSS. It has a home page and an About page.

## Commands

From the repo root:

- Install dependencies with `npm install`.
- Run locally with `npm run dev` and open `localhost:4321`.
- Run the Astro check with `npm run astro -- check`.
- Build with `npm run build`. It runs the Astro check first and writes the site to `dist/`.

## Layout

- `src/pages/index.astro` and `src/pages/about.md` define `/` and `/about`.
- `src/layouts/Layout.astro` wraps both pages. `src/layouts/AboutLayout.astro` wraps the About Markdown.
- `src/components/` holds the nav, footer, heading, and main content wrapper.
- `public/` holds the favicon, icons, and page images.
- `package.json` defines scripts and dependencies. `astro.config.mjs` and `tailwind.config.mjs` configure the site and styles.

## Gotchas

- `package.json` specifies Node 18.14.1.
- The shared layout hard-codes the description meta tag, so passing a description prop does not change it.

## Rules

House rules: `AGENTS.md` in the owner's private `agent-ops` repository. Read them first if you can.

- Keep the About page's layout frontmatter when editing its Markdown.
- If a page route changes, update its link in `src/components/NavBar.astro`.
- Reference assets in `public/` from the site root, such as `/images/about.png`.

Claude low: from 80% of Claude's 5-hour or weekly limit, Claude does only critical tasks and tells the owner; other work goes to an agent allowed to see it, or waits.
On agent-box, `lowstate.py` in the dashboard repo's `usage/` shows the state; elsewhere use `/usage`.
