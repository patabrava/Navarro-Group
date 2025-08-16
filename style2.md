Here's a production-ready **Style Guide v1.0** for *LogisticsCo Landing Page (DE)*, adapted to your PRD and the visual language we defined.

---

# 1) Brand, Tone & Look

* **Personality:** dependable, efficient, precise, no-nonsense.
* **Vibe:** clean B2B SaaS; high whitespace; soft rounded panels; subtle depth; minimal motion.
* **Imagery:** modern EU logistics (truck/air/sea/warehouse); crisp daylight; no heavy filters; avoid stocky handshakes.

---

# 2) Color System (semantic tokens)

Use tokens everywhere (Tailwind variables or CSS vars).

**Brand**

* `--brand/600` `#F37F3E` (primary CTA, links-on-dark)
* `--brand/500` `#F2935C` (hover, gradients)
* `--brand/400` `#F1B089` (subtle accents)

**Neutrals**

* `--ink/900` `#111827` (primary text)
* `--ink/700` `#334155`
* `--ink/500` `#727C84` (secondary text)
* `--ink/300` `#CBD5E1` (borders)
* `--ink/100` `#F2F4F5` (section bg)

**Navy (panels/cards-on-dark)**

* `--navy/900` `#2E404E`
* `--navy/800` `#384854`
* `--navy/700` `#414E5A`

**Feedback**

* `--ok/600` `#22C55E`
* `--warn/600` `#F59E0B`
* `--err/600` `#EF4444`

**Surfaces**

* `--surface/0` `#FFFFFF`
* `--surface/alt` `#FBFBFC`

**Gradients**

* Orange panel: `linear-gradient(180deg, #F2935C 0%, #EA996A 50%, #F1BD9E 100%)`.

**Contrast**

* All text/CTA combos meet WCAG AA; prefer brand on white and white on brand/navy.

---

# 3) Typography

* **Families:**

  * Display/Headlines: **Manrope** 700/800 (or Plus Jakarta Sans).
  * Body/UI: **Inter** 400/500/600.
* **Case:** H1/H2 often ALL CAPS with -0.02em letter-spacing; German umlauts preserved.
* **Scale (desktop):**

  * H1 60/1.05 (-0.02em)
  * H2 40/1.1
  * H3 28/1.2
  * Eyebrow/Overline 12/1.2 (+0.08em)
  * Body 16–18/1.6
  * Micro 13/1.45 (labels/help)
* **Links:** underline on hover only; orange for emphasis inside body copy.
* **Locale:** default copy DE; use **next-intl** for EN toggle (flagless text "DE / EN").

---

# 4) Layout, Grid, Spacing, Elevation

* **Container:** max-width 1200–1280px; centered; 24px gutter.
* **Grid:** 12-col desktop; 6-col tablet; 4-col mobile.
* **Section rhythm:** 80–120px vertical spacing.
* **Radii:** large 24px, medium 16px, small 12px, pill 9999px.
* **Shadows:**
  `--shadow/sm: 0 2px 6px rgba(15,23,42,.06)`
  `--shadow/md: 0 6px 16px rgba(15,23,42,.08), 0 2px 8px rgba(15,23,42,.05)`
  `--shadow/lg: 0 12px 32px rgba(15,23,42,.10)`

**Breakpoints (Tailwind)**

* `sm 640` `md 768` `lg 1024` `xl 1280`.
* Hero splits 2-col ≥lg; stacks \<lg. Services grid: 4→2→1.

---

# 5) Motion & Interaction

* **Reveal:** fade-up + 4px translate, 300ms, 60ms stagger.
* **Hover (cards):** lift +2–4px, scale 1.01, shadow up one step.
* **Buttons:** brightness + shadow increase on hover; 1px press on active.
* **Easing:** standard `cubic-bezier(.2,.8,.2,1)`.
* **Reduce motion:** respect `prefers-reduced-motion`.

**Cursor**

* Default arrow; `cursor:pointer` on all interactive elements (cards, chips, CTAs, accordions).
* Telephone/email links display default pointer (no custom).

---

# 6) Components (specs + content rules)

## 6.1 Header / Navigation

* Transparent over hero → becomes white with blur (8px) after 24px scroll.
* Left: logo; middle: anchor links per PRD; right: **primary CTA** + language toggle.
* **Primary CTA** matches hero button text ("Angebot anfordern").
* Mobile: hamburger opens **Radix Sheet** with list + CTA fixed at bottom.
* **Analytics:** `nav_quote_click` on header CTA.

## 6.2 Hero

* **Background:** **Large full-bleed hero image covering the entire hero section** (truck on EU corridor, modern logistics scene). Image should span 100% width and height of the hero container with `background-size: cover` and `background-position: center`.
* **Overlay:** Semi-transparent dark overlay (rgba(0,0,0,0.3-0.5)) to ensure text readability over the background image.
* **Content (left):** H1, subheadline, **primary CTA**, **secondary tel CTA** - all positioned over the background image with proper contrast.
* **Visual (right):** Optional dashboard/mockup overlay or can be omitted to let the background image dominate; optional dotted flight path SVG.
* **Trust badges row** (ISO/AEO/TAPA) below CTAs, with semi-transparent background for readability.
* **CTA behavior:** anchors to `#quote`.
* **Analytics:** `hero_quote_click`.
* **Implementation:** Use `background-image` CSS property or Next.js `Image` component as background with absolute positioning and z-index layering for content.

**Hero CTAs**

* Primary: brand solid pill with enhanced contrast for visibility over background.
* Secondary: ghost button linking `tel:+49…` with semi-transparent background for readability.

**Hero Background Specifications**

* **Desktop:** 1920×1080 minimum, optimized to ≤200KB
* **Mobile:** 1080×1350 or responsive srcset
* **Alt text:** Descriptive German text for accessibility
* **Fallback:** Brand gradient if image fails to load

## 6.3 Trust Bar

* Light section; client logos (6–8) in grayscale; small stat chips (e.g., "98% pünktlich").
* Stat chip: 12px radius, white bg, 1px border `--ink/100`, icon + value + label.

## 6.4 Services (cards)

* 4–5 **feature cards** in grid:

  * Icon circle (40px) → `lucide-react` or `phosphor-react`.
  * Title 18–20 bold; 2–3 bullets (line-clamp 3).
  * "Angebot anfordern" inline link/pill that scrolls to `#quote` and **preselects** service.
* One card variant may be **navy** (inverted) for emphasis.

## 6.5 How it works (steps)

* 4 step cards (numbered 01–04).
* Each: small icon, short title, one-line description.
* Connector line or dotted path optional.

## 6.6 Industries

* 2×2 grid of compact cards; each lists 2 needs; icon per industry.
* Clicking an industry scrolls to `#quote` and optionally preselects a service plus adds `?industry=…`.

## 6.7 Coverage (map)

* White section; **EU static SVG** with highlighted corridors (DACH, Benelux, PL, N-IT).
* Hubs listed as pills beneath (Berlin, Hamburg, München, Köln, Leipzig).
* Optional **tooltip pins** on hover (Framer Motion fade).

## 6.8 Fleet

* Three equipment cards with pictogram, type, bullets.
* Use consistent card anatomy with Services.

## 6.9 Testimonials

* World map watermark background; **floating testimonial cards** (avatar, name/title, 1–2 lines).
* Also a center line "500+ zufriedene Kunden" with a face pile.

## 6.10 Certifications

* Badge row; each badge on a 12px rounded chip with subtle border; short caption if needed.

## 6.11 FAQ (Accordion)

* Radix Accordion; each item has 16px radius panel; caret rotates; focus ring visible.
* Default open first two.

## 6.12 About

* Two-column: micro stats (founding, employees) and 3 USP bullets.
* Keep concise; link to `#impressum` in footer for legal.

## 6.13 Quote Module (Primary Conversion)

* **Panel:** prominent white card with 24px radius, shadow-lg; anchor id `#quote`.
* **Copy:** 1-line promise ("Angebot innerhalb weniger Stunden").
* **Form fields** per PRD; 2-column layout on desktop, 1-column on mobile.
* **Controls:**

  * Inputs 48px height; 12px radius; 1px `--ink/300`; on focus: brand border + 3px brand ring.
  * Selects via **Radix Select**; Textareas min-h 120px.
  * Labels top-aligned 14/500; helper/error text 12; error color `--err/600`.
* **CTA Button:** full-width on mobile; right-aligned on desktop.
* **Behavior:** **mailto** handoff (no success UI). If blocked, reveal inline instructions ("E-Mail an **quotes@…** senden; Inhalt kopieren").
* **Prefill:** subject `Angebotsanfrage – {service_type} – {company_name}`; body template from PRD.
* **Analytics:** `quote_form_opened` (first interaction), `mailto_initiated` (click).

---

# 7) Buttons & Links

**Primary (solid)**

* Bg `--brand/600`, text `#fff`, radius pill, px 20–24 / py 14–16.
* Hover: bg `--brand/500`, add `--shadow/md`. Active: translate-y(1px), `--shadow/sm`.
* Focus: 2px white inner + 3px brand ring (`outline-offset:2px`).
* Disabled: `opacity:40%`, `cursor:not-allowed`.

**Secondary (ghost)**

* Bg white; 1px border `--brand/600`; text brand.
* Hover: `bg-orange-50`.

**Link buttons**

* Text link with arrow (→) for small actions; underline on hover.

---

# 8) Forms (global)

* **Inputs:** 48px, 12px radius; `bg-white`; `border:1px solid rgba(0,0,0,.06)`; inset top highlight; placeholder `--ink/500`.
* **Focus:** `border-color: var(--brand/600)` + `box-shadow: 0 0 0 3px rgba(243,127,62,.25)`.
* **Validation:** **React Hook Form + Zod**; errors below input in red; aria-describedby for accessibility.
* **Masks:** `type="number"` for sizes/weight; `tel` for phone; basic client-side sanity checks.
* **Selects:** **Radix Select** with 12px radius and soft shadow; open direction smart; keyboard navigable.
* **No consent checkbox** (per PRD); keep Datenschutz in footer.

---

# 9) Accessibility

* Minimum 4.5:1 contrast on text; 3:1 on large text.
* Visible focus states on all interactive controls (brand ring).
* Labels explicitly associated; error messages announced (aria-live polite).
* All images have descriptive **DE** alt text.
* Keyboard: header menu, accordion, selects fully navigable.
* **Hero accessibility:** Ensure sufficient contrast between text and background image with overlay; provide meaningful alt text for background image.

---

# 10) Performance

* `next/image` responsive srcsets; **hero background image** 1920×1080 (≤200KB target), mobile 1080×1350.
* Preload headline font weights; use `next/font`.
* **Preload hero background image** for immediate visibility.
* Defer non-critical JS (map animation, flight path).
* Reserve image/map height to avoid CLS.
* Consider WebP/AVIF formats for hero background with fallbacks.

---

# 11) Analytics (data attributes)

Add `data-analytics` attributes for clean tracking:

* Header CTA: `data-analytics="nav_quote_click"`
* Hero CTA: `data-analytics="hero_quote_click"`
* Quote form container: `data-analytics="quote_form_opened"` (fire on first focus)
* Mailto button: `data-analytics="mailto_initiated"`

---

# 12) Libraries & Stack (exact)

* **Next.js (App Router) + TypeScript**
* **Tailwind CSS** + plugins: `@tailwindcss/forms`, `@tailwindcss/typography`, `@tailwindcss/line-clamp`
* **Radix UI** + **shadcn/ui** (Button, Input, Select, Accordion, Sheet)
* **Framer Motion** (reveal, micro-interactions)
* **lucide-react** or **phosphor-react** (icons)
* **react-hook-form** + **zod** (form + validation)
* **react-simple-maps** (static EU map) or a custom SVG
* **next-intl** (i18n for DE/EN toggle)
* **clsx** / **tailwind-variants** (variants)

---

# 13) Design Tokens (drop into `globals.css`)

```css
:root{
  --brand-600:#F37F3E; --brand-500:#F2935C; --brand-400:#F1B089;
  --ink-900:#111827; --ink-700:#334155; --ink-500:#727C84; --ink-300:#CBD5E1; --ink-100:#F2F4F5;
  --navy-900:#2E404E; --navy-800:#384854; --navy-700:#414E5A;
  --ok-600:#22C55E; --warn-600:#F59E0B; --err-600:#EF4444;
  --surface-0:#FFFFFF; --surface-alt:#FBFBFC;

  --radius-lg:24px; --radius-md:16px; --radius-sm:12px;
  --shadow-sm:0 2px 6px rgba(15,23,42,.06);
  --shadow-md:0 6px 16px rgba(15,23,42,.08),0 2px 8px rgba(15,23,42,.05);
  --shadow-lg:0 12px 32px rgba(15,23,42,.10);
}

/* Hero Background Utility Classes */
.hero-bg {
  background-size: cover;
  background-position: center;
  background-repeat: no-repeat;
  position: relative;
}

.hero-overlay {
  background: rgba(0, 0, 0, 0.4);
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  z-index: 1;
}

.hero-content {
  position: relative;
  z-index: 2;
}
```

**Tailwind theme add-on** (colors excerpt):

```js
// tailwind.config.js
theme: {
  extend: {
    colors: {
      brand: { 400:'#F1B089', 500:'#F2935C', 600:'#F37F3E' },
      ink:   { 100:'#F2F4F5',300:'#CBD5E1',500:'#727C84',700:'#334155',900:'#111827' },
      navy:  { 700:'#414E5A',800:'#384854',900:'#2E404E' },
      ok:    { 600:'#22C55E' }, warn:{600:'#F59E0B'}, err:{600:'#EF4444'}
    },
    borderRadius: { lg:'24px', md:'16px', sm:'12px' },
    boxShadow: { sm:'var(--shadow-sm)', md:'var(--shadow-md)', lg:'var(--shadow-lg)' },
    maxWidth: { container:'1280px' },
    backgroundImage: {
      'hero-pattern': "url('/images/hero-bg.jpg')",
    }
  }
}
```

---

# 14) Microcopy Guidelines (DE)

* Short, concrete, outcome-focused; avoid buzzwords.
* Examples:

  * **Hero:** *„Zuverlässige Logistik in ganz Europa – schnell, sicher, planbar."*
  * **Quote lead:** *„Angebot innerhalb weniger Stunden – senden Sie uns die Daten."*
  * **Service bullet:** *„Deutschland & EU · Express & Same-Day · ADR (auf Anfrage)"*

---

# 15) Mailto Handoff (implementation note)

Construct subject/body with URL encoding:

```
mailto:quotes@yourdomain.de
?subject=Angebotsanfrage%20%E2%80%93%20{service}%20%E2%80%93%20{firma}
&body=Firma:%20{firma}%0AAnsprechpartner:%20{person}%0AE-Mail:%20{email}%0ATelefon:%20{tel}%0AService:%20{service}%0AAbholung:%20{plzA}%2C%20{ortA}%2C%20{landA}%0AZustellung:%20{plzZ}%2C%20{ortZ}%2C%20{landZ}%0AWare:%20{ware}%0AMa%C3%9Fe:%20{l}x{b}x{h}%20cm%0AGewicht:%20{kg}%0APaletten:%20{pallets}%0AZeitfenster:%20{zeit}%0AWiederkehrend:%20{rec}%0ABesondere%20Anforderungen:%20{req}
```

**Fallback banner** (only if mail client blocked): a small inline note with copy icon to clipboard and the destination email bolded.

---

# 16) Section-by-Section Content Specs (quick lengths)

* **Hero:** H1 ≤ 90 chars; sub ≤ 120; 2 badges max row.
* **Trust Bar:** 6–8 logos; 2–3 stats.
* **Services:** 5 cards; 3 bullets each; titles ≤ 28 chars.
* **How it works:** 4 steps; desc ≤ 70 chars.
* **Industries:** 4 cards; 2 needs each.
* **Coverage:** 1 paragraph ≤ 180 chars; 5 hubs.
* **Fleet:** 3 cards; 2–3 bullets each.
* **Testimonials:** 2–3 quotes; ≤ 120 chars.
* **Certifications:** 3–4 badges total.
* **FAQ:** 4–6 items.
* **About:** 3 USP bullets.

---

# 17) Footer & Legal

* 3-column layout per PRD (Unternehmen / Rechtliches / Kontakt).
* Include **Impressum** and **Datenschutz** links (obvious, first row).
* Contact details as real text (tel link, email link, postal address).
* Language toggle repeated in footer (optional).

---

# 18) Asset Checklist (for your content team)

* **Hero background image** (1920×1080 + mobile 1080×1350) - high-quality logistics scene
* EU coverage SVG (editable), 5 hub pins
* 6–8 client logos (SVG/PNG on transparent)
* ISO/AEO/TAPA/GDP badges (vector)
* 2–3 testimonial avatars (permission cleared)

---

# 19) What to Build With (summary)

* **Next.js** (App Router) + **TypeScript**
* **Tailwind** (+ Forms, Typography, Line-Clamp)
* **shadcn/ui** on **Radix** (Button, Input, Select, Accordion, Sheet)
* **Framer Motion** (reveals/hover)
* **lucide-react** icons
* **react-hook-form + zod** (quote module)
* **next-intl** (DE/EN)
* **react-simple-maps** or custom SVG (coverage)
* **next/image** for all images including hero background

---

If you want, I can spin this into a Tailwind + shadcn starter repo with the sections wired, mailto prefill, analytics data-attributes, and DE/EN toggle exactly as specified.
