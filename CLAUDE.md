# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

A **link-in-bio + interactive CV** template: 100% static HTML, **no build, no backend, no `package.json`**. Files are served as-is from Cloudflare Pages' edge. There is nothing to install or compile — you edit HTML/JS/config and push.

> The README's section **11 "Guía para una IA"** (Spanish) is the authoritative, detailed editing guide. This file is the quick digest; when in doubt, read README §11.

## Commands

- **Tests:** `node test/checks.mjs` — dependency-free smoke suite; exits non-zero on failure. Runs automatically at session start via `.claude/hooks/session-start.sh`. **Add a check here whenever you add a guardable invariant.** There is no single-test runner; the whole suite is fast.
- **Build / lint:** none. Do not add a bundler, framework, or external `.css`/`.js` — the project is monolithic on purpose.
- **Deploy:** `git push` to `main` → Cloudflare Pages redeploys in ~1 min (native CI/CD, no GitHub Actions). Every commit to `main` = one deploy. **Work directly on `main`**; use a throwaway branch only when you want Cloudflare's per-branch preview (`<branch>.<project>.pages.dev`) before going live.
- **Regenerate CV PDFs** (`cv/cv-es.pdf`, `cv/cv-en.pdf`): via Puppeteer from `CV-interactivo.html` — `npm install puppeteer` then `node /tmp/gen_pdf.js` (script is not versioned). Commit the regenerated PDFs.
- **Regenerate icons / OG image:** `python3 tools/gen_icons.py` / `python3 tools/gen_og.py` (need Python + Pillow). `tools/` is dev-only and blocked from the public site.

## Architecture

Three files carry the whole system; understanding their relationship is the key:

- **`config.js`** defines `window.SITE = {…}` — the **single source of identity** (name, initials, role ES/EN, anchor, email, links, `siteUrl`, vCard title, chat greeting). Both pages load it with `<script src>` *before* their own script. Editing `config.js` changes the whole site. **Rule: any new personal datum goes in `config.js`, never hardcoded in the HTML.**
- **`index.html`** — the landing (link-in-bio). `applyIdentity()` pushes `window.SITE` into the DOM (name, role/anchor via `data-es`/`data-en`, button `href`s, chat greeting, vCard, PDF name).
- **`CV-interactivo.html`** — the CV, **rendered by JS** from an embedded `DATA` object (keys `es`/`en`) via `render()`. To edit CV content, edit `DATA` directly. The mini-chat lives in a separate `CHAT` object (`es`/`en`, `chips` of `{q, a}`) — it's conversational, not a CV dump.

Cross-cutting behavior:

- **i18n:** landing uses `data-es`/`data-en` attributes + `setLang(lang, persist)`; the CV uses the `DATA` object. Language continuity between pages flows through the `?lang=` query param.
- **Theme + language detection:** *user choice wins; otherwise device default; persist ONLY on a manual toggle.* Theme resolves in an inline `<head>` script (before paint, avoids flash). There's a one-time `localStorage` migration keyed on `prefv` — **if you change the defaults, bump `prefv`.**
- **The 4 static, hand-edited bits** that do NOT read `config.js` (crawlers/browser read them): each HTML `<head>`'s `<title>`, `<link rel="canonical">`, `og:*`/`twitter:*` metas, and the favicons. They're marked with a `TEMPLATE:` comment in each `<head>`.
- **SEO consistency (smoke-tested):** `robots.txt` (`Allow: /` + `Disallow: /cv/` + `Sitemap:`), `sitemap.xml`, and `<link rel="canonical">` in each HTML must agree. Change the domain/pages → update all absolute URLs in all three.
- **`functions/_middleware.js`** returns `404` for non-public paths (`README.md`, `.gitignore`, `/test/`, `/.claude/`, `/tools/`). Exceptions that stay reachable: `config.js`, `robots.txt`, `sitemap.xml`. If you add tooling, add it to `BLOCKED` there and mirror the check in `test/checks.mjs`.

## Gotchas the smoke tests guard (don't reintroduce)

- Keep `img/photo.jpg` an **external file, never base64-inlined** (both pages use it; inlining bloats the HTML). The hero `<img>` needs `width`/`height` and `.hero img { height:auto }` or it stretches.
- No dangling references to removed assets; every asset the HTML references must exist.
- QR library (`lib/qrcode.min.js`) stays **local, no CDN**.
- Inline JS in both pages must stay syntactically valid (the suite parses it).

## Repo layout & docs

The README is bilingual: **Spanish first, then English** (after the "English" banner), mirrored section-by-section; each language opens with the 5 steps. Section links rely on explicit `<a id="…">` anchors above each heading: keep them when renaming. Above them sits a shared, centered header (banner, badges, screenshot) whose images live in `tools/readme/` with light/dark variants (plus section icons, step numbers and flow diagrams). Keep both language sections in sync when editing docs. Commit style: `feat:` · `fix:` · `update:` · `style:` + short description.
