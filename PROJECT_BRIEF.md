# Professional E-Portfolio — Project Brief

## 1. Project objective

Build a polished, production-quality personal professional e-portfolio website presenting academic background, professional experience, projects, leadership, skills, achievements, and supporting evidence.

This is a portfolio, not just an online resume. Project pages must explain context, individual contribution, approach, outcomes, and public-safe evidence (images, PDFs, presentations).

The website must be:
- Visually distinctive and professionally designed (not a generic template).
- Responsive across mobile (~375px), tablet (~768px), and desktop (~1440px).
- Fast, accessible, SEO-friendly, and easy to update through Gemini CLI.
- Deployable to a public URL with an optional custom domain.

## 2. Audience & goals (to finalize before design)

- **Target audience:** `[CONFIRM: e.g., recruiters/hiring managers in HR, Operations, Analytics, or Consulting]`
- **Primary visitor action (CTA):** `[CONFIRM: e.g., view flagship case study, download resume PDF, or connect on LinkedIn]`
- **Visual direction, colors & typography:** To be defined separately in `DESIGN.md` after approval.

## 3. Technology stack

### Core (v1 — required)
- **Framework:** Astro (static-first)
- **Language:** TypeScript (strict mode)
- **Styling:** Tailwind CSS v4
- **Content:** Astro Content Collections (`src/content.config.ts` with `astro/loaders` and `astro/zod`) + MDX
- **Package manager:** pnpm
- **Icons:** Lucide
- **Images:** Astro image optimization / Sharp
- **UI components:** Native Astro components (use React/shadcn/ui only if an interactive component genuinely requires it)
- **Code quality:** ESLint, Prettier, `astro check`
- **Version control & hosting:** Git, GitHub, Vercel

### Deferred / Optional (add only when justified)
- **QA & CI:** Playwright Test, axe-core, Lighthouse CI, Vitest, GitHub Actions
- **Agent / MCP integrations:** Context7 MCP, Playwright MCP, GitHub MCP
- **Analytics & monitoring:** Umami (privacy-conscious), Google Search Console, Sentry (likely unnecessary for v1)
- **Contact form:** Resend (only if a form backend is requested; otherwise use LinkedIn + `mailto:`)

Avoid adding a database, authentication, CMS, or backend unless a clear requirement emerges.

## 4. Proposed site structure

- **Home:** Introduction, positioning statement, selected highlights, primary CTA.
- **About:** Background, education, interests, career direction.
- **Experience:** Internships and professional roles.
- **Projects:** Index page with individual MDX case-study pages.
- **Leadership:** Positions of responsibility and extracurricular initiatives.
- **Skills & Certifications:** Tools, skills, certifications, and courses.
- **Resume:** Downloadable PDF viewer/link.
- **Contact:** Public-safe contact options and LinkedIn.

### Candidate content leads (must be confirmed before publishing)
- TVS Motor Company / Learning Culture Maturity Index work
- HastIndia
- Academic and analytical projects
- IIT Roorkee Outreach Cell / Enactus
- HRidhaan (HR Club, IIM Raipur)

## 5. Content accuracy & privacy rules

- Never invent roles, dates, achievements, metrics, outcomes, grades, or credentials.
- Never publish confidential company data, internal employee records, private documents, or proprietary project material.
- Require explicit user approval for every public-facing factual claim and before publishing photos featuring other people.
- Redact sensitive details from screenshots and documents.
- Do not expose personal phone numbers or private email addresses without explicit approval.
- Use clear placeholders where facts or assets are missing; never silently fill gaps.
- Separate individual contributions from team outcomes. Do not claim to have invented a model/framework when the contribution was implementing, adapting, or aligning an existing one.

## 6. Repository layout

```text
e-portfolio/
├── GEMINI.md
├── PROJECT_BRIEF.md
├── DESIGN.md              # Created after visual direction approval
├── CONTENT_PLAN.md        # Created after content & leads confirmation
├── README.md
├── .gemini/
│   └── settings.json      # Optional MCP/tool config
├── public/
│   ├── images/
│   ├── documents/
│   └── favicon/
├── src/
│   ├── content.config.ts  # Astro Content Collections schema (zod)
│   ├── components/
│   ├── layouts/
│   ├── content/
│   │   ├── projects/
│   │   └── experience/
│   ├── pages/
│   ├── styles/
│   └── utils/
└── tests/                 # Added in QA milestone if needed
```

## 7. Definition of Done (v1)

- `pnpm astro check`, `pnpm lint`, and `pnpm build` pass with zero errors.
- Zero broken internal or external links, valid metadata, sitemap, and `robots.txt`.
- Verified responsive layouts at ~375px, ~768px, and ~1440px.
- Accessibility basics verified (semantic HTML, keyboard navigation, color contrast, alt text, heading hierarchy).
- Lighthouse targets: ≥ 95 across Performance, Accessibility, Best Practices, and SEO.
- All factual claims and assets reviewed and approved by the user for privacy and accuracy.