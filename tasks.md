# LogisticsCo Landing Page - MVP Task Breakdown

## Overview
This document contains a granular, step-by-step task list for building the MVP of the German logistics company landing page. Each task is designed to be:
- Incredibly small and testable
- Have a clear start and end point
- Focus on one specific concern
- Completable by an engineering LLM one at a time

---

## Phase 1: Initial Monorepo Setup

### Task 1.1: Initialize Monorepo Structure
**Objective**: Create the basic monorepo folder structure
**Start**: Empty directory
**End**: All required directories exist with placeholder files
**Test**: Verify all folders from architecture exist

- Create root `package.json` with workspaces configuration
- Create `pnpm-workspace.yaml` 
- Create `turbo.json` with basic pipeline
- Create folder structure: `apps/web/`, `packages/ui/`, `packages/content/`, etc.
- Add `.gitignore` for Next.js/Node.js
- Create placeholder `README.md`

### Task 1.2: Setup TypeScript Configuration
**Objective**: Configure TypeScript for the monorepo
**Start**: Basic folder structure exists
**End**: TypeScript compiles successfully across workspace
**Test**: Run `pnpm typecheck` without errors

- Create `packages/tsconfig/base.json`
- Create `packages/tsconfig/nextjs.json`
- Create root `tsconfig.json` referencing packages
- Add TypeScript to root dependencies

### Task 1.3: Setup ESLint Configuration
**Objective**: Configure linting for the monorepo
**Start**: TypeScript configured
**End**: Linting works across all packages
**Test**: Run `pnpm lint` without errors

- Create `packages/eslint-config/index.js`
- Configure ESLint for Next.js, TypeScript, and accessibility
- Add ESLint to all package.json files
- Test linting on placeholder files

---

## Phase 2: Design System Foundation

### Task 2.1: Create Design Tokens
**Objective**: Define color, spacing, and typography tokens
**Start**: UI package folder exists
**End**: Tokens are typed and exportable
**Test**: Import tokens in a test file

- Create `packages/ui/src/tokens/colors.ts` with WCAG AA compliant colors
- Create `packages/ui/src/tokens/spacing.ts`
- Create `packages/ui/src/tokens/typography.ts`
- Create `packages/ui/src/tokens/index.ts` barrel export

### Task 2.2: Setup Tailwind Preset
**Objective**: Create shared Tailwind configuration
**Start**: Design tokens exist
**End**: Tailwind preset uses design tokens
**Test**: Build succeeds with custom tokens applied

- Create `packages/ui/tailwind-preset.ts`
- Configure custom colors, spacing, fonts from tokens
- Add Tailwind and dependencies to ui package
- Export preset from `packages/ui/index.ts`

### Task 2.3: Create Button Component
**Objective**: Build primary button atom with variants
**Start**: Tailwind preset exists
**End**: Button renders with all required variants
**Test**: Render primary, secondary, and ghost button variants

- Create `packages/ui/src/atoms/Button.tsx`
- Implement primary, secondary, ghost variants
- Add loading, disabled states
- Add proper TypeScript props and accessibility
- Export from `packages/ui/index.ts`

### Task 2.4: Create Input Components
**Objective**: Build form input atoms
**Start**: Button component exists
**End**: Input, Select, Textarea components work
**Test**: Render all input types with labels and errors

- Create `packages/ui/src/atoms/Input.tsx`
- Create `packages/ui/src/atoms/Select.tsx`
- Create `packages/ui/src/atoms/Textarea.tsx`
- Add proper labels, error states, accessibility
- Export from atoms barrel

### Task 2.5: Create Badge Component
**Objective**: Build badge for trust indicators
**Start**: Input components exist
**End**: Badge renders with variants
**Test**: Render certification and stat badges

- Create `packages/ui/src/atoms/Badge.tsx`
- Support icon + text combinations
- Add color variants for different badge types
- Export from atoms barrel

---

## Phase 3: Content Structure

### Task 3.1: Create Content Types
**Objective**: Define TypeScript types for all content
**Start**: UI atoms exist
**End**: All content has Zod schemas and TS types
**Test**: Content types compile without errors

- Create `packages/content/types.ts`
- Define Zod schemas for Hero, Services, Industries, etc.
- Export TypeScript types from schemas
- Add validation helpers

### Task 3.2: Create German Content - Hero Section
**Objective**: Add German hero content
**Start**: Content types exist
**End**: Hero content validates against schema
**Test**: Load and validate hero content

- Create `packages/content/de/hero.json`
- Include headline, subheadline, CTAs from PRD
- Add trust badges list
- Validate against Hero schema

### Task 3.3: Create German Content - Services Section
**Objective**: Add German services content
**Start**: Hero content exists
**End**: Services content validates against schema
**Test**: Load and validate services content

- Create `packages/content/de/services.json`
- Include 5 services: Straßentransport, Luftfracht, Seefracht, Lager, Zoll
- Add bullets for each service from PRD
- Validate against Services schema

### Task 3.4: Create German Content - Industries Section
**Objective**: Add German industries content
**Start**: Services content exists
**End**: Industries content validates against schema
**Test**: Load and validate industries content

- Create `packages/content/de/industries.json`
- Include E-Commerce, Automotive, Industrie, Pharma
- Add specific needs for each industry from PRD
- Validate against Industries schema

### Task 3.5: Create German Content - Coverage Section
**Objective**: Add German coverage content
**Start**: Industries content exists
**End**: Coverage content validates against schema
**Test**: Load and validate coverage content

- Create `packages/content/de/coverage.json`
- Add description of geographic footprint
- Include hub cities list from PRD
- Validate against Coverage schema

### Task 3.6: Create German Content - Fleet Section
**Objective**: Add German fleet content
**Start**: Coverage content exists
**End**: Fleet content validates against schema
**Test**: Load and validate fleet content

- Create `packages/content/de/fleet.json`
- Include Sattelzug, Koffer/Box Van, Sprinter details
- Add capacity and equipment details from PRD
- Validate against Fleet schema

### Task 3.7: Create German Content - FAQ Section
**Objective**: Add German FAQ content
**Start**: Fleet content exists
**End**: FAQ content validates against schema
**Test**: Load and validate FAQ content

- Create `packages/content/de/faq.json`
- Include 3 FAQs from PRD
- Ensure questions and answers are complete
- Validate against FAQ schema

### Task 3.8: Create German Content - About & Testimonials
**Objective**: Add remaining German content sections
**Start**: FAQ content exists
**End**: All content sections exist and validate
**Test**: Load and validate all content sections

- Create `packages/content/de/about.json`
- Create `packages/content/de/testimonials.json`
- Create `packages/content/de/certifications.json`
- Validate all content against schemas

### Task 3.9: Create Content Loader
**Objective**: Build content loading utilities
**Start**: All German content exists
**End**: Content can be imported and validated
**Test**: Load all content sections successfully

- Create `packages/content/index.ts`
- Add content loading functions with validation
- Add error handling for missing/invalid content
- Export typed content loaders

---

## Phase 4: Core Configuration Packages

### Task 4.1: Create i18n Configuration
**Objective**: Setup internationalization support
**Start**: Content loaders exist
**End**: Locale detection and dictionary work
**Test**: Import and use locale utilities

- Create `packages/i18n/locales.ts` with 'de' default, 'en' optional
- Create `packages/i18n/dictionary.ts` with UI strings
- Add locale detection helpers
- Export i18n utilities

### Task 4.2: Create Site Configuration
**Objective**: Define site metadata and navigation
**Start**: i18n configured
**End**: Site config provides all metadata
**Test**: Import and use site config

- Create `packages/config/site.ts`
- Add brand info, contact details, navigation items
- Include footer structure from PRD
- Export site configuration

### Task 4.3: Create SEO Configuration
**Objective**: Build SEO metadata helpers
**Start**: Site config exists
**End**: SEO helpers generate correct metadata
**Test**: Generate metadata for all pages

- Create `packages/config/seo.ts`
- Add metadata builders for title, description, OG tags
- Include German SEO content from PRD
- Export SEO helpers

### Task 4.4: Create Form Configuration
**Objective**: Setup quote form validation and mailto
**Start**: SEO config exists
**End**: Form validation and mailto builder work
**Test**: Validate form data and generate mailto URL

- Create `packages/forms/validation.ts` with Zod schemas
- Create `packages/forms/buildMailto.ts` for email generation
- Include all form fields from PRD
- Add German error messages

### Task 4.5: Create Analytics Configuration
**Objective**: Setup analytics event tracking
**Start**: Form config exists
**End**: Analytics events can be tracked
**Test**: Trigger and verify analytics events

- Create `packages/analytics/events.ts`
- Define nav_quote_click, hero_quote_click, etc.
- Create provider abstraction for Plausible/GTM
- Export analytics utilities

---

## Phase 5: Next.js Application Setup

### Task 5.1: Initialize Next.js App
**Objective**: Create Next.js app with App Router
**Start**: All packages configured
**End**: Next.js app runs with basic structure
**Test**: `pnpm dev` starts without errors

- Create `apps/web/next.config.mjs`
- Setup `apps/web/package.json` with dependencies
- Create `apps/web/app/globals.css` with Tailwind
- Add Tailwind config using UI preset

### Task 5.2: Setup Locale Routing
**Objective**: Configure internationalized routing
**Start**: Next.js app initialized
**End**: Locale routing works with middleware
**Test**: `/de` and `/en` routes work correctly

- Create `apps/web/middleware.ts` for locale detection
- Create `apps/web/app/[locale]` structure
- Add locale parameter types
- Test locale routing and cookie persistence

### Task 5.3: Create Root Layout
**Objective**: Build main app layout with header/footer
**Start**: Locale routing works
**End**: Layout renders with navigation
**Test**: Layout loads with header, main, footer structure

- Create `apps/web/app/[locale]/layout.tsx`
- Add metadata, font loading, analytics
- Include locale provider setup
- Basic HTML structure with semantic tags

### Task 5.4: Create App Components
**Objective**: Build app-specific header and footer
**Start**: Root layout exists
**End**: Header and footer render correctly
**Test**: Navigation works, CTAs are functional

- Create `apps/web/components/Header.tsx`
- Create `apps/web/components/Footer.tsx`
- Include navigation from site config
- Add locale toggle and primary CTA button

---

## Phase 6: Landing Page Sections

### Task 6.1: Create Hero Section
**Objective**: Build hero section with content
**Start**: App components exist
**End**: Hero section renders with CTAs
**Test**: Hero content displays, CTAs link to #quote

- Create `apps/web/app/[locale]/(site)/sections/Hero.tsx`
- Load hero content from content package
- Render headline, subheadline, CTAs
- Add trust badges display
- Include background image placeholder

### Task 6.2: Create Trust Bar Section
**Objective**: Build trust indicators section
**Start**: Hero section exists
**End**: Trust bar shows stats and logos
**Test**: Client logos and stats display correctly

- Create `apps/web/app/[locale]/(site)/sections/TrustBar.tsx`
- Add client logo placeholders
- Include stats from PRD (98%, 250k+, 12)
- Style with proper spacing and typography

### Task 6.3: Create Services Section
**Objective**: Build services showcase
**Start**: Trust bar exists
**End**: Services grid renders with CTAs
**Test**: Service cards link to quote section with preselection

- Create `apps/web/app/[locale]/(site)/sections/Services.tsx`
- Load services content
- Render service cards with bullets
- Add scroll-to-quote functionality with service preselection

### Task 6.4: Create How It Works Section
**Objective**: Build process explanation
**Start**: Services section exists
**End**: Process steps render clearly
**Test**: 4-step process displays with icons/numbers

- Create `apps/web/app/[locale]/(site)/sections/HowItWorks.tsx`
- Add 4-step process from PRD
- Include step numbers and descriptions
- Style as horizontal flow or vertical stack

### Task 6.5: Create Industries Section
**Objective**: Build industry verticals showcase
**Start**: How It Works exists
**End**: Industry cards render with needs
**Test**: Industry cards show sector-specific needs

- Create `apps/web/app/[locale]/(site)/sections/Industries.tsx`
- Load industries content
- Render industry cards with specific needs
- Add appropriate icons or imagery

### Task 6.6: Create Coverage Section
**Objective**: Build geographic coverage display
**Start**: Industries section exists
**End**: Coverage shows map and hub list
**Test**: EU coverage map and hubs display

- Create `apps/web/app/[locale]/(site)/sections/Coverage.tsx`
- Load coverage content
- Add static map placeholder or image
- Render hub cities list

### Task 6.7: Create Fleet Section
**Objective**: Build fleet capabilities showcase
**Start**: Coverage section exists
**End**: Fleet types render with specs
**Test**: Vehicle types show capacity and details

- Create `apps/web/app/[locale]/(site)/sections/Fleet.tsx`
- Load fleet content
- Render vehicle type cards
- Include capacity and equipment details

### Task 6.8: Create Testimonials Section
**Objective**: Build social proof section
**Start**: Fleet section exists
**End**: Testimonials render with attribution
**Test**: Customer quotes display with roles

- Create `apps/web/app/[locale]/(site)/sections/Testimonials.tsx`
- Load testimonials content
- Style testimonial cards
- Include customer titles and company info

### Task 6.9: Create Certifications Section
**Objective**: Build certifications showcase
**Start**: Testimonials exist
**End**: Certification badges display
**Test**: ISO, AEO, TAPA badges render correctly

- Create `apps/web/app/[locale]/(site)/sections/Certifications.tsx`
- Load certifications content
- Display certification badges
- Add proper badge styling and layout

### Task 6.10: Create FAQ Section
**Objective**: Build frequently asked questions
**Start**: Certifications exist
**End**: FAQ accordion works properly
**Test**: FAQ items expand/collapse correctly

- Create `apps/web/app/[locale]/(site)/sections/FAQ.tsx`
- Load FAQ content
- Implement accordion functionality
- Add proper accessibility for expand/collapse

### Task 6.11: Create About Section
**Objective**: Build company information section
**Start**: FAQ section exists
**End**: About section shows company details
**Test**: Company info and USPs display

- Create `apps/web/app/[locale]/(site)/sections/About.tsx`
- Load about content
- Display founding year, employees, USPs
- Style as company overview

### Task 6.12: Create Quote Section
**Objective**: Build quote form with mailto functionality
**Start**: About section exists
**End**: Quote form submits via mailto
**Test**: Form validates, generates mailto URL, opens email client

- Create `apps/web/app/[locale]/(site)/sections/Quote.tsx`
- Use form validation from forms package
- Implement mailto URL generation
- Add form field validation and error display
- Include service preselection functionality

---

## Phase 7: Main Page Assembly

### Task 7.1: Create Landing Page
**Objective**: Assemble all sections into main page
**Start**: All sections exist
**End**: Landing page renders completely
**Test**: All sections display in correct order with anchors

- Create `apps/web/app/[locale]/(site)/page.tsx`
- Import and render all sections
- Add proper section IDs for anchor navigation
- Include SEO metadata generation

### Task 7.2: Add Page-Level SEO
**Objective**: Configure metadata and structured data
**Start**: Landing page assembled
**End**: SEO metadata generates correctly
**Test**: Page title, description, OG tags are correct

- Add generateMetadata function to page
- Include German SEO content from PRD
- Add structured data for organization
- Configure alternate language links

---

## Phase 8: Legal Pages

### Task 8.1: Create Impressum Page
**Objective**: Build German legal imprint page
**Start**: Landing page complete
**End**: Impressum page renders with required info
**Test**: Impressum accessible via footer link

- Create `apps/web/app/[locale]/(legal)/impressum/page.tsx`
- Add placeholder legal content structure
- Include company information fields
- Style as legal document

### Task 8.2: Create Datenschutz Page
**Objective**: Build German privacy policy page
**Start**: Impressum page exists
**End**: Datenschutz page renders with privacy info
**Test**: Datenschutz accessible via footer link

- Create `apps/web/app/[locale]/(legal)/datenschutz/page.tsx`
- Add placeholder privacy policy structure
- Include GDPR compliance sections
- Style consistently with impressum

---

## Phase 9: SEO and Static Generation

### Task 9.1: Create Sitemap
**Objective**: Generate XML sitemap
**Start**: All pages exist
**End**: Sitemap includes all routes with locales
**Test**: sitemap.xml generates correctly

- Create `apps/web/app/sitemap.ts`
- Include landing page, impressum, datenschutz
- Add both German and English URLs
- Set proper priorities and change frequencies

### Task 9.2: Create Robots.txt
**Objective**: Configure search engine crawling
**Start**: Sitemap exists
**End**: Robots.txt allows proper crawling
**Test**: robots.txt generates with sitemap reference

- Create `apps/web/app/robots.ts`
- Allow crawling of all content
- Reference sitemap location
- Add any crawl-delay if needed

### Task 9.3: Add 404 Page
**Objective**: Create custom not found page
**Start**: Robots.txt exists
**End**: 404 page renders with navigation
**Test**: Invalid URLs show custom 404

- Create `apps/web/app/[locale]/not-found.tsx`
- Include branded 404 message
- Add navigation back to main sections
- Style consistently with site

---

## Phase 10: Analytics Integration

### Task 10.1: Add Analytics Provider
**Objective**: Integrate analytics tracking
**Start**: 404 page exists
**End**: Analytics events fire correctly
**Test**: Trigger and verify all tracking events

- Add analytics provider to root layout
- Configure Plausible or GTM based on env vars
- Test event firing for nav clicks, form interactions
- Verify mailto_initiated event works

### Task 10.2: Add Event Tracking
**Objective**: Implement all required analytics events
**Start**: Analytics provider works
**End**: All PRD events tracked
**Test**: Verify nav_quote_click, hero_quote_click, quote_form_opened, mailto_initiated

- Add event tracking to header CTA
- Add event tracking to hero CTA
- Add event tracking to quote form focus
- Add event tracking to mailto link click

---

## Phase 11: Responsive Design and Accessibility

### Task 11.1: Mobile Header and Navigation
**Objective**: Ensure header works on mobile
**Start**: Analytics tracking complete
**End**: Mobile navigation functions properly
**Test**: Header collapses correctly, mobile nav opens/closes

- Test header on mobile viewports
- Add hamburger menu if needed
- Ensure CTA remains accessible
- Test touch interactions

### Task 11.2: Mobile Section Optimization
**Objective**: Optimize all sections for mobile
**Start**: Mobile header works
**End**: All sections responsive
**Test**: All sections display correctly on mobile devices

- Test hero section mobile layout
- Verify service cards stack properly
- Check quote form mobile usability
- Ensure proper touch targets

### Task 11.3: Accessibility Audit
**Objective**: Ensure WCAG AA compliance
**Start**: Mobile optimization complete
**End**: Accessibility issues resolved
**Test**: Screen reader navigation, keyboard navigation, color contrast

- Test keyboard navigation throughout site
- Verify screen reader compatibility
- Check color contrast ratios
- Ensure proper focus management
- Test form accessibility with errors

### Task 11.4: Performance Optimization
**Objective**: Optimize loading performance
**Start**: Accessibility compliant
**End**: Performance metrics meet targets
**Test**: Lighthouse score >90 for performance

- Optimize images and add proper sizing
- Implement lazy loading for below-fold content
- Minimize JavaScript bundles
- Test Core Web Vitals metrics

---

## Phase 12: Testing and Quality Assurance

### Task 12.1: Cross-Browser Testing
**Objective**: Verify compatibility across browsers
**Start**: Performance optimized
**End**: Works on Chrome, Firefox, Safari, Edge
**Test**: Test on all target browsers

- Test Chrome latest
- Test Firefox latest  
- Test Safari latest
- Test Edge latest
- Test iOS/Android browsers

### Task 12.2: Quote Form End-to-End Testing
**Objective**: Verify complete quote flow
**Start**: Cross-browser testing complete
**End**: Quote form works from start to email
**Test**: Fill form, submit, verify email client opens with correct data

- Test form validation with invalid data
- Test form completion with all fields
- Verify mailto URL generation
- Test email client integration
- Test fallback instructions if mailto blocked

### Task 12.3: Content Validation Testing
**Objective**: Verify all content displays correctly
**Start**: Quote form tested
**End**: All content sections render properly
**Test**: Check all German content displays without errors

- Verify hero content displays correctly
- Check all service descriptions
- Verify industry needs display
- Check FAQ questions and answers
- Verify testimonials and about content

---

## Phase 13: Environment Configuration and Deployment Prep

### Task 13.1: Environment Configuration
**Objective**: Setup production environment variables
**Start**: Content validation complete
**End**: Environment variables documented and configured
**Test**: Build succeeds with production config

- Document required environment variables
- Create `.env.example` file
- Configure analytics provider settings
- Set up production email address
- Configure build settings

### Task 13.2: Production Build Testing
**Objective**: Verify production build works
**Start**: Environment configured
**End**: Static build generates successfully
**Test**: `pnpm build` completes without errors

- Run production build
- Test static export functionality
- Verify all routes generate correctly
- Check bundle sizes are reasonable

### Task 13.3: Final Integration Testing
**Objective**: Complete end-to-end system test
**Start**: Production build tested
**End**: All functionality verified in production build
**Test**: Full user journey works in production build

- Test complete user flow from landing to quote
- Verify all navigation anchors work
- Test quote form in production build
- Verify analytics tracking in production
- Check all legal page links

---

## Success Criteria

Each task is complete when:
1. **Functional**: The specific feature works as designed
2. **Tested**: The test criteria passes
3. **Integrated**: The change works with existing code
4. **Accessible**: Meets WCAG AA standards for the component
5. **Responsive**: Works on desktop, tablet, and mobile
6. **Typed**: TypeScript compiles without errors
7. **Linted**: Code passes ESLint rules

## Notes for Engineering LLM

- Complete tasks sequentially to avoid integration issues
- Run tests after each task before moving to the next
- Refer to PRD.MD and architecture.md for detailed specifications
- Focus on German content first (English is optional)
- Ensure accessibility and performance best practices
- No server-side functionality required - static site generation only
- Quote form uses mailto - no backend processing needed
