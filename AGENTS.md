# AGENTS.md

Guidance for AI coding agents working in this repo. Claude Code reads this file
directly — no `CLAUDE.md` needed. Repo-level agent skills (`plan-change`,
`new-component`, `new-page`) live in `.agents/skills/` — the cross-harness home
OpenCode and ZCode read natively; `.claude/skills/` holds per-skill symlinks so
Claude Code sees them too.

## What this is

The website for **Better Mandaluyong**, a community effort for a more livable
Mandaluyong City, Metro Manila, and one of the BetterLGU sites: barangays,
officials, districts, and city news. Built with **vinext (Cloudflare's Vite
reimplementation of the Next.js App Router) + React 19 + Tailwind CSS v4 +
TypeScript**, on Node 24 + pnpm, deployed to Cloudflare Workers. The design
follows the **[BetterGov.ph v2 design system](https://bettergov.ph/design)**,
ported into this repo (not installed).

## Commands

```sh
pnpm run setup      # one-time: deps + commit template + commit-msg hook
pnpm dev            # dev server (URL printed in terminal, typically http://localhost:5173)
pnpm build          # production build -> .cloudflare/output/ (Workers bundle + static assets)
pnpm preview        # serve the production build locally in workerd
pnpm check          # prettier --check + oxlint + cf workers types + tsc --noEmit  (run before claiming done)
pnpm test           # unit tests (vitest run) — run before claiming done
pnpm deploy:preview # Worker Preview for the branch (human step — see DEPLOYMENT.md)
```

## Sources of truth — do not invent

- **[DESIGN.md](DESIGN.md)** — the BetterGov.ph v2 design system as this site
  uses it: `ed-*` color tokens, `type-*` scale, layout, and accessibility rules.
  **Use the tokens, never hardcode hex.** For anything DESIGN.md doesn't cover,
  follow [bettergov.ph/design](https://bettergov.ph/design). Its written
  guidelines are CC BY-NC-ND 4.0: link to them, never paste or reword them into
  this repo (the code is MIT and may be ported).
- **[COMPONENTS.md](COMPONENTS.md)** — the component catalog, many ported from
  BetterGov. **Read it before creating or updating any page**: reuse
  `PageShell`, `Container`, `Button`, `ArrowLink`, `Card`, `Flag`,
  `SectionHeader`, … instead of hand-rolling layouts, buttons, or labels, so a
  visual change stays a one-file edit. Missing something? Follow "Extending the
  system" in DESIGN.md: reuse, compose, port BetterGov's version, and only then
  build our own. New UI gets a component, a `/storybook` specimen
  (`app/storybook/page.tsx`), and a catalog entry in the same change.
- **[BRAND.md](BRAND.md)** — voice and content rules. **Read it before writing
  any user-facing copy.** Copy lives in `components/content.ts` — never invent
  people, quotes, numbers, programs, or partnerships.

When a token changes, update **DESIGN.md** first, then `app/globals.css`. When a
component changes, update **COMPONENTS.md** and its `/storybook` specimen in the
same change.

### Directory context: `CONTEXT.md`

Some directories have a `CONTEXT.md` with the rules that apply only there:
conventions, who writes the files, and what must change together. **Before
reading or changing files in a directory, read the `CONTEXT.md` in it and in
each parent directory up to the repo root.** For example, editing
`data/people/*.yaml` means reading `data/CONTEXT.md` and
`data/people/CONTEXT.md` first. A nearer file adds to this one and to the files
above it; if they ever conflict, this file wins, so fix the conflict in the same
change.

| File                        | Covers                                                    |
| --------------------------- | --------------------------------------------------------- |
| `app/CONTEXT.md`            | Routes, page exports, page layout, `/storybook`           |
| `components/CONTEXT.md`     | Server components, ported headers, `content.ts`, `cx`     |
| `islands/CONTEXT.md`        | Client components: when, props, no-JS fallback, hydration |
| `data/CONTEXT.md`           | The YAML data, validation, loaders, who writes what       |
| `data/people/CONTEXT.md`    | Person files: ULID ids, frozen slugs, external `ids:`     |
| `data/barangays/CONTEXT.md` | Barangay files: person ids, the importer, sources         |
| `data/news/CONTEXT.md`      | Bot-owned news files: don't edit by hand                  |
| `data/bids/CONTEXT.md`      | Bot-owned bid notices: kinds, never merged by the bot     |
| `data/jobs/CONTEXT.md`      | Bot-owned job posts: City Hall vacancies and PESO         |
| `scripts/CONTEXT.md`        | Plain-Node scripts, importers that overwrite, no deploys  |
| `utils/CONTEXT.md`          | Pure, tested logic importable by pages, islands, scripts  |

When you learn a rule that applies to a single directory, write it in that
directory's `CONTEXT.md` (create one if needed and add it to this table), not
here. Never put a `CONTEXT.md` in `public/`: everything there is served as-is.

## Attribution — credit what we reuse

Open source works because people credit each other. Before copying anything
(code, text, images, icons, data) from another project:

1. **Check its license.** No license file means all rights reserved: don't copy
   it. Link to it, or ask the author.
2. **Copyleft (GPL, AGPL, CC BY-SA) needs a maintainer's OK first**: it would
   change the license terms of this repo.
3. **In the same change, add a row to [NOTICE.md](NOTICE.md)**: the work, its
   authors, its license, what we took, and where it lives here.
4. **Meet the license's terms:**
   - MIT / BSD / Apache-2.0: put the copyright and license text in NOTICE.md
     (keep any existing header). At the top of each copied code file, say where
     it came from (repo, path, commit), its license, and what you changed, like
     the ported files in `components/`.
   - CC BY: credit the author, link the license, and say what changed, both in
     NOTICE.md and next to the content where people see it.
   - CC0 / public domain: no legal duty, but credit it in NOTICE.md anyway.
5. **Record the source precisely** (repo and commit) so the port can be compared
   with upstream later.

Third-party content on pages (photos, quotes, data) also needs a visible credit
line on the page itself.

## Conventions

- **No automatic git commands.** Do not run `git add`, `git commit`, `git push`,
  or other state-changing git commands unless explicitly asked. Read-only
  inspection (`git status`, `git diff`, `git log`) is fine.
- **Feature branches only — never land on main yourself.** Every change is made
  on a branch other than `main` (any name works): create the branch first, then
  stage and commit the work there. Never stage, commit, or push anything
  directly on `main`, and never merge a PR — not even small docs changes, and
  not because a plan said "commit"; plan approval covers the change's content,
  not the merge. `main` deploys, so the only way work reaches it is a branch
  pushed and opened as a PR for a human to review and merge. **Two exceptions:
  the news data bot, here, and the scheduled PR reviewer, in the next item.**
  The scheduled `news-data` workflow (`.github/workflows/news-data.yml`) may
  merge its own PR from `bot/news-data` into `main`, and only when every changed
  file is under `data/news/` and the `check` workflow has passed. Other agents
  never merge that PR by hand, never push to `bot/news-data`, and never widen
  what the bot may change. That takes a human-reviewed PR to the workflow, to
  this paragraph, and to the `data-only-guard` job in `check.yml`. The bids and
  jobs bot (`notices-data.yml`, `bot/notices-data`) never merges its own PR: the
  scheduled PR reviewer or a person does. Agents never push to that branch
  either.
- **The scheduled PR reviewer may merge.** The maintainer (GitHub `njncalub`)
  runs it as a scheduled task outside this repo. This covers that one task:
  every other agent opens a PR and stops there, and changing what the task may
  merge takes a human-reviewed PR to this item. It merges by rebase, only when
  every check has passed on the PR's latest commit, and only these PRs:
  - **The data bots' PRs**, from `bot/news-data` and `bot/notices-data`, when
    the bot wrote every commit, only that bot's data folders changed, and no
    entry was dropped. They need no review.
  - **The maintainer's own PRs**, including those agents open from that account,
    after reviewing them. PRs that touch `.github/`, this file, `.agents/`,
    deploy config, secrets, licenses, or bot data, or that add a dependency or
    an outside service, wait for the maintainer.
- **Linear history: rebase on `main`, never merge it in.** `main` requires a
  linear history, and PRs land only by "Rebase and merge": never "Squash and
  merge" or a merge commit, so each commit on the branch reaches `main` as
  written. To bring a branch up to date or fix a merge conflict, run
  `git fetch origin main` and `git rebase origin/main`, fix each conflict in the
  commit that caused it, run `pnpm check` and `pnpm test` again, then
  `git push --force-with-lease`. Never `git merge main` (or `origin/main`) into
  a branch. A merge commit makes GitHub refuse "Rebase and merge" ("This branch
  can't be rebased") and has to be rebased away later. Force-push only your own
  PR branch, never `main` or `bot/news-data`.
- **Never run deploys or log in to Cloudflare.** `pnpm run deploy`,
  `pnpm deploy:preview`, `cf auth login`, and dashboard changes are human steps
  (see [DEPLOYMENT.md](DEPLOYMENT.md)).
- **App Router file conventions.** `app/layout.tsx` is the root layout (fonts,
  skip link), `app/page.tsx` is the home page, `app/<slug>/page.tsx` adds a
  route. Per-page `<title>`/meta go through `export const metadata` /
  `generateMetadata`, built with `pageMetadata()` from `components/metadata.ts`
  — there is no `<Head>`. Redirects live in `next.config.ts`; 404s use
  `notFound()` + `app/not-found.tsx`.
- **React, not Preact.** Import from `react`; use `className` (also as the
  component prop name), `htmlFor`, camelCase SVG attributes.
- **Server Components by default; `"use client"` = island.** Only files in
  `islands/` start with `"use client"` and ship client JS. Keep everything else
  server-rendered unless interactivity is required. Islands take serializable
  props (plus server-rendered `children`).
- **Tailwind v4, CSS config — no `tailwind.config.js`.** The design tokens live
  in the `@theme` block of `app/globals.css`: colors as `bg-ed-paper-2`,
  `text-ed-ink-2`, `border-ed-rule`, `bg-ed-navy`; text as the `type-*`
  utilities (`type-display`, `type-section`, `type-body`, `type-label`, …);
  fonts as `font-display` (Figtree), `font-sans` (Inter), `font-mono` (JetBrains
  Mono). Prefer canonical v4 class names (e.g. `bg-linear-to-b`, not
  `bg-gradient-to-b`; `aspect-4/3`, not `aspect-[4/3]`).
- **BetterGov look:** square corners, hairline rules, no shadows or gradients.
  Pages are full-width bands with a `Container` inside. Navy is the only
  interactive color; red means urgent; `ed-ink-4` and `ed-gold` are never text.
- **Light only.** BetterGov v2 has no dark palette; don't add `dark:` classes.
- **Accessibility:** controls 44px tall (`Button`), body text ≥ 16px, the global
  navy focus outline stays, link text describes the destination, and every
  animation gets `motion-reduce:` handling.
- **Docstrings on exports.** Every exported component/function/type gets a brief
  JSDoc block: what it renders or returns and the props that matter (see
  `components/Button.tsx`).

## Workflow

- **Plan before code.** Non-trivial changes start with a short written plan the
  user approves (scope, files touched, verification) — the `plan-change` skill.
  Approval covers the change's content — not the merge, and not unrelated edits.
- **Commit format.** Conventional commits: `type(scope): imperative summary` —
  type is one of `feat`, `fix`, `docs`, `chore`, `refactor`, `test`, `ci`; scope
  is the area (`page`, `tokens`, `components`, `deploy`, …). The body explains
  the why and ends with a verification line, e.g.
  `Verified: pnpm check clean; pnpm test 3 passed.` The `.gitmessage` template
  and the `commit-msg` hook installed by `pnpm run setup` enforce this locally.
- **No AI attribution trailers.** Never add `Co-Authored-By: …` or "Generated
  with …" trailers to commits or PRs. Commits are attributed to the human author
  only.

## Tooling

Agents work with what's already installed and **ask before installing anything**
— propose the exact command, then wait for the user to run or approve it. Never
install silently.

| Tool             | Needed for     | Note                                                                                    |
| ---------------- | -------------- | --------------------------------------------------------------------------------------- |
| `node` (≥ 22.12) | everything     | Required; Node 24 recommended (`brew install node@24`).                                 |
| `pnpm`           | everything     | `corepack enable pnpm` — the version is pinned by `packageManager` in `package.json`.   |
| `gh`             | branches → PRs | PRs are the only way work lands; check with `command -v gh`.                            |
| `cf`             | deploys        | A project dev-dependency (`pnpm run deploy` / `deploy:preview`); never `cf auth login`. |

- **Missing tool?** Say so, give the copy-pasteable install command (prefer
  `brew install …` on macOS), and wait for approval.
- **MCP:** `.mcp.json` ships the project-scope `context7` server — use it for
  live docs instead of guessing APIs. Library IDs: `/cloudflare/vinext`,
  `/vercel/next.js`, `/facebook/react`, `/tailwindlabs/tailwindcss`. For the
  design system, read [bettergov.ph/design](https://bettergov.ph/design) and its
  source in [bettergovph/bettergov](https://github.com/bettergovph/bettergov)
  (`src/pages/design/`, `src/components/v2/`).
- **User-level skills/plugins** live outside this repo. If a task would benefit
  from one, propose the install command and wait — don't set them up unprompted.

## Testing

- `pnpm test` runs `vitest run`. It must pass before claiming done.
- Tests live next to the code as `*_test.ts` (e.g. `components/content_test.ts`)
  and run with `vitest.config.ts`, which skips the Cloudflare plugins.
  `components/tokens_test.ts` fails if a token shown on `/storybook` is renamed
  or deleted in `globals.css`.
- **What needs tests:** pure logic — helpers, validation, content invariants,
  island state math. New or changed logic ships with passing tests in the same
  change.
- **What doesn't:** server-rendered components and page markup. Those are
  covered by `pnpm check` plus a visual pass on `/storybook` (desktop and phone
  width).

## Where things live

```
app/          Pages (App Router). layout.tsx = root layout; page.tsx = home;
              not-found.tsx = 404; storybook/ = component catalog (noindex);
              globals.css = design tokens (ported from BetterGov.ph v2).
components/   Reusable server components — see COMPONENTS.md for the catalog.
              Ported BetterGov files say so in their header.
components/content.ts  All user-facing copy and links (SITE, HOME, FOOTER, …).
components/metadata.ts pageMetadata(): titles, canonicals, Open Graph/X cards;
              MAIN_PAGES for the sitemap and /llms.txt.
components/build.ts    Build commit SHA for the footer (set in vite.config.ts).
components/tokens.ts   Token list for /storybook (and its test).
islands/      Client-hydrated components ("use client"): FacebookFeed, BarangayMap.
data/         Site data as YAML, parsed at build time: people/<ULID>.yaml
              (one per official: id, URL slug, name, external ids; offices
              point at them by id), barangays/<slug>.yaml (27; officials
              checked against DILG, with `flags` where they differ),
              city-officials.yaml, places.yaml (map pins), pay.yaml (DBM salary
              schedule and each office's grade), stats/ (population,
              land area, poverty, and city finances), and
              news/YYYY-MM.yaml (city news
              links, one file per month, written by the news bot on the
              bot/news-data branch; see DEPLOYMENT.md), and bids/YYYY.yaml +
              jobs/YYYY.yaml (city bid notices, City Hall vacancies, PESO
              jobs; links only, written by the notices bot on
              bot/notices-data, merged by the scheduled PR reviewer or a
              person). Edit the YAML, never
              generated output (except by the bot's own scripts); schema.ts
              validates it and fails the build with the file and field.
              budget/ holds scope.yaml (hand-edited) and the national budget
              snapshot (fy2027.yaml, gaa.yaml) written by
              scripts/budget_refresh.ts from the BetterGov.ph Budget API.
              barangays.ts / people.ts / city-officials.ts / news.ts /
              bids.ts / jobs.ts /
              org-chart.ts / budget.ts / pay.ts / stats.ts expose it.
              See DEVELOPMENT.md "People".
vite-plugins/ yaml.ts: the Vite plugin that turns `.yaml` imports into data.
public/       Assets served as-is: logo-seal.svg (logo + favicon),
              logo-mark.svg, png/. Generated by design/ — don't hand-edit.
design/       make_logo.py + export_png.cjs (see README "Logo").
scripts/      setup.ts (pnpm run setup); import_barangays.ts (bulk refresh of
              data/barangays/*.yaml, overwrites); check_dynasties.ts (by hand);
              news_refresh.ts (run by the news-data workflow);
              budget_refresh.ts (by hand; see DEPLOYMENT.md);
              import_news.ts (one-off backfill + D1 history merge);
              notices_refresh.ts (run by the notices-data workflow).
utils/people/ Person ids: ulid.ts, slugs and re-import matching (ids.ts),
              `# Name` comments (comments.ts), disk reader for scripts (files.ts).
utils/site/   Builders for /news/feed.xml (RSS), /llms.txt, /humans.txt.
              app/robots.ts and app/sitemap.ts serve the other two.
utils/news/   News logic: rss/wp/wayback parsers, jobs.ts (the three jobs),
              repo.ts (in-memory record + YAML output), query.ts (page reads).
utils/notices/ Bids and jobs: category-page and API parsers, the bot's
              run (jobs.ts), record and YAML output, page queries.
utils/pay/    Salary tranche for a year and an office's rate.
utils/stats/  Population and land rows, district totals, density, and
              number formatting.
utils/budget/ Budget API client, whole-word place matching, YAML output,
              and the page's display math (never adds NEP and House bill).
worker/       index.ts: the Worker entry; serves the app, nothing scheduled.
.github/workflows/  check.yml (PR checks), news-data.yml (the news bot),
              notices-data.yml (the bids and jobs bot).
next.config.ts        Redirects.
cloudflare.config.ts  Worker config (name, compat date, assets).
vite.config.ts        vinext + Tailwind + Cloudflare plugins.
vitest.config.ts      Unit test config (*_test.ts).
.agents/skills/  Repo-level agent skills (real home); .claude/skills/ and
                .opencode/skill symlink in for Claude Code / older OpenCode.
.githooks/    commit-msg enforcement — activate with `pnpm run setup`.
NOTICE.md     Credits and license texts for everything we reuse.
docs/         Untracked local scratch (agent plans, notes); never in git.
```

## Gotchas

- Never register `rsc()` (`@vitejs/plugin-rsc`) in `vite.config.ts` — vinext
  does it; a second one fails with "Duplicate @vitejs/plugin-rsc".
- `compatibilityDate` in `cloudflare.config.ts` can't be newer than the bundled
  workerd supports — dev and tests fail with "requires compatibility date …".
- Worker types land in `.cloudflare/types` (generated by dev/build; included in
  `tsconfig.json`).
- A page file may only export `default`, `metadata`/`generateMetadata`,
  `generateStaticParams` — put helpers in `components/` or `utils/`.
- The dev server port is printed in the terminal — don't assume one. Test
  hydration against `pnpm preview`, not `pnpm dev`.
- Tailwind only outputs a theme variable some class uses, unless the block is
  `@theme static` (ours is). Keep it static so `var(--color-…)` always works.
- New files' Tailwind classes sometimes don't appear in `pnpm dev` until the dev
  server restarts. `pnpm build` always picks them up.
- `setup` and `deploy` share their names with pnpm's own commands, which win:
  `pnpm setup` configures pnpm itself (and edits shell profiles), and
  `pnpm deploy` deploys a workspace package. Always write `pnpm run setup` and
  `pnpm run deploy`. Other scripts (`pnpm dev`, `pnpm check`, …) are fine.
- Previews are `vinext-cloudflare previews deploy` (`pnpm deploy:preview`).
  Never `deploy --preview`/`--env …` for a preview: it only picks a Vite mode
  and still overwrites Production.

## Before claiming work is done

1. `pnpm check` passes (prettier + oxlint + typecheck).
2. `pnpm test` passes (new/changed logic ships with tests).
3. `pnpm build` succeeds, and `pnpm dev` renders the page and `/storybook` with
   no console errors, at desktop and phone width.
4. Anything copied from elsewhere has its NOTICE.md entry.
5. State any scope you deliberately left for later.
