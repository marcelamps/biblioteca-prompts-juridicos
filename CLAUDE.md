# CLAUDE.md

Guidance for Claude Code (or any coding agent) working in this repository.

## What this repository is

**biblioteca-prompts-juridicos** ("library of legal prompts") is the source for a small
public **Astro** static site: *"Manual de prompts jurídicos para IA"* (Manual of legal
prompts for AI). It is a single-page site that presents a curated library of 41
Portuguese-language (pt-BR) prompts for Brazilian lawyers who use AI models (ChatGPT,
Codex, etc.) in their practice.

The site is not a legal-advice product and does not execute any prompts itself — it is
a static, browsable/searchable catalog. Visitors read a prompt, copy it, and paste it
into whatever AI tool they use, with the expectation that a human lawyer reviews the
output before any professional use (filing, client communication, publication, etc.).

The site is deployed to GitHub Pages at
`https://carloslimadv.github.io/biblioteca-prompts-juridicos/` via GitHub Actions.

Key philosophy documents (read these before making product/content decisions):
- `README.md` — audience, purpose, editorial principles, "what this project is not."
- `PRODUCT.md` — users, purpose, tone, guiding principles, anti-references (what to avoid).
- `DESIGN.md` — visual direction, palette (OKLCH), typography, component conventions.

## Tech stack

- **Astro 6** (static site generator), TypeScript, no UI framework (plain `.astro`
  components with inline `<script>` for interactivity).
- No CSS framework — a single hand-written stylesheet at `src/styles/global.css`.
- No test suite, no linter config, and no CMS/backend. This is a static, content-driven
  site with all data defined directly in TypeScript.
- Node.js >= 22.12.0 required (see `package.json` `engines`).

## Directory structure

```
astro.config.mjs        # site + base path config for GitHub Pages deployment
package.json             # scripts: dev, build, preview, astro
tsconfig.json            # extends astro/tsconfigs/strict
src/
  data/prompts.ts        # THE CONTENT: all 41 prompts, types, categories, builder fn
  pages/
    index.astro          # the entire public page (hero, library, guide, footer, script)
    prompts.json.ts       # API route: serves {id, prompt} JSON for client-side hydration
  styles/global.css       # all styling (dark, editorial visual design)
public/
  favicon.ico, favicon.svg, .nojekyll
.github/workflows/deploy.yml  # CI: build with npm, deploy dist/ to GitHub Pages on push to main
.vscode/                  # editor recommendations (Astro extension) + dev-server launch config
README.md, PRODUCT.md, DESIGN.md  # product/design/editorial reference docs (see above)
```

There is no `src/components/` directory — the whole page lives in one `.astro` file.
There is no backend, database, or API beyond the static `prompts.json.ts` route (which
just re-serves data already defined in `prompts.ts`, split out so the full prompt text
loads lazily instead of bloating the initial HTML).

## The prompt data model (`src/data/prompts.ts`)

This file is the heart of the project. Understand its shape before editing content:

- `LegalPrompt` type: `id`, `title`, `category` (+ `categoryLabel`), `usageMode` (+
  `usageLabel`), `architecture` (+ `architectureLabel`), `purpose`, `minimumInputs`,
  `reasoning` (`"baixo" | "médio" | "alto"`), `prompt` (the full generated prompt text),
  `example`, `variations`, `codex` (guidance for repo/automation use).
- Prompts are **not** written as raw prompt strings by hand. Each entry is authored as a
  `PromptDraft` object (objective, inputs, output steps, doNotUse, stop condition, etc.)
  and passed through the `prompt()` / `buildPrompt()` helper functions, which assemble
  the final prompt text in a fixed template:
  `# Objetivo` → `# Material necessário` → shared safety rules (`sharedRules`) →
  `# Entrega` → `# Quando não usar` → `# Condição de parada`.
- `sharedRules` is injected into **every** prompt and encodes the project's core safety
  posture: don't invent facts/citations/deadlines/case numbers, mark anything needing
  verification as `[CONFERIR EM FONTE OFICIAL]`, flag confidentiality/LGPD/advertising-
  ethics concerns, write in pt-BR. Do not remove or weaken this block when editing or
  adding prompts.
- `categories`, `categoryLabels`, `usageLabels`, `architectureLabels` are lookup tables
  that must stay in sync with the union types (`PromptCategory`, `UsageMode`,
  `PromptArchitecture`) — adding a new category/mode/architecture value requires
  updating the type, the labels record, and (for categories) the `categories` array
  used for the UI filter chips.
- `id` values follow the pattern `p0`, `p1`, `p2`, … `p40` (41 total, `p0` is pinned
  first in the UI as a security-related prompt regardless of category sort order — see
  `displayPrompts` sort in `src/pages/index.astro`).

## Conventions

- **Language**: all content (prompts, UI copy, docs, most commit messages) is in
  Brazilian Portuguese (pt-BR). Keep new content in pt-BR unless explicitly asked
  otherwise.
- **Prompt structure**: every prompt must include an objective, minimum required
  inputs, the shared safety/verification rules, a numbered deliverable list, an explicit
  "when not to use this" note, and a stop/pause condition for missing information. Use
  the existing `PromptDraft` + `prompt()` builder pattern rather than hand-writing
  prompt strings inline.
- **No fabrication**: prompts must never instruct the model to invent facts, legal
  citations, case law, deadlines, or monetary values — this is a hard rule reflected in
  `sharedRules` and repeated throughout `README.md`/`PRODUCT.md`.
- **Editorial tone**: sober, technical, professional — no hype language, no purple/
  generic "AI startup" visuals, no promises of unsupervised automation (see
  "Anti-referências" in `PRODUCT.md`).
- **Commit messages**: history mixes short, imperative English and Portuguese subject
  lines (e.g. `Refine landing page layout rhythm`, `Adiciona auditoria de prompt
  injection`); no strict enforced convention, but keep messages short and descriptive.

## Development workflow

- Install: `npm install` (or `npm ci` for a clean/reproducible install, as CI does).
- Local dev server: `npm run dev` (Astro dev server with HMR).
- Production build: `npm run build` → outputs to `dist/`.
- Preview a production build: `npm run preview`.
- Run the Astro CLI directly: `npm run astro -- <command>`.
- There is **no test suite and no linter/formatter configured** in this repo — do not
  invent `npm test`/`npm run lint` commands; verify changes by running `npm run build`
  (Astro's strict TS config will surface type errors) and by eyeballing `npm run dev`.
- Deployment is automatic: `.github/workflows/deploy.yml` builds with Node 26 and
  deploys `dist/` to GitHub Pages on every push to `main` (or manual
  `workflow_dispatch`). There is no separate staging environment.

### Adding or editing a prompt

1. Add a new `prompt({...})` entry (or edit an existing one) in `src/data/prompts.ts`,
   following the `PromptDraft` shape and reusing `categoryLabels`/`usageLabels`/
   `architectureLabels` — don't hardcode label strings elsewhere.
2. Keep the shared safety rules intact; do not bypass `buildPrompt()`.
3. Pick (or extend) an existing `category`/`usageMode`/`architecture` value; if adding a
   brand-new category, also add it to the `categories` array (controls the filter UI and
   its displayed count) and to `categoryLabels`.
4. The UI (`src/pages/index.astro`), search (`data-search` attribute built from title/
   category/purpose/inputs/example/variations), category filters, and count of "41
   prompts" in copy (`README.md`, meta description, hero text) all derive from or
   reference `prompts.length` in places — when the total number of prompts changes,
   check `README.md` and the hardcoded "41 prompts" strings in `index.astro` and update
   them to match.
5. Run `npm run dev` to verify the new/edited card renders, expands, filters, searches,
   and copies correctly, then `npm run build` to confirm no type errors.

## Safety and scope notes for an agent working here

- This is a public-facing legal resource used by real lawyers. Any change to prompt
  content should preserve the anti-fabrication and human-review safeguards baked into
  `sharedRules` — do not soften or remove them.
- Do not add tooling, dependencies, test frameworks, CI steps, or scripts that aren't
  already present unless explicitly asked; the project is deliberately minimal (a
  single Astro dependency, no framework).
- Respect the existing dark/editorial design direction in `DESIGN.md` (OKLCH palette,
  deep green + copper accents, no generic "AI startup" purple gradients) when touching
  `src/styles/global.css` or markup in `index.astro`.
- The `base` path in `astro.config.mjs` (`/biblioteca-prompts-juridicos`) matters for
  any internal links/assets — use `import.meta.env.BASE_URL` (as the existing code
  does) rather than hardcoding absolute paths, so the site keeps working under the
  GitHub Pages subpath.
