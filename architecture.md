# LogisticsCo Landing Page (DE) — Monorepo Architecture (v1.0)

Owner: <your-company-name>
Status: draft
Framework: Next.js (App Router) in a Turborepo monorepo
Package manager: pnpm
Language: TypeScript

---

## 1) Overview

- Purpose: High-converting, trustworthy landing page for German logistics company with email handoff quote flow (no on-page success state).
- Principles: Dependable, efficient, precise, no-nonsense.
- Locales: Default `de`, optional `en` toggle in header.
- Pages: `/` (landing), `/impressum`, `/datenschutz`.
- Primary conversion: Mailto-based quote from the `#quote` section. No customer portal.
- Runtime: Static Site Generation (SSG) by default; no server dependencies required.

---

## 2) Monorepo Top-Level Structure

```text
<repo-root>/
├─ apps/
│  └─ web/                         # Next.js app (landing page + legal pages)
│     ├─ app/
│     │  ├─ [locale]/              # i18n segment: 'de' (default), 'en'
│     │  │  ├─ (site)/
│     │  │  │  ├─ layout.tsx       # Root layout for the site (header, footer, locale)
│     │  │  │  ├─ page.tsx         # Landing page (sections compose here)
│     │  │  │  └─ sections/        # Page sections (islands)
│     │  │  │     ├─ Hero.tsx
│     │  │  │     ├─ TrustBar.tsx
│     │  │  │     ├─ Services.tsx
│     │  │  │     ├─ HowItWorks.tsx
│     │  │  │     ├─ Industries.tsx
│     │  │  │     ├─ Coverage.tsx
│     │  │  │     ├─ Fleet.tsx
│     │  │  │     ├─ Testimonials.tsx
│     │  │  │     ├─ Certifications.tsx
│     │  │  │     ├─ FAQ.tsx
│     │  │  │     └─ Quote.tsx
│     │  │  ├─ (legal)/
│     │  │  │  ├─ impressum/page.tsx
│     │  │  │  └─ datenschutz/page.tsx
│     │  │  ├─ not-found.tsx
│     │  │  ├─ sitemap.ts          # Includes '/', '/impressum', '/datenschutz'
│     │  │  ├─ robots.ts
│     │  │  └─ opengraph-image.tsx (optional)
│     │  ├─ globals.d.ts
│     │  └─ middleware.ts          # Locale detection + default to 'de'
│     ├─ components/               # App-only UI wrappers (header, footer, nav)
│     ├─ public/                   # Static assets (favicons, og images, hero/map)
│     ├─ styles/globals.css        # Tailwind base, tokens, and resets
│     ├─ next.config.mjs
│     ├─ tailwind.config.ts
│     └─ tsconfig.json
│
├─ packages/
│  ├─ ui/                          # Design system components + tokens
│  │  ├─ src/
│  │  │  ├─ tokens/                # Color, spacing, typography (WCAG AA)
│  │  │  ├─ atoms/                 # Buttons, Inputs, Badges, Icons
│  │  │  ├─ molecules/             # Cards, Stats, List Items
│  │  │  ├─ organisms/             # Section shells, Navigation, Footers
│  │  │  └─ index.ts
│  │  ├─ tailwind-preset.ts        # Shared Tailwind preset
│  │  └─ package.json
│  │
│  ├─ content/                     # Localized structured content (DE-first)
│  │  ├─ de/
│  │  │  ├─ hero.json
│  │  │  ├─ services.json
│  │  │  ├─ industries.json
│  │  │  ├─ coverage.json
│  │  │  ├─ fleet.json
│  │  │  ├─ testimonials.json
│  │  │  ├─ certifications.json
│  │  │  ├─ faq.json
│  │  │  └─ about.json
│  │  ├─ en/                       # Optional
│  │  ├─ types.ts                  # Zod schemas + TS types
│  │  └─ index.ts                  # Content loader utilities
│  │
│  ├─ analytics/                   # Event wrappers (Plausible or GTM)
│  │  ├─ events.ts                 # nav_quote_click, hero_quote_click, ...
│  │  ├─ providers/
│  │  │  ├─ plausible.ts
│  │  │  └─ gtm.ts
│  │  └─ index.ts
│  │
│  ├─ forms/                       # Quote mailto builder + validation
│  │  ├─ buildMailto.ts            # Subject/body templating + URL encoding
│  │  ├─ validation.ts             # Zod schemas for all fields
│  │  ├─ types.ts
│  │  └─ index.ts
│  │
│  ├─ i18n/                        # i18n helpers (next-intl compatible)
│  │  ├─ locales.ts                # Supported locales, default locale
│  │  ├─ dictionary.ts             # Nav labels, buttons, a11y strings
│  │  └─ index.ts
│  │
│  ├─ config/                      # Site + SEO config
│  │  ├─ site.ts                   # Brand, contact, footer links
│  │  ├─ seo.ts                    # Metadata builders (title, OG tags)
│  │  └─ index.ts
│  │
│  ├─ utils/
│  │  ├─ formatters.ts             # e.g., phone, postcode, kg
│  │  ├─ url.ts                    # Querystring helpers, safe encode
│  │  └─ index.ts
│  │
│  ├─ tsconfig/
│  │  ├─ base.json
│  │  └─ nextjs.json
│  │
│  └─ eslint-config/
│     └─ index.js
│
├─ .github/workflows/ci.yml        # Lint, typecheck, test, build
├─ package.json                    # Workspaces + root scripts
├─ pnpm-workspace.yaml
├─ turbo.json                      # Turbo pipeline config + caching
├─ README.md
└─ architecture.md                 # This document
```

---

## 3) What Each Part Does

- apps/web
  - app/[locale]/(site)/page.tsx: Assembles all sections with anchors for in-page navigation.
  - app/[locale]/(site)/sections/*: Stateless presentational sections consuming typed content.
  - app/[locale]/(legal)/*: Legal pages (`/impressum`, `/datenschutz`).
  - app/[locale]/sitemap.ts, robots.ts: SEO discoverability; includes required routes.
  - middleware.ts: Redirect bare domain to default locale (`/de`) and persist locale cookie.
  - components/: App-only shells (Header with locale toggle + CTA, Footer, MobileNav).
  - public/: Optimized images, SVGs (client logos, certifications, map, hero).
  - styles/globals.css: Tailwind layers, CSS variables for tokens.

- packages/ui
  - tokens/: Centralized design tokens (colors with WCAG AA contrast, spacing, typography).
  - atoms/molecules/organisms: Accessible components (Radix primitives optional).
  - tailwind-preset.ts: Shared Tailwind config consumed by `apps/web`.

- packages/content
  - de/en: Structured content as JSON; typed with Zod in `types.ts`.
  - index.ts: Safe loaders that validate content at build time.

- packages/analytics
  - events.ts: Enumerates events: `nav_quote_click`, `hero_quote_click`, `quote_form_opened`, `mailto_initiated`.
  - providers/: Pluggable layer (Plausible or GTM) to avoid app lock-in.

- packages/forms
  - buildMailto.ts: Constructs `mailto:` URL from templates; handles subject/body, line breaks, and length.
  - validation.ts: Zod schemas for all quote fields; error messages in DE.

- packages/i18n
  - locales.ts: `['de', 'en']`, default `de`.
  - dictionary.ts: UI strings not in content (nav labels, a11y, form errors).

- packages/config
  - site.ts: Brand metadata, contact points, footer columns, legal links.
  - seo.ts: Next Metadata API helpers for titles, descriptions, OG/Twitter cards.

- packages/utils
  - Shared helpers: formatting, url-safe encoding, guard functions.

---

## 4) Routing, Locales, and Navigation

- App Router structure with localized segment `[locale]`.
- Default: `de`; optional `en` toggle in header.
- Anchored navigation with `#services`, `#industries`, `#coverage`, `#about`, `#faq`, `#quote`.
- Impressum/Datenschutz inside `(legal)` parallel segment for clean paths.
- `sitemap.ts`: emits `/de`, `/de/impressum`, `/de/datenschutz`, and English equivalents when enabled; top-level aliases to default-locale routes if desired.

---

## 5) State Management

- Local UI state (React):
  - Mobile nav open/close, modal focus traps, header CTA focus states.
- Quote form state (React Hook Form):
  - Local-only; validation via Zod. No global store required.
  - Prefill and maintain values while navigating anchors on same page.
- i18n state:
  - URL param `[locale]` is source of truth; persisted in cookie by `middleware.ts`.
- Analytics state:
  - Thin wrapper; no persistent state—just event dispatch.
- No server state required (SSG). No database.

---

## 6) Services and Integrations (How They Connect)

- Mailto handoff (primary conversion):
  - `Quote.tsx` uses `packages/forms/buildMailto.ts` to build `mailto:` with:
    - To: `quotes@yourdomain.de` (placeholder; operational inbox required).
    - Subject: `Angebotsanfrage – {service_type} – {company_name}`.
    - Body: Filled with all fields; URL-encoded; line-break safe.
  - On click: track `mailto_initiated`.
  - Fallback: If pop-up/mail client blocked, show inline instructions with copyable email and details.

- Analytics:
  - `packages/analytics` exposes `track(eventName, payload?)`.
  - Provider chosen via env (`PLAUSIBLE_DOMAIN` or `GTM_ID`).
  - Events mapped to PRD: `nav_quote_click`, `hero_quote_click`, `quote_form_opened`, `mailto_initiated`.

- Images:
  - `next/image` with responsive sizes; static imports from `public/` or `packages/assets` (optional package).

- SEO:
  - Next Metadata API; values sourced from `packages/config/seo.ts` and content.
  - Alternate languages and canonical links configured per locale.

---

## 7) Sections and Content Ownership

- All sections are presentational and consume typed content from `packages/content`:
  - Hero: headline, subheadline, primary/secondary CTAs, trust badges.
  - Trust Bar: client logos, 2–3 stats (verifiable only).
  - Services: card grid with bullets; CTA scrolls to `#quote` with preselected service.
  - How It Works: 4 steps; concise copy.
  - Industries: verticals with specific needs.
  - Coverage: static EU map, hubs list.
  - Fleet: equipment and capacity details.
  - Testimonials: quotes + roles/titles.
  - Certifications: ISO 9001, AEO, TAPA, GDP (confirm applicability).
  - FAQ: common questions and answers.
  - About: year, employees, USPs.
  - Quote: the form; no on-page success state after mailto.

---

## 8) Forms, Validation, and Accessibility

- Validation: Zod schemas in `packages/forms/validation.ts` (DE messages). Required fields per PRD.
- a11y:
  - Labels bound to inputs; inline error text.
  - Focus management for anchor jumps and modals.
  - Color contrast AA via tokens.
  - Keyboard navigation supported; visible focus states.

---

## 9) Performance

- SSG + Edge-lean client.
- Optimized images and pre-sized media to avoid CLS.
- Defer non-critical scripts (analytics).
- Dynamic import heavy sections if necessary (rare here).
- Local fonts or font-display swap.

---

## 10) SEO and Social

- Metadata API driven by `packages/config/seo.ts`:
  - Title (DE): `Logistik in Deutschland & EU – FTL/LTL, Luft, See, Lager | <Firma>`
  - Meta description (DE): As per PRD.
  - Keywords (DE): From PRD (non-critical for modern SEO but harmless).
  - Open Graph: Title, description, and image alt.
- Sitemap and robots generated in app.

---

## 11) Theming and Styling

- Tailwind CSS across monorepo with shared preset from `packages/ui`.
- Tokens in `packages/ui/tokens` (colors, spacing, radius, shadow).
- Components prioritize semantic HTML and Radix primitives (optional) for robust a11y.

---

## 12) Configuration and Environment

- `.env.local` in `apps/web`:
  - `NEXT_PUBLIC_SITE_NAME` = `<Firma>`
  - `NEXT_PUBLIC_QUOTES_EMAIL` = `quotes@yourdomain.de` (replace with operational inbox)
  - `NEXT_PUBLIC_ANALYTICS_PROVIDER` = `plausible|gtm|none`
  - `NEXT_PUBLIC_PLAUSIBLE_DOMAIN` or `NEXT_PUBLIC_GTM_ID`
- `packages/config/site.ts` centralizes footer links, phone, address, and navigation.

---

## 13) Build, CI/CD, and Quality

- Turborepo pipeline (`turbo.json`):
  - `lint` → `typecheck` → `test` → `build` (cacheable).
- CI (`.github/workflows/ci.yml`):
  - Runs on PRs and main; uploads static build artifact.
- Linting/Formatting: ESLint (shared config), Prettier.
- Testing: Vitest (unit), Playwright (smoke: render, anchors, mailto link presence), Axe (a11y).

---

## 14) Tracking Plan (from PRD)

- Events emitted via `packages/analytics`:
  - `nav_quote_click` — Header CTA clicked.
  - `hero_quote_click` — Hero CTA clicked.
  - `quote_form_opened` — User focuses any field in `#quote`.
  - `mailto_initiated` — Mail client link clicked.
- PII: Do not send form field values; send coarse metadata (e.g., selected service type) if necessary.

---

## 15) Acceptance Criteria Mapping

- Renders correctly on Chrome/Firefox/Safari/Edge + iOS/Android: Verified via Playwright matrix.
- Primary CTA visible above the fold on desktop/mobile: Enforced by layout.
- Services within first scroll: Section order + spacing tokens.
- Quote module functional: `mailto:` prefilled; no on-page success message.
- Impressum & Datenschutz links present/working.

---

## 16) Open Questions (to finalize before launch)

- Operational inbox for quotes (replace placeholder `quotes@yourdomain.de`).
- Confirm applicable certifications (ISO/TAPA/AEO/GDP) and provide badges.
- Verify real stats (on-time %, shipments/year, locations) with sources.
- German copy final approval and legal review.

---

## 17) Future-Friendly Extensions

- Swap `packages/content` to a headless CMS (e.g., Contentlayer/Sanity) with same types.
- Optional serverless quote intake (API + CRM integration) while preserving email handoff.
- Additional locales; locale-specific legal pages and tracking.
- Client logo carousel and richer case studies.

---

## 18) Key Responsibilities by Folder (Cheat Sheet)

- `apps/web/app/[locale]/(site)/sections/*`: Present sections; no business logic.
- `packages/forms`: Quote form schemas + mailto builder (business rules live here).
- `packages/content`: All textual content (DE-first), validated at build time.
- `packages/ui`: Accessible components + tokens; shared Tailwind preset.
- `packages/analytics`: Single `track()` API with pluggable provider.
- `packages/config`: Site metadata, nav, SEO builder.
- `packages/i18n`: Locale registry + strings not covered by content files.
- `packages/utils`: Formatting + URL helpers.

---

## 19) Minimal Data Flow Example

```mermaid
flowchart LR
  User -- clicks CTA --> Web[apps/web]
  Web -- track('hero_quote_click') --> Analytics[packages/analytics]
  Web -- render --> UI[packages/ui]
  Web -- load --> Content[packages/content]
  Web -- validate --> Forms[packages/forms]
  Forms -- build mailto --> MailClient[(User's Email Client)]
```

---

## 20) Notes on Implementation

- Keep all images optimized and responsive; provide alt text in DE.
- No cookie consent banner required per PRD; keep Datenschutz link in footer.
- Avoid blocking resources; defer analytics; ensure focus states are visible.
- Do not display any success/thank-you message after mailto handoff.
