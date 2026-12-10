# briefdocs

Public knowledge base (https://briefdocs.org), Astro + Starlight, static, on
Cloudflare Pages. Repository is public: no secrets, hostnames or private
paths anywhere, including commits, issues and PR texts.

- Language: content, README and issue/PR templates are German ("du"). Agent
  docs, commits and new code comments are English.
- A push to `master` with a green gate deploys the live site. Never push to
  `master`, never force-push; use a branch and a pull request.
- Exception: the default branch stays `master` (not `main`). A published
  article (`src/content/docs/ueber-briefdocs/commits-und-pull-requests.md`)
  teaches the workflow with that name and the deploy is tied to it.
- Exception: the German issue and PR templates in `.github/` stay, the public
  uses them.
- `src/content/` is the owner's writing. Do not reword it unasked. Prettier
  and ESLint skip it on purpose.
- Respect original authors: summarize in own words, link the source. A new
  Briefdoc has five blocks: introduction, briefing box, main content,
  conclusion, footnotes (`ueber-briefdocs/was-ist-ein-briefdoc.md`).
- `public/models/` is generated from `assets/models-src/` by `bun run models`.
  Never edit by hand; `models:check` in the gate fails on any difference.
- `bun run gate` is the full check, CI runs the same.

Held back (checked 2026-12-10):

- `@gltf-transform/*` pinned to 4.5.0 (also in `overrides`): 4.5.1 writes
  different bytes, so `models:check` fails. Lift with a regeneration of
  `public/models/`.
- `starlight-links-validator` 0.19.2: later versions need astro 6+ and
  Starlight 0.38+.
- `astro` 5, `@astrojs/starlight` 0.37, `@astrojs/react` 4,
  `starlight-sidebar-topics` 0.6: the jump to astro 7 failed in Starlight's
  plugin config validation. Upgrade them together and compare built pages.
- `typescript` 5 (`astro check` rejects 7), `sharp` 0.34 (changes images),
  `three` 0.183 (viewer untestable in CI).
- `@emnapi/runtime` 2.0.0-beta.3 is deliberate: without it `astro check`
  crashes on `.astro` files. Remove when `bun run check` passes without it.

Commit areas: `<topic>:` (folder under `src/content/docs/`) `viewer:`
`models:` `site:` `build:` `ci:` `docs:` `repo:` (README, licenses, templates).
