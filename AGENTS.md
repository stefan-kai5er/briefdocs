# Project instructions

The rules that hold in every project (language, commits, pull requests,
tooling) are global: `~/.claude/CLAUDE.md`. Do not repeat them here. This
file holds only what is specific to this project. If `~/.claude/CLAUDE.md`
does not exist on this machine, say so before starting work: the global
rules are not installed.

## Purpose

Briefdocs is Stefan Kaiser's public knowledge base: short notes, snippets and
how-to guides ("Briefdocs"), live at https://briefdocs.org. The repository is
public and open to contributions (issues and pull requests), so everything in
it is readable by anyone. The site is in use; the content grows topic by
topic.

## Language

The site content, the README, the issue and pull request templates and the
code comments written so far are German; the form of address is "du".
Instructions for agents (this file), commit messages and new code comments
are English.

## Architecture

Astro with Starlight, static output, deployed to Cloudflare Pages. Bun is the
runtime and package manager.

- `src/content/docs/<topic>/`: the pages (Markdown/MDX), one folder per topic
  (`3d-druck`, `ueber-briefdocs`). `src/content/docs/ueber-briefdocs/was-ist-ein-briefdoc.md`
  defines the five building blocks of a Briefdoc.
- `src/components/`: Starlight overrides for the sidebar topics, the
  `ModelViewer.astro` wrapper and the React 3D viewer `AssemblyViewer.tsx`.
- `src/assets/`, `src/styles/`: images used by pages, and the viewer styles.
- `astro.config.mjs`: Starlight setup, plugins (sidebar topics, markdown
  blocks, links validator) and the sidebar.
- `assets/models-src/`: glTF/GLB sources of the 3D models, not deployed.
- `public/models/`: the GLB files built from them by `scripts/build-models.sh`
  (gltf-transform with Meshopt). Tracked on purpose: they are deployed as they
  are, and the gate fails when they do not match the sources. Never edit by
  hand.
- `public/_headers`: cache rules for Cloudflare Pages.
- `dist/` and `.astro/` are generated and ignored.

## Deployment

`.github/workflows/ci.yml` runs the gate on every pull request and every push
to `master`. After a push to `master` with a green gate, the `deploy` job
publishes `dist/` with `wrangler pages deploy --branch=master` using the
repository secrets `CLOUDFLARE_API_TOKEN` and `CLOUDFLARE_ACCOUNT_ID`. Pull
requests are built, never published. Merging to `master` therefore changes the
live site.

## Commit areas

Besides the global ones (`repo:`, `docs:`, `build:`, `ci:`):

- `<topic>:` content, named after the folder under `src/content/docs/`
  (`3d-druck:`, `ueber-briefdocs:`); a new topic brings a new prefix.
- `viewer:` the 3D viewer component.
- `models:` 3D models and their pipeline.
- `site:` Starlight configuration, layout, styling.

`repo:` also covers README, licenses and the issue and pull request templates.

## Commands

- Setup: `bun install`
- Run: `bun run dev` (development server on http://localhost:4321)
- Format: `bun run format`; check only: `bun run format:check`
- Lint: `bun run lint` (ESLint; `src/content/` is excluded)
- Type-check: `bun run check` (`astro check`); `bun run build` runs it first
- Build: `bun run build` (type-check, build, search index, and the links
  validator, which fails on dead internal links)
- Models: `bun run models` converts `assets/models-src/` to `public/models/`;
  `bun run models:check` does that and fails if the tracked files change.
  Needs only the project's own dependencies (`@gltf-transform/cli`), no extra
  tool.
- Manual deploy (emergency only, needs a Cloudflare login): `bun run deploy`

The complete local gate is `bun run gate`: whitespace check, format check,
lint, models check and build (with type-check and links validation). CI
(`.github/workflows/ci.yml`) runs the same command. There are no tests beyond
this.

## Documentation

`README.md` (German) is for contributors: the idea, contribution and
commit rules, local setup, deployment, the model pipeline and its naming
rules. The style guide for a Briefdoc is the page
`src/content/docs/ueber-briefdocs/was-ist-ein-briefdoc.md`.

## Project rules

- The repository is public. Never put anything private into it: no secrets,
  no hostnames, paths or details of private machines, nothing in commits,
  issues or pull request texts either. Secrets live in the repository secrets
  of GitHub, never in files.
- Content in `src/content/` is Stefan's writing. Do not change its wording
  without being asked; fix only what the task names. Prettier and ESLint skip
  it on purpose (hand-formatted, aside directives in lists).
- Respect the original authors: summarize in own words, never copy texts 1:1,
  and always link the original source (in the introduction for main sources,
  as footnotes for specific claims). A new Briefdoc has the five building
  blocks: introduction, briefing box, main content, conclusion, footnotes.
- `master` is the default branch and the production branch. Never push to it
  directly and never force-push; work on a branch and open a pull request.
  The default branch stays `master` (Stefan's other projects use `main`):
  the published article `src/content/docs/ueber-briefdocs/commits-und-pull-requests.md`
  teaches the workflow with `master`, and the deployment (workflow trigger,
  `wrangler pages deploy --branch=master`) is tied to that name. Renaming
  would mean rewriting published content.
- `@gltf-transform/{cli,core,extensions,functions}` are pinned to 4.5.0 (and
  `overrides` in `package.json`). 4.5.1 writes different bytes for the same
  sources, so `models:check` fails against the committed GLB files. Lift the
  pin together with a regeneration of `public/models/`.
- `starlight-links-validator` stays at 0.19.2: 0.20.0 and later require
  `astro >=6.0.0` and `@astrojs/starlight >=0.38.0`, so it moves with the
  Astro and Starlight upgrade.
- Held back at the current major (checked 2026-12-10): `astro` 5 (7 makes
  Sätteri the Markdown processor, so the config needs `@astrojs/markdown-remark`
  and the remark options moved), `@astrojs/starlight` 0.37, `@astrojs/react` 4
  and `starlight-sidebar-topics` 0.6 (the jump to astro 7, starlight 0.43 and
  sidebar-topics 0.9 failed in Starlight's plugin config validation),
  `typescript` 5 (`astro check` does not support 7), `sharp` 0.34 (changes
  image output), `three` 0.183 and `@types/three` (the viewer cannot be tested
  in CI). Upgrade Astro, Starlight and their plugins together and compare the
  built pages before and after.
- `@emnapi/runtime` is a direct dependency at 2.0.0-beta.3. Without it Bun
  hoists a 1.x copy and `astro check` crashes on every `.astro` file
  (`convertToTsx is not a function` from `@astrojs/astro2tsx`). Remove it when
  `bun run check` passes without it.
- The German pull request and issue templates under `.github/` are kept on
  purpose, for outside contributors.
- `.vscode/` (recommended Astro extension and a launch entry for the dev
  server) stays: it uses relative paths only and helps contributors.
