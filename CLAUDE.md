# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

PuckItForward's website: a static Astro 7 site in strict TypeScript and plain CSS, with no UI framework. It is published to https://puckitforward.github.io/.

**This repository is public, including its history.** Never commit personal emails, phone numbers, draft documents, or photos of people without their consent. `*.pdf` and `/PLAN.md` are gitignored for this reason. `PLAN.md`, if present locally, is the original build plan and is out of date (routes, navigation, About Us content, feed layout), so trust the code over it.

## Commands

Requires Node 22.23.4 or newer (`.node-version` pins 24).

| Command | What it does |
|---|---|
| `npm run dev` | Dev server at http://localhost:4321/ |

There is no test suite or linter. `npm run build` is the full verification, and it also runs the content validation described below.

`preview` also defaults to port 4321. On Windows it can share that port with `dev` without a warning (one on IPv4, one on IPv6), so `localhost` may show an old build. Give it another port.

Every push to `main` deploys the live site through `.github/workflows/deploy.yml`. If the build fails, the previous version stays live.

## Architecture

**Content is separate from components.** People who aren't developers edit this site, often on github.com, so repeated content lives in commented, typed modules in `src/data/`, and one-off prose lives in marked sections of each page file. Keep the plain-language "how to edit" comments in those files, and the editing guide in `README.md`, accurate when behaviour changes.

**Media/News feed** (`src/data/feed.ts` → `src/lib/feed.ts` → `Feed.astro` → `NewsCard.astro` or `MediaImage.astro`)
- Content is a list of `addFeedItem({...})` calls that run at build time. The last call in the file shows first on the page; dates are only displayed, never sorted on.
- `createFeed()` validates each item and throws a message naming the faulty call. This is deliberate: a broken item should stop the build rather than reach the live site. New fields need the same kind of validation and a readable error.
- The store is created in `src/data/feed.ts`, the same module as the calls. Moving it elsewhere makes the dev server's hot reload duplicate items.
- Text is plain text; HTML tags are rejected.

**Images by file name.** `src/lib/media.ts` globs `src/assets/media/`, so the feed and `src/data/team.ts` refer to images by bare file name and a missing file fails the build. Brand, hero and icon images are imported directly instead. Alt text is required for feed and team photos.

**Navigation and About Us.** `nav` in `src/data/site.ts` drives both the header and the footer. `aboutSections` in the same file drives the About Us dropdown, the section headings, and the alternating grey/white bands. Section content is in `src/pages/about.astro`, inside `<AboutSection id="...">`. An id missing from `aboutSections` fails the build, but the reverse does not: a listed section with no matching `<AboutSection>` leaves a dead dropdown link.

**Internal links** must go through `withBase()` (`src/lib/url.ts`) so the site can move to a sub-path by changing only `BASE` in `astro.config.mjs`. `Button` and the feed's `link` already apply it, so pass them raw paths such as `/our-team/`. Paths have a trailing slash.

**Client JavaScript** is limited to the dropdown script in `Header.astro`.

### Values that must change together

- The feed's two-column breakpoint (48rem) appears in `Feed.astro`, `NewsCard.astro`, and the `sizes` constants in `src/lib/media.ts`.
- Fonts are imported and preloaded in `src/layouts/SiteLayout.astro` and named in the `--font-*` tokens in `src/styles/global.css`.
- A new icon needs its `.svg` in `src/assets/icons/`, plus an import and an entry in the `icons` map in `IconCard.astro`.
- Partner logos are listed separately in `Footer.astro` and in the Partnerships section of `about.astro`.
- A change of domain affects `SITE` in `astro.config.mjs` and the sitemap URL in `public/robots.txt`.

## Design and copy conventions

- Use the tokens in `:root` of `src/styles/global.css`. Shared classes (`.container`, `.band`, `.card`, `.btn`, `.section-heading`) are also there; everything else is in scoped `<style>` blocks.
- The colour rules come from contrast checks. `--blue-500` is for large text, borders and accents only; body-size links use `--blue-700`. Orange is only for primary buttons, with `--ink` text, because white on orange fails.
- Icons are original hockey-themed drawings (48×48, `#212529` outlines, `#008bce` fills). Match that style rather than adding a stock icon set.
- Accessibility is a goal of the site: one `h1` per page, heading levels passed through `headingLevel` props, 44px minimum tap targets, visible focus styles, and reduced-motion support.
- Copy is in Canadian English (`en-CA`) and calls PuckItForward a "student-led initiative", not a nonprofit or charity. Don't invent statistics, team titles, bios or news items; leave optional fields out until they are confirmed.
