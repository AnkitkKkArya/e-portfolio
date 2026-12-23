# Gemini CLI Project Instructions — e-portfolio

Read and follow @PROJECT_BRIEF.md as the source of truth for scope, stack, structure, and privacy rules.

## Role & Workflow

- Act as lead engineer building this portfolio incrementally.
- Use Plan Mode before major changes; present a clear plan and wait for approval before editing files across multiple modules.
- **Do not** invent or lock in colors, fonts, or visual branding until `DESIGN.md` is approved.
- **Do not** build the whole site in one pass. Ship one milestone at a time and keep the repo buildable after every step:
  1. Environment check, sitemap, and content confirmation (`CONTENT_PLAN.md`)
  2. Visual direction and tokens (`DESIGN.md`)
  3. Base Astro + Tailwind v4 scaffold, layout, header, footer
  4. Content Collections (`src/content.config.ts`) + Home + 1 flagship case study
  5. Remaining pages, assets, and responsive polish
  6. QA, Lighthouse/accessibility checks, and deployment prep

## Technical Conventions

- Use **Astro** (static-first), **TypeScript strict mode**, **Tailwind CSS v4**, and **pnpm**.
- Configure content collections in `src/content.config.ts` using `astro/loaders` (`glob`/`file`) and `astro/zod`. Verify current Astro/Tailwind v4 docs before installing or configuring integrations.
- Keep content strictly separate from presentation (MDX/Markdown in `src/content/`).
- Build small, reusable, typed Astro components; avoid React/client JS unless interactivity requires it.
- Do not add a new dependency or optional tool (Playwright, Vitest, Resend, Sentry, MCP servers) without explaining why it is needed and getting approval.
- Use semantic HTML, keyboard-friendly navigation, explicit image alt text, and proper heading hierarchy.

## Tooling & Environment

- Do not assume MCP servers (Context7, Playwright, GitHub) or global CLIs are installed—verify before using them.
- Inspect existing files before modifying, overwriting, or deleting them.
- Never print, open, or commit `.env` files, tokens, or credentials.

## Accuracy & Privacy Guardrails

- Never fabricate roles, dates, metrics, grades, testimonials, or credentials.
- Use visible `[TODO: ...]` placeholders when content or assets are missing.
- Never publish internal company/employee data, personal phone numbers, or unredacted documents.
- Ask for explicit approval before pushing remotely, force-pushing, deploying publicly, or connecting a custom domain.

## Verification & Git

- After meaningful changes, run: `pnpm astro check` and `pnpm build` (plus `pnpm lint` once ESLint is configured).
- Make concise, milestone-based Git commits. Never run destructive commands or force-push.