<!-- BEGIN:nextjs-agent-rules -->

## This is NOT the Next.js you know

This version has breaking changes — APIs, conventions, and file structure may all differ from your training data. Read the relevant guide in `node_modules/next/dist/docs/` (resolved from this file's directory; in monorepos the `next` package may not be visible from the repo root) before writing any code. Heed deprecation notices.

This block is written and re-added by `next dev` — verify at `node_modules/next/dist/server/lib/generate-agent-files.js`. Removing it from a diff only re-creates the uncommitted change; committing it with your work keeps the tree clean.

<!-- END:nextjs-agent-rules -->

# Repository Guidelines

## Project Overview
This repository hosts **workshop materials** for teaching programming concepts, web development, and mobile app development. The content is written in German and targets students learning these topics.

**Workshop areas:**
- `prog/`: General programming fundamentals and a glossary of key terms. JavaScript in the terminal without browser, HTML and CSS.
- `web-prog/`: Web development with HTML, CSS, and JavaScript.
- `mobile/`: Mobile app development covering Android (Kotlin/Compose), Flutter, React Native, and cross-platform frameworks.
- `praesi/`: Presentation topics including AI tools and creative coding (p5.js).

The site is built with Next.js and Nextra, deployed via Vercel, and uses MDX for content, with Reveal.js slides generated from MDX and static decks under `public/decks`.

## Project Structure & Module Organization
The site is a Next.js + Nextra docs app. Key locations:
- `app/`: App Router entry, layout, and global styles.
- `content/`: MDX workshop content organized by topic; `_meta.js` files drive navigation.
- `components/`: shared React components (e.g., `SectionLinks.js`, `slides/`).
- `public/`: static assets, sitemap, and Pagefind search index (`_pagefind`).
- `leitfaden/`: internal teaching guides (not part of the site).
- `scripts/`: dev/build helpers (dev server, slides check, deck catalog, Pagefind index).
- `lib/decks/catalog.generated.json`: generated (gitignored) data for the `/decks` overview, written by `npm run decks:catalog` (runs on install, dev, build and in `decks:watch`). App code must not read the filesystem outside `content/` at runtime, otherwise Next.js file tracing pulls those files into every server function.

## Build, Test, and Development Commands
- `npm run dev`: start the local dev server with hot reload.
- `npm run build`: create a production build in `.next`.
- `npm run start`: serve the production build locally.
- `npm run postbuild`: generate sitemap and Pagefind index (runs after `build`).

## Coding Style & Naming Conventions
Use the existing style: 2-space indentation, semicolons, and ESM imports. Components use `PascalCase` names (e.g., `SectionLinks.js`). Content folders and files are numbered and kebab-cased (e.g., `content/mobile/07-projekt`). Keep navigation data in `_meta.js` alongside MDX files. No lint/format script is configured; keep changes consistent with surrounding code.

## Testing Guidelines
There is no automated test runner configured in `package.json`. If you add tests, prefer `__tests__/` or `*.test.jsx` naming and introduce a script such as `npm test` so contributors have a single entry point.

## Commit & Pull Request Guidelines
Commit messages typically follow `Area: short summary` (e.g., `Prog: Glossar erweitert`, `Präsi: Add z.ai and minimax.io`). Keep commits focused on one content area. Commit messages should be in German, concise and descriptive but not too verbose. Do not add any "co-authored by" information about coding agents in commit messages or descriptions.

## Content & Assets
Place MDX content under `content/` and reference images from `public/images` with absolute paths (e.g., `/images/example.png`). Use `components/` or `mdx-components.js` for reusable MDX blocks instead of duplicating markup.

<!-- BEGIN:nextjs-agent-upgrade -->

## Next.js upgrade reminders

Upgrade reminders emitted by this project's installed Next.js CLI during `next dev` or `next build` are part of the `experimental.agentUpgrade` workflow. Follow these reminders' instructions while respecting user instructions declining upgrades.

<!-- END:nextjs-agent-upgrade -->
