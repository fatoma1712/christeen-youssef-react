# Dr. Christeen Youssef — Project Documentation

> The single reference for this website: what it is, how it is built, what every part does, where the contact form sends its data, and how to run, configure and deploy it.
>
> Every statement below was checked against the source code in this repository. File paths are relative to the project root. Where something could not be verified, the text says **"Not identified in the source code"**.

---

## Table of Contents

- [A. Project Overview](#a-project-overview)
- [B. Project Structure](#b-project-structure)
- [C. Pages & Sections](#c-pages--sections)
- [D. Features & Functionality](#d-features--functionality)
- [E. Forms & Email Configuration](#e-forms--email-configuration)
- [F. Backend & API](#f-backend--api)
- [G. Environment Variables & Configuration](#g-environment-variables--configuration)
- [H. SEO & Performance](#h-seo--performance)
- [I. Security](#i-security)
- [J. Dependencies](#j-dependencies)
- [K. Deployment & Hosting](#k-deployment--hosting)
- [L. Maintenance & Troubleshooting](#l-maintenance--troubleshooting)
- [M. External Services & Integrations](#m-external-services--integrations)
- [N. Implementation Status Summary](#n-implementation-status-summary)

---

## A. Project Overview

### Identity and purpose

| Item | Value | Source |
| --- | --- | --- |
| Website name | Dr. Christeen Youssef | `src/components/site/seo.tsx` (`SITE_NAME`) |
| Canonical domain | `https://christeenyoussef.com` | `src/lib/site.ts` (`SITE_URL`) |
| Business type | Personal practice website of a physician: aesthetic dermatology, regenerative medicine, wound care and wellness | `src/components/site/seo.tsx` (`DEFAULT_DESCRIPTION`), `index.html` (keywords) |
| Industry | Healthcare / medical aesthetics | as above |
| Clinic | Everlast Wellness Medical Center, 446 Al Khaleej Al Arabi St, Al Bateen, Abu Dhabi, UAE | `src/data/schedule.ts` |
| Role shown | Founder & Medical Director | `src/data/schedule.ts` |
| Opening hours shown | Sunday – Friday, 11am – 6pm | `src/data/schedule.ts` |
| Public phone | +971 600 551615 | `src/data/schedule.ts` |
| Public email shown on Reach Me | customer.service@everlastwellness.com | `src/components/ui/contact.tsx` (`contactEmail` default) |

### Target audience and objectives

As the page copy and calls to action show:

- **Prospective patients**, mostly local to Abu Dhabi. The phone field defaults to the UAE (`FALLBACK_COUNTRY` in `src/components/ui/contact.tsx`). The site's aim is for them to book a consultation: every page leads to `/reach-me` through the header button, the CTA band and the hero buttons.
- **Peers and the medical community**: conference talks, research, partnerships and training, published on the blog (`src/data/blog.ts`) and on the About page (`src/components/about/about-body.tsx`).
- **Trust building**: before-and-after results, testimonials, credentials, partner logos and statistics.

### Feature summary

- Six public routes (Home, About Me, Before & After, Blog, Blog post, Reach Me), plus a 404 page and legacy redirects.
- Every route is **prerendered to static HTML at build time** and hydrated by React in the browser.
- A **contact form** that posts to an Express endpoint, which sends the enquiry by **SMTP (Nodemailer)** to the clinic's inbox.
- **Visitor country detection** that preselects the dial code in the phone field.
- Blog with **search, category filters, infinite loading**, a table of contents, share buttons, related posts and a photo lightbox.
- Before & After gallery with a **drag-to-compare slider** and a lightbox.
- Extensive scroll and entry animation (GSAP, Motion, CSS), all disabled by `prefers-reduced-motion`.
- SEO: per-page titles, descriptions, canonical URLs, Open Graph and Twitter cards, BreadcrumbList JSON-LD, sitemap.xml and robots.txt.
- Responsive images (AVIF + WebP srcsets and blur placeholders) generated at build time.

### Technologies (versions resolved from `package-lock.json`)

| Layer | Technology | Version |
| --- | --- | --- |
| UI library | React / React DOM | 19.2.7 |
| Router | React Router | 7.18.5 |
| Build tool | Vite | 8.3.5 |
| Language | TypeScript | 6.0.3 |
| Styling | Tailwind CSS (via `@tailwindcss/vite`) | 4.3.4 |
| Component primitives | Base UI (`@base-ui/react`), shadcn (`base-nova` style) | 1.7.0 / 4.19.0 |
| Head management | react-helmet-async | 3.0.0 |
| Forms | react-hook-form + `@hookform/resolvers` + Zod | 7.79.0 / 5.4.0 / 4.4.3 |
| Animation | GSAP (+ ScrollTrigger, SplitText, `@gsap/react`), Motion | 3.15.0 / 13.1.1 |
| Icons | lucide-react, react-icons | 1.33.0 / 5.7.0 |
| Images | vite-imagetools, sharp | 12.0.1 / 0.35.3 |
| Server | Express | 5.3.0 |
| Email | Nodemailer | 9.0.5 |
| Server middleware | compression, express-rate-limit | 1.8.2 / 8.7.3 |
| Server and prerender bundler | esbuild | 0.28.2 |
| Dev runner | tsx | 4.23.15 |
| Lint | ESLint, typescript-eslint, eslint-plugin-react-hooks | 9.39.4 / 8.61.0 / 7.1.1 |
| Node.js | `engines`: `^20.19.0 \|\| >=22.12.0`; `.node-version`: `24` | — |

---

## B. Project Structure

### Folder tree

The tree below excludes `node_modules/`, `dist/`, `.vite-cache/` and `responsive-qa/`: all are generated or local-only and listed in `.gitignore`.

```text
.
├── .env.example              # Template for the SMTP environment variables (placeholders only)
├── .gitignore                # Ignores node_modules, dist, .env*, caches, blog photo originals, responsive-qa
├── .node-version             # "24": the Node version the host uses
├── PROJECT_PLAN (1).md       # Original rebuild plan (CSS Modules era). Historical; does not describe the current code
├── README.md                 # Stack, scripts, layout, design tokens, Railway notes
├── PROJECT_DOCUMENTATION.md  # This file
├── components.json           # shadcn CLI config (style base-nova, aliases)
├── eslint.config.mjs         # ESLint flat config; ignores dist, node_modules, _legacy, .vite-cache
├── index.html                # HTML shell: boot scripts, <!--font-preloads-->, <!--app-head-->, <!--app-html--> slots
├── nixpacks.toml             # Nixpacks phases: install (npm ci --include=dev), build, start
├── package.json              # Scripts, dependencies, engines
├── package-lock.json         # Locked dependency tree
├── railway.json              # Railway build/start commands
├── tsconfig.json             # TS config (strict, bundler resolution, "@/*" → src/*)
├── vite.config.ts            # Vite + React + Tailwind + imagetools ("asset" image format); outDir dist/client
├── public/
│   ├── favicon.webp          # Favicon (linked from index.html)
│   └── icons.svg             # Not referenced anywhere in the code
├── scripts/
│   └── prerender.ts          # Build step: static HTML per route, 404.html, sitemap.xml, robots.txt, hero-images.json
├── server/
│   ├── index.ts              # Express app: scanner block, redirects, API, static hosting, 404
│   ├── contact.ts            # POST /api/contact: Zod validation + Nodemailer SMTP
│   └── country.ts            # GET /api/country: visitor country (Cloudflare header or ipapi.co)
├── src/
│   ├── main.tsx              # Browser entry: preloads current page chunk, then hydrates (or renders in dev)
│   ├── entry-server.tsx      # SSR entry used by the prerender: render(url), ROUTES, pageSource()
│   ├── App.tsx               # Shared chrome + <Routes> + in-app legacy redirects
│   ├── routes.tsx            # Code-split pages (splitPage), SPLIT_ROUTES, preloadPage()
│   ├── image-assets.d.ts     # Types for image imports (ImageAsset)
│   ├── vite-env.d.ts         # Vite client types
│   ├── pages/                # One component per route
│   │   ├── home.tsx · about.tsx · before-and-after.tsx · blog.tsx · blog-post.tsx · reach-me.tsx · not-found.tsx
│   ├── components/
│   │   ├── home/             # Home page sections (hero, about, trust, regenerative, treatments, results, stories, journal)
│   │   ├── about/            # About hero, body, expertise list
│   │   ├── blog/             # Blog hero (search + filters) and article parts (hero, body, figure, toc, stats, share, author)
│   │   ├── results/          # Before & After gallery
│   │   ├── sections/         # Blog index (listing)
│   │   ├── layout/           # Scroll progress bar, blog filter URL state
│   │   ├── providers/        # RouteScroll, ScrollMotion
│   │   ├── site/             # Design system: header, footer, mobile menu, buttons, SEO, breadcrumb, cards, lightbox…
│   │   └── ui/               # shadcn/Base UI primitives, Image, contact form, phone field, compare slider
│   ├── data/                 # Content: blog, services, schedule, socials, navigation, before-after, countries…
│   ├── lib/                  # gsap registry, email template, blog parsing/date/image helpers, prefetch, SITE_URL, cn()
│   ├── styles/globals.css    # Tailwind v4 theme tokens, type scale, animations, reduced-motion rules
│   ├── types/index.ts        # Shared TypeScript interfaces
│   └── assets/               # Photos, logos, partner marks, before/after pairs, font file
└── _legacy/                  # Pre-redesign components (CSS Modules). Excluded from tsconfig and ESLint; never compiled
```

### Entry points

| Context | Entry | What it does |
| --- | --- | --- |
| Browser | `index.html` → `src/main.tsx` | Imports fonts and CSS, wraps `<App />` in `HelmetProvider` + `BrowserRouter`, awaits `preloadPage(location.pathname)`, then `hydrateRoot` (prerendered HTML) or `createRoot().render` (dev server). |
| Prerender (build only) | `src/entry-server.tsx` | `render(url)` renders `<App />` inside `StaticRouter` with `renderToString`. Also exports `ROUTES`, `pageSource()` and `blogPosts`. |
| Prerender script | `scripts/prerender.ts` | Imports the SSR bundle, writes `dist/client/<route>/index.html`, `404.html`, `sitemap.xml`, `robots.txt` and `hero-images.json`. |
| Server | `server/index.ts` (compiled to `dist/node/server.js`) | Express: production serves `dist/client`; `--dev` mounts Vite middleware. |

### Routing structure

Client routes are defined in `src/App.tsx`. The server's handling is in `server/index.ts`.

| Path | Component | Server behaviour (production) |
| --- | --- | --- |
| `/` | `pages/home.tsx` | `dist/client/index.html` |
| `/about-me` | `pages/about.tsx` | `dist/client/about-me/index.html` |
| `/before-and-after` | `pages/before-and-after.tsx` | prerendered file |
| `/blog` | `pages/blog.tsx` | prerendered file |
| `/blog/:slug` | `pages/blog-post.tsx` (renders `NotFound` for an unknown slug) | prerendered file per post in `src/data/blog.ts`; unknown slug → 404 page with HTTP 404 |
| `/reach-me` | `pages/reach-me.tsx` | prerendered file |
| `/gallery` | `<Navigate to="/before-and-after">` | **301** → `/before-and-after` |
| `/publications` | `<Navigate to="/before-and-after">` | **301** → `/before-and-after` |
| `/appointment` | `<Navigate to="/reach-me">` | **301** → `/reach-me` |
| `/blogs/:slug` | `LegacyBlogPost` → `/blog/:slug` | **301** → `/blog/:slug` |
| `*` | `pages/not-found.tsx` | `dist/client/404.html` with status **404** |
| Any path ending in `/index.html` | — | **301** to the clean URL |
| Any path with a trailing slash | — | **301** to the path without it |
| Scanner probes (`wp-`, `.env`, `.git`, `*.php`, …) | — | **404** `text/plain` "Not Found", cached 1 h, `x-robots-tag: noindex` |

### Component tree

```text
<StrictMode>
 └─ <HelmetProvider>
     └─ <BrowserRouter> (StaticRouter during prerender)
         └─ <App>
             ├─ Skip link "Skip to content" (#content)
             ├─ <RouteScroll/>                     providers/route-scroll.tsx
             └─ <Preloader>                         site/preloader.tsx (provides usePageNavigation)
                 ├─ <ScrollProgress/>               layout/scroll-progress.tsx
                 ├─ <SiteHeader/>                   site/header.tsx
                 │    └─ <MobileMenu/>              site/mobile-menu.tsx
                 ├─ <ScrollMotion/>                 providers/scroll-motion.tsx
                 ├─ <Suspense fallback={null}>
                 │    └─ <Routes> → page (each page renders <Seo/> + its sections)
                 └─ <SiteFooter/>                   site/footer.tsx
```

### State management

There is no global store such as Redux or Zustand. State is held in these places:

- **Local React state** (`useState`), for example the contact form status, the lightbox index, the testimonial index and the results-carousel index.
- **react-hook-form** for the contact form fields (`src/components/ui/contact.tsx`).
- **URL query string as state** for the blog filters (`?q=` and `?category=`), read through `useSyncExternalStore` in `src/components/layout/blog-filters.ts`.
- **React context**: `NavigationContext` in `src/components/site/preloader.tsx` exposes `navigate()` for the page-transition fade.
- **sessionStorage** key `cy:preloaded`, which makes the full preloader play only once per session (`src/components/site/preloader.tsx`, `index.html`).
- **Module-level caches**: `prefetchPage` remembers paths already prefetched (`src/lib/prefetch-page.ts`); `splitPage` remembers loaded modules (`src/routes.tsx`).

---

## C. Pages & Sections

All page content is hard-coded in components or in `src/data/*.ts`. Nothing is loaded from a CMS or database at runtime.

### Home: `/` (`src/pages/home.tsx`)

`<Seo path="/" />` uses the default title and description. The sections, in order:

| # | Section | Component | Content | Behaviour | Data source |
| --- | --- | --- | --- | --- | --- |
| 1 | Hero | `components/home/hero.tsx` | Eyebrow "Aesthetic Dermatology · Abu Dhabi"; H1 "Discover Your Most Radiant Self"; intro paragraph; buttons "Book a consultation" (`/reach-me`) and "See real results" (`/before-and-after`); arch portrait; four stats (years, patients, industry awards, "Harvard Medical School") | Word-by-word reveal (`WordReveal`); counters count up on load (`Counter trigger="load"`) | `src/data/stats.ts` (12+, 22K+, 20+), `assets/about-me.jpeg` |
| 2 | About me | `components/home/about.tsx` | "Designed for results. Grounded in science."; short bio; three numbered principles; "Read full profile" (`/about-me`); ISDS podium photo with rotating gold seal; stats 5000+ procedures, 15+ publications, Harvard | Rotating badge | Inline constants |
| 3 | Built on Trust | `components/home/trust.tsx` | Four columns, each pairing a photo with a figure card (12+ years, 20+ awards, 22K+ patients, 15+ publications) | Scroll reveal | Inline constants |
| 4 | Regenerative Medicine & Tissue Repair | `components/home/regenerative.tsx` | Four focus areas (Cell-Based Therapies, SVF & Nanofat, Wound & Scar Healing, Tissue Bioengineering); "Explore treatment" button (`/before-and-after`) | `QuadrantGrid` | Inline constants |
| 5 | Treatments & Care | `components/home/treatments.tsx` | Eight treatment cards, each linking to `/before-and-after` | On desktop (≥961px) the section pins and the card track scrolls horizontally with a progress bar (GSAP ScrollTrigger), unless the browser supports CSS `animation-timeline: view()` or reduced motion is on | Inline constants + `assets/Clinical Expertise & Treatments/*` |
| 6 | Real Results | `components/home/results.tsx` | Stacked before/after card carousel showing the first 8 cases, with a "01 / 08" counter and "View full gallery" | Previous/next buttons cycle through cases; the card links to `/before-and-after` | `src/data/before-after.ts` |
| 7 | Patient Stories | `components/home/stories.tsx` | Testimonial carousel (starts at "Lamy S"); "Areas of expertise" list; partner logo marquee | Motion `AnimatePresence` cross-fade; `aria-live="polite"`; marquee loop | `src/data/testimonials.ts` (5 entries), `site/logo-marquee.tsx` |
| 8 | Journal | `components/home/journal.tsx` | "Insight, Research & News": newest post featured, next three as rows; "View all articles" (`/blog`) | Links to posts | `src/data/blog.ts`, sorted newest first |
| 9 | CTA band | `components/site/cta-band.tsx` (defaults) | "Ready to discover your best skin?"; "Book a consultation" + phone `tel:` button; clinic and hours | Text column and portrait rise in on scroll (CSS `scroll-rise` class, `src/styles/globals.css`) | `src/data/schedule.ts` |

### About Me: `/about-me` (`src/pages/about.tsx`)

Title "About Me"; the description is set in the page file.

| # | Section | Component | Content |
| --- | --- | --- | --- |
| 1 | Page hero | `components/about/about-hero.tsx` (uses `PageHero`) | Breadcrumb; H1 "Dr. Christeen *Youssef*"; credentials line; tagline "Where Clinical Excellence Meets Scientific Innovation"; cut-out portrait in an arch with a rotating badge |
| 2 | The practice | `about-body.tsx` (`practice-title`) | Two cards: Everlast Wellness Medical Center, and The International Medical Community; figures from `src/data/stats.ts` |
| 3 | Areas of expertise | `about-body.tsx` + `about/expertise-list.tsx` | "A Career Built on Science, Innovation & Education". Sticky heading; the active row tracks scroll on desktop |
| 4 | International Training & Medical Education | `about-body.tsx` (`training-title`) | "Empowering Healthcare Professionals Through Knowledge"; "Book" button (`/reach-me`); `QuadrantGrid` of training; "Conferences & Scientific Speaking" `Timeline` |
| 5 | Research & Regenerative Medicine | `about-body.tsx` (`research-title`) | Research areas; "Awards & Recognition" |
| 6 | Medical Leadership / Medical Education | `about-body.tsx` (`founder-title`, `education-title`) | "Founder & Medical Director — Everlast Wellness Medical Center", plus the education panel |
| 7 | Beyond the Clinic | `about-body.tsx` (`closing-title`) | Closing statement; buttons to `/blog?category=conference`, `/blog?category=workshop`, `/blog?category=research`, and "Book a Consultation" (`/reach-me`); partner logo marquee |
| 8 | CTA band | `site/cta-band.tsx` | Default CTA |

Data source: `src/data/about.ts` (`disciplines`, `training`, `conferences`, `researchAreas`, `awards`, `aboutLinks`), `src/data/stats.ts`, `src/data/schedule.ts`.

### Before & After: `/before-and-after` (`src/pages/before-and-after.tsx`)

| # | Section | Component | Content / behaviour |
| --- | --- | --- | --- |
| 1 | Page hero | `results/results-gallery.tsx` → `PageHero` | "Real *results*", plus the intro "Drag the handle to compare." |
| 2 | Gallery | `results/results-gallery.tsx` + `site/before-after-card.tsx` + `ui/compare-slider.tsx` | All 12 cases in a 1/2/3-column grid. Dragging the grip compares the images; clicking the photo opens the lightbox (`site/lightbox.tsx`), where a drag can start anywhere. The first card shows a one-time slider "hint". |
| 3 | Disclaimer | same file | "Individual results vary. Images are of real patients, shown with consent, and are not a guarantee of outcome." |
| 4 | CTA band | `site/cta-band.tsx` | "Every result starts with a conversation" → "Let's talk" (`/reach-me`) |

Data source: `src/data/before-after.ts`. All 12 cases still carry `treatment: 'TODO'` and `category: 'Uncategorized'`, so on screen they are titled "Case 01" to "Case 12" (`caseTitle()`).

### Blog: `/blog` (`src/pages/blog.tsx` → `components/sections/blog-index.tsx`)

| # | Section | Component | Content / behaviour |
| --- | --- | --- | --- |
| 1 | Page hero with search and filters | `blog/blog-hero.tsx` | "Insight, research & *results*". A search input (Ctrl/⌘+K focuses it, Esc clears it), a live result count and category chips (`site/filter-chips.tsx`). State lives in the URL (`?q=`, `?category=`, or a `#category` hash). |
| 2 | Featured article | `sections/blog-index.tsx` | Shown only when no filter is active. It is `blogPosts[0]`, the first entry in the data array. |
| 3 | All articles / Search results / category | `sections/blog-index.tsx` + `site/article-card.tsx` | Grid of `ArticleCard`. Shows 8 at a time and loads 8 more when a sentinel comes within 800px (IntersectionObserver). The empty state offers a "Clear filters" button. |

The search matches title, excerpt and category, case-insensitively (`blog-index.tsx`).

### Blog post: `/blog/:slug` (`src/pages/blog-post.tsx`)

| # | Section | Component | Content / behaviour |
| --- | --- | --- | --- |
| 1 | Article hero | `blog/article-hero.tsx` | Breadcrumb Home › Blog › title (shortened to 40 characters); category eyebrow; date and read time; cover photo (click to enlarge) |
| 2 | Contents (desktop) | `blog/article-toc.tsx` (`ArticleToc`) | Sticky "On this page"; the active section is tracked by IntersectionObserver. Shown only when there are ≥2 headings. |
| 3 | Contents (mobile) | `ArticleTocToggle` | Collapsible "On this page" |
| 4 | Headline stats | `blog/article-stats.tsx` | Only when the post defines `stats` |
| 5 | Body | `blog/article-body.tsx` + `blog/article-figure.tsx` | Content parsed by `src/lib/blog-content.ts` into sections (prose, FAQ accordion, takeaways, references, abstract, case-study cards) with figures and gallery photos placed inline |
| 6 | Share rail (desktop) | `blog/article-share.tsx` (`layout="rail"`) | Copy link, WhatsApp, LinkedIn, Facebook |
| 7 | Sign-off | `blog/article-author.tsx` + `ArticleShare` (mobile) | Author portrait, name and title, "Read full profile →" |
| 8 | Earlier / Later | `blog-post.tsx` | Chronological neighbours |
| 9 | Keep reading | `site/article-row.tsx` | Up to 3 related posts (same category first) |
| 10 | CTA band | `site/cta-band.tsx` | "Every result starts with a conversation" |
| — | Lightbox | `site/lightbox.tsx` | Cover + body photos |

**Blog posts** (`src/data/blog.ts`, 10 posts):

| Slug | Category | Date (DD/MM/YYYY) |
| --- | --- | --- |
| `german-university-scientific-collaboration-agreement` | PARTNERSHIP | 03/02/2026 |
| `american-board-cooperation-agreement` | PARTNERSHIP | 09/02/2026 |
| `isds-regenerative-dermatology-leadership` | CONFERENCE | 16/10/2025 |
| `sabah-al-emarat-revolutionary-scarfree` | MEDIA | 01/06/2025 |
| `svf-diabetic-foot-treatment` | CONFERENCE | 15/03/2025 |
| `international-conference-journals` | CONFERENCE | 09/01/2024 |
| `success-story-client-everlast` | TESTIMONIAL | 01/06/2025 |
| `botulinum-neurotoxin-consensus` | RESEARCH | 01/06/2025 |
| `advance-thread-lifting-techniques` | CONFERENCE | 01/06/2025 |
| `hands-on-laser-ebd-teaching-courses` | WORKSHOP | 08/01/2024 |

### Reach Me: `/reach-me` (`src/pages/reach-me.tsx` → `src/components/ui/contact.tsx`)

| # | Section | Content |
| --- | --- | --- |
| 1 | Page hero | "Every result starts with a *conversation*" |
| 2 | Clinic details (left, ink panel) | Clinic name and address (links to Google Maps directions), hours, `tel:` phone link, `mailto:` customer service email, social links, illustrated `MapCard` (a drawn SVG, not an embedded map) |
| 3 | Contact form (right) | "Let's talk" form. See [Section E](#e-forms--email-configuration). |

### 404: `src/pages/not-found.tsx`

"404 / Page not found / The page you are looking for has moved or no longer exists." with a "Back home" button. `<Seo noindex>` sets `robots: noindex, follow`.

### Shared components

| Component | File | Where used |
| --- | --- | --- |
| Header (fixed; turns compact and solid after 40px of scroll; desktop nav + "Book a consultation") | `site/header.tsx` | All pages (`App.tsx`) |
| Mobile menu (full-screen Base UI Dialog, focus trap, Esc, scroll lock) | `site/mobile-menu.tsx` | Inside the header, below `lg` |
| Footer (logo, nav, socials, address, phone, ©year) | `site/footer.tsx` | All pages |
| Preloader + page-transition fade | `site/preloader.tsx` | Wraps the whole app |
| Scroll progress bar | `layout/scroll-progress.tsx` | All pages |
| Seo (head tags) | `site/seo.tsx` | Every page |
| PageHero + PageBreadcrumb (with JSON-LD) | `site/page-hero.tsx`, `site/page-breadcrumb.tsx` | About, Before & After, Blog, Blog post, Reach Me |
| CTA band | `site/cta-band.tsx` | Home, About, Before & After, Blog post |
| Button (link or button, variants) | `site/button.tsx` | Throughout |
| TransitionLink (fade navigation + prefetch on hover/focus) | `ui/transition-link.tsx` | All internal links |
| Image (responsive AVIF/WebP, blur, priority/preload) | `ui/image.tsx` | Throughout |
| Lightbox | `site/lightbox.tsx` | Before & After, Blog post |
| CompareSlider / BeforeAfterCard | `ui/compare-slider.tsx`, `site/before-after-card.tsx` | Before & After |
| LogoMarquee (9 partner marks) | `site/logo-marquee.tsx` | Home (Stories), About (closing) |
| SocialLinks | `site/social-links.tsx` | Footer, Reach Me |
| MapCard | `site/map-card.tsx` | Reach Me |
| ArticleCard / ArticleRow | `site/article-card.tsx`, `site/article-row.tsx` | Blog, Blog post |
| FilterChips | `site/filter-chips.tsx` | Blog hero; `filterChip()` also styles the article category label |
| Counter, WordReveal, RotatingBadge, Timeline, NumberedRows, QuadrantGrid | `site/*.tsx` | Home and About |
| Layout primitives (`Container`, `Section`, `Eyebrow`, `SPLIT`, `BAND_Y`) | `site/layout.tsx` | Throughout |

---

## D. Features & Functionality

| Feature | Status | Details / files |
| --- | --- | --- |
| Desktop navigation | Implemented | `site/header.tsx`. Items come from `src/data/navigation.ts` (Home, About Me, Before & After, Blog, Reach Me). The active item is underlined in gold and gets `aria-current="page"` (`site/active-path.ts`; an article keeps "Blog" active). |
| Mobile navigation | Implemented | `site/mobile-menu.tsx`. Full-screen overlay with numbered links, "Book a consultation", phone and hours. |
| Page transitions | Implemented | `usePageNavigation()` in `site/preloader.tsx`: a 200ms ink fade in, then the route change, then a 300ms fade out. Modified clicks (ctrl/cmd/shift/alt or middle-click) go to the browser. |
| Prefetch on hover/focus | Implemented | `lib/prefetch-page.ts`: loads the page chunk and preloads its hero image from `/hero-images.json`. |
| Scroll reset on route change | Implemented | `providers/route-scroll.tsx`. Reloads also start at the top (`index.html` boot script). |
| First-visit preloader | Implemented | Holds for 900ms–2.5s, once per session; failsafes after 3s (CSS) and 4s (boot script); hidden by `<noscript>`. |
| Contact form + email | Implemented | See [Section E](#e-forms--email-configuration). |
| Country detection for the phone field | Implemented | `GET /api/country` (`server/country.ts`). Falls back to the UAE. |
| Country code picker with search | Implemented | `ui/phone-field.tsx`. 249 countries (`data/countries.ts`); keyboard navigation (↑/↓/Enter/Esc); flags from flagcdn.com. |
| Blog search | Implemented | Client-side, over title, excerpt and category; state in the URL. |
| Blog category filter | Implemented | Six categories present in the data: PARTNERSHIP, CONFERENCE, MEDIA, TESTIMONIAL, RESEARCH, WORKSHOP. |
| Blog infinite loading | Implemented | 8 per batch (IntersectionObserver). |
| Article table of contents | Implemented | Desktop sticky, mobile collapsible. |
| Article share (copy, WhatsApp, LinkedIn, Facebook) | Implemented | `blog/article-share.tsx`. Clipboard API with an `execCommand` fallback. |
| Article lightbox | Implemented | `site/lightbox.tsx`. ←/→ to page, Esc to close. |
| Before/after compare slider | Implemented | Mouse, touch and keyboard (arrows ±5%, Home/End). |
| Before & After category filter | **Not implemented** | `data/before-after.ts` has a `category` field described as the "Filter group on the Before & After page", and `filter-chips.tsx` says it is used by the Before & After hero. `results-gallery.tsx` renders no filter, and every case is "Uncategorized". |
| Before & After treatment labels | **Partially implemented** | All 12 cases are `treatment: 'TODO'` (marked `TODO(labels)` in the data file). |
| Testimonials carousel | Implemented | `home/stories.tsx` |
| Results carousel (Home) | Implemented | `home/results.tsx` |
| Horizontal pinned treatments scroller | Implemented | `home/treatments.tsx` (desktop, GSAP) |
| Scroll-reveal system | Implemented | `providers/scroll-motion.tsx` supports `data-reveal`, `data-reveal-group`/`data-reveal-item`, `data-reveal-img`, `data-parallax`, `data-word-fill` and `data-rise`. Only `data-reveal`, `data-reveal-group` and `data-reveal-item` are used in markup at present. The other four are supported but unused. CSS scroll-timeline classes such as `scroll-rise` (`src/styles/globals.css`) drive further effects. |
| Animated counters, word reveal, rotating badge, logo marquee, timeline | Implemented | `site/counter.tsx`, `site/word-reveal.tsx`, `site/rotating-badge.tsx`, `site/logo-marquee.tsx`, `site/timeline.tsx` |
| Authentication / user accounts | **Not implemented** | No login, sessions or user model anywhere in the code. |
| Payments / online booking | **Not implemented** | "Book a consultation" links to the contact form, not to a booking system. |
| Analytics / tracking | **Not implemented** | Not identified in the source code. |
| Map | Implemented (static illustration) | `site/map-card.tsx`: an SVG drawing that links to Google Maps. No map API. |
| Newsletter / comments | **Not implemented** | Not identified in the source code. |
| Dark mode | **Not implemented** | `next-themes` is installed and imported only by the unused `ui/sonner.tsx`. |

### Accessibility features (implemented)

- A "Skip to content" link targets `#content`; every page's `<main>` has `id="content"` (`App.tsx`).
- Landmarks and labels: `nav aria-label="Primary"`, `"Footer"`, `"On this page"`, `"More articles"`; sections use `aria-labelledby`.
- `aria-current="page"` marks the active navigation link.
- `aria-live="polite"` on the contact form status, blog result counts, the testimonial quote and the share "Copied" status.
- The form uses `aria-invalid` on invalid fields, `<Label htmlFor>`, and a `<fieldset>`/`<legend>` for interests.
- Dialogs (mobile menu, lightbox) use Base UI, which provides the focus trap, Esc to close, scroll lock and focus return.
- The phone picker has `aria-haspopup="listbox"`, `aria-expanded`, `role="listbox"`/`role="option"` and `aria-selected`.
- `prefers-reduced-motion` is honoured: GSAP effects are skipped (`lib/gsap.ts` `prefersReducedMotion()`), and CSS rules in `src/styles/globals.css` (lines ~295, ~752) remove animations.
- Colour contrast: the README documents gold-deep with white text at 4.5:1 for every gold surface that carries text.
- Decorative images use `alt=""`; content images have descriptive alt text.
- Form inputs stay at 16px on touch devices so iOS does not zoom (`pointer-coarse:text-base`).

---

## E. Forms & Email Configuration

### Form inventory

| # | Form | File | Reaches a backend? |
| --- | --- | --- | --- |
| 1 | **Contact / consultation enquiry** ("Let's talk") | `src/components/ui/contact.tsx`, used on `/reach-me` | **Yes**: `POST /api/contact` → SMTP email |
| 2 | Blog search | `src/components/blog/blog-hero.tsx` | **No.** `onSubmit` calls `preventDefault()`. Filtering is purely client-side and updates the URL query string. |

No other `<form>` elements exist in the compiled source. `_legacy/` contains older `ContactPage.tsx` and `AppointmentPage.tsx` forms, but that folder is excluded from compilation and is not shipped.

---

### Form 1: Contact enquiry

**Purpose:** let a prospective patient send an enquiry to the clinic.
**Page:** `/reach-me`. **Component:** `ContactSection` in `src/components/ui/contact.tsx`.

#### Fields

| Field (sent as) | Label | Input type | Required | Client validation (exact message) | Server validation (exact message) |
| --- | --- | --- | --- | --- | --- |
| `name` | "Your name" | text, `autocomplete="name"` | Yes | trimmed, min 2 chars → "Please enter your name." | trimmed, min 2 → "Invalid name." |
| `phone` | "Phone" | Country picker (button + searchable listbox) + `type="tel"` input, `autocomplete="tel-national"`, placeholder "50 123 4567" | Yes | trimmed, min 1 → "Please enter a contact number."; digits only between 5 and 15 → "Please enter a valid contact number." | trimmed, min 5 chars → "Invalid phone." |
| `email` | "Email" | `type="email"`, `autocomplete="email"` | Yes | `z.email` → "Please enter a valid email address." | `z.email` → "Invalid email." |
| `message` | "How can we help?" | textarea (4 rows) | Yes | trimmed, min 10 → "Please tell us a little more — at least a sentence." | trimmed, min 10 → "Message too short." |
| Interests (no field of its own) | "I'm interested in (optional)" | Checkboxes, one per service in `src/data/services.ts`: Acne Treatment, Cosmetic Dermatology, Eczema and Psoriasis Management, Hair Loss Treatment, Skin Rejuvenation and Anti-Aging, Allergy Testing and Treatment | No | — | — (appended to `message`) |
| `subject` (hidden, fixed) | — | not shown | Always sent | — | trimmed, min 2 → "Invalid subject." |

How the values are combined before sending (`onValid` in `contact.tsx`):

- `phone` is sent as `"<dialCode> <national number>"`, for example `"+971 50 123 4567"`.
- `message` gets `"\n\nInterested in: <comma-separated services>"` appended when any interest is ticked.
- `subject` is always the constant `"Consultation enquiry — website"`.

The form uses `noValidate`, so browser validation is off and Zod (via `zodResolver`) does all client-side validation. Field errors render under each field in red (`FieldError`).

#### Submission

| Item | Value |
| --- | --- |
| Method | `fetch('/api/contact', { method: 'POST', headers: { 'Content-Type': 'application/json' }, body: JSON.stringify({...}) })` |
| Endpoint | `POST /api/contact` on the same origin (`server/index.ts` → `server/contact.ts`) |
| Middleware on the route | `limitContact` (rate limit) → `express.json({ limit: '20kb' })` → `contact` handler |
| Data storage | **Nowhere.** The submission is not written to any database or file; it exists only in the email. |
| Email service | **Nodemailer** over **SMTP** (`server/contact.ts`). The provider is whatever host `EMAIL_HOST` names; no specific provider is identified in the source code. |
| SMTP options | `host: EMAIL_HOST`; `port: Number(EMAIL_PORT) \|\| 587`; `secure: EMAIL_SECURE === 'true'`; `requireTLS: true`; `tls: { rejectUnauthorized: false, minVersion: 'TLSv1.2' }`; `auth: { user: EMAIL_USER, pass: EMAIL_PASS }`. The transporter is created lazily on the first send and reused. |
| From | `"Dr. Christeen Youssef" <${EMAIL_USER}>` |
| To | `EMAIL_TO`; if unset, the hard-coded fallback `customer.service@everlastwellness.com` |
| Reply-To | The submitter's email (`data.email`), so replying in the inbox answers the patient |
| CC / BCC | Not configured |
| Subject | `` `${subject} — ${name}` ``. With the fixed subject this is `Consultation enquiry — website — <Name>`. |
| HTML body | `renderContactEmail(data, year)` in `src/lib/email-template.ts`: a 600px branded card with the header "Dr. Christeen Youssef / Aesthetic Dermatology & Wellness / New Contact Form Submission", rows for Name, Phone, Email (`mailto:` link) and Subject, a Message panel (`white-space: pre-wrap`) and the footer "© {year} Dr. Christeen Youssef · Aesthetic Dermatology · Abu Dhabi, UAE". Every value is HTML-escaped (`escapeHtml`). |
| Plain-text body | `renderContactText(data)`: `Name:`, `Phone:`, `Email:`, `Subject:` lines, a blank line, then `Message:` and the message |
| Confirmation email to the user | **Not sent.** Only one email goes out, to the clinic. |
| Spam protection | **Rate limit only**: 5 requests per visitor per 15 minutes (`express-rate-limit`, keyed on `cf-connecting-ip`, otherwise the proxy-resolved IP, with IPv6 grouped by /56). **No honeypot and no CAPTCHA.** |
| Body size limit | 20 KB JSON |

#### Responses the user can see

| Situation | HTTP status | Response body | Message shown in the form |
| --- | --- | --- | --- |
| Client validation fails | — (no request) | — | The per-field messages listed above |
| Sent successfully | 200 | `{ success: true, message: 'Email sent successfully.', messageId }` | "Thank you — your message is on its way. We will be in touch shortly." The form and interests are reset. |
| Server validation fails | 400 | `{ success: false, errors: [<messages>] }` | The first message in `errors`, for example "Invalid phone." |
| Malformed JSON | 400 | `{ success: false, error: 'Invalid JSON body.' }` | "Invalid JSON body." |
| Rate limit exceeded | 429 | `{ success: false, error: 'Too many messages. Please try again later, or call the clinic.' }` (plus `RateLimit-*` draft-8 headers) | "Too many messages. Please try again later, or call the clinic." |
| SMTP failure (bad credentials, host unreachable, missing config) | 500 | `{ success: false, error: 'Failed to send message. Please try again.' }`. The details are logged server-side only (`console.error('Contact form send failed:', …)`). | "Failed to send message. Please try again." |
| Body larger than 20 KB | 413 (Express default error handler, not JSON) | HTML error page | "Something went wrong. Please try again, or call the clinic." (the body is not JSON) |
| Network failure / server unreachable | — | — | "We could not reach the server. Please check your connection, or call the clinic." |

While a request is in flight the button reads "Sending…" and is disabled.

#### Related environment variables

`EMAIL_HOST`, `EMAIL_PORT`, `EMAIL_SECURE`, `EMAIL_USER`, `EMAIL_PASS`, `EMAIL_TO`. See [Section G](#g-environment-variables--configuration).

#### End-to-end flow

```text
User clicks "Send a message"
 │
 ├─1 react-hook-form runs zodResolver(contactSchema)  [client]
 │     ✗ invalid → per-field errors shown, nothing sent
 │
 ├─2 onValid(): clear status; append "Interested in: …" to message;
 │     phone = "<dialCode> <number>"; subject = "Consultation enquiry — website"
 │
 ├─3 fetch POST /api/contact (JSON)
 │     ✗ network error → "We could not reach the server…"
 │
 ├─4 Express: PROBE filter (path is not a probe) → route match
 ├─5 limitContact: >5 requests / 15 min from this visitor
 │     ✗ 429 "Too many messages…"
 ├─6 express.json({limit:'20kb'})
 │     ✗ malformed → 400 "Invalid JSON body."   ✗ too large → 413 (generic client message)
 ├─7 contactSchema.safeParse(body)  [server, Zod]
 │     ✗ 400 { errors: [...] } → first error shown
 ├─8 recipient = EMAIL_TO ?? 'customer.service@everlastwellness.com'
 ├─9 getTransporter() (created once from EMAIL_* variables)
 ├─10 transporter.sendMail({ from, to, replyTo, subject, text, html })
 │     ✗ any SMTP error → console.error + 500 "Failed to send message…"
 └─11 200 { success: true } → success message, form reset
```

Nothing is persisted at any step. If SMTP fails, the enquiry is lost, and the user is told to try again or call.

---

### Endpoints and forms that do not connect

- **Backend endpoints not used by any form:** `GET /api/country` is called by the contact form's `useEffect` to preselect a dial code, but it is not a form submission. No other unused API endpoints exist.
- **Forms that do not reach any backend:** the blog search form (by design).
- **Comment mismatch:** `src/components/ui/contact.tsx` says its schema "Mirrors the zod schema in app/api/contact/route.ts". That path does not exist; it dates from the earlier Next.js version. The real server schema is in `server/contact.ts`, and the two schemas differ:
  - the client requires 5–15 **digits** in the phone; the server requires at least 5 **characters**;
  - the client error messages are friendlier than the server's.

---

## F. Backend & API

### Technology and architecture

- **Express 5** on Node.js, in one file per concern: `server/index.ts` (app, middleware, routing, static hosting), `server/contact.ts` and `server/country.ts`.
- The server is compiled by esbuild to `dist/node/server.js` (ESM, target node20.19, packages kept external), so there is no TypeScript at runtime.
- The same process serves the website and the API on one origin and one port (`PORT`, default `3000`).
- **Dev mode** (`npm run dev` passes `--dev`): Vite runs in middleware mode (`appType: 'spa'`) with hot reload and client-side rendering only.
- **Production** (`npm start`): serves the prerendered `dist/client`.
- `.env` in the project root is loaded with `process.loadEnvFile` if it exists. It never overrides variables that are already set.

### Middleware, in execution order (`server/index.ts`)

1. `app.disable('x-powered-by')`
2. `app.set('trust proxy', 1)`: trusts one proxy hop. The code comment names Railway and Cloudflare.
3. `compression()`: gzip responses.
4. **Scanner-probe filter**: a regex `PROBE` answers 404 `text/plain` "Not Found" with `cache-control: public, max-age=3600` and `x-robots-tag: noindex`.
5. **Legacy redirects** (301): `/gallery`, `/appointment`, `/publications`, `/blogs/:slug`.
6. **`/index.html` canonicalisation** (301).
7. **API routes**: `POST /api/contact` (rate limit → JSON parser → handler) and `GET /api/country` (rate limit → handler).
8. **`/api` 404**: `{ error: 'Not found.' }`.
9. **`/api` error handler**: malformed JSON → 400; anything else is passed on.
10. Dev: Vite middlewares. Production: `express.static(dist/client)` (no index, no redirect; `/assets/*` gets `public, max-age=31536000, immutable`, everything else `public, max-age=0, must-revalidate`) → clean-URL handler (strips trailing slashes, serves `<path>/index.html`) → final 404 with `404.html`.

### Endpoints

#### `POST /api/contact`

See [Section E](#e-forms--email-configuration) for full details.

| | |
| --- | --- |
| Request body | `{ name: string, phone: string, email: string, subject: string, message: string }` (JSON, ≤20 KB) |
| 200 | `{ success: true, message: 'Email sent successfully.', messageId: string }` |
| 400 | `{ success: false, errors: string[] }` (validation) or `{ success: false, error: 'Invalid JSON body.' }` |
| 429 | `{ success: false, error: 'Too many messages. Please try again later, or call the clinic.' }` |
| 500 | `{ success: false, error: 'Failed to send message. Please try again.' }` |
| Rate limit | 5 per 15 min per visitor |

#### `GET /api/country`

| | |
| --- | --- |
| Purpose | Return the visitor's ISO country code so the phone field can preselect a dial code |
| Logic (`server/country.ts`) | 1) If the `cf-ipcountry` header (set by Cloudflare) has 2 letters, return it. 2) Otherwise take the client IP from `x-forwarded-for` (first entry) or `x-real-ip`; if it is missing or a loopback address, return `null`. 3) Use the in-memory memo (1 h TTL, max 500 IPs, oldest evicted first) if it has an entry. 4) Otherwise fetch `https://ipapi.co/<ip>/json/` with a 3s timeout and memoise the result, including `null` on failure. |
| 200 | `{ countryCode: "AE" }` or `{ countryCode: null }`, with header `cache-control: private, max-age=86400` |
| 429 | `{ countryCode: null }` (30 requests/min per visitor) |

#### Any other `/api/*`

404 `{ error: 'Not found.' }`.

### Controllers, services and helpers

| File | Role |
| --- | --- |
| `server/contact.ts` | Zod `contactSchema`, lazy Nodemailer transporter (`getTransporter`), `contact` handler |
| `server/country.ts` | `country` handler, memo `Map`, `remember()`, `answer()` |
| `src/lib/email-template.ts` | `renderContactEmail()` (HTML, escaped), `renderContactText()` (plain text), `ContactSubmission` type. Shared between the server and `src`. |

### Database

**None.** There are no database connections, ORMs or models. All content is static TypeScript data in `src/data/`. Form submissions are not stored.

### External APIs called by the backend

- `https://ipapi.co/<ip>/json/`: IP geolocation, used only when the Cloudflare country header is missing.
- The SMTP server at `EMAIL_HOST`.

---

## G. Environment Variables & Configuration

### Variables referenced in code

Found by searching for `process.env` and `import.meta.env`. **No `import.meta.env` variables exist, so no environment variable is included in the public frontend bundle.**

| Variable | Used in | Purpose | Required | Default | Safe example |
| --- | --- | --- | --- | --- | --- |
| `PORT` | `server/index.ts` | HTTP port | No | `3000` | `3000` |
| `EMAIL_HOST` | `server/contact.ts` | SMTP host | **Yes**, for email to work | none (Nodemailer falls back to its own default) | `smtp.example.com` |
| `EMAIL_PORT` | `server/contact.ts` | SMTP port | No | `587` | `587` |
| `EMAIL_SECURE` | `server/contact.ts` | `'true'` = implicit TLS (typically port 465); anything else = STARTTLS (TLS is still required by `requireTLS: true`) | No | `false` | `false` |
| `EMAIL_USER` | `server/contact.ts` | SMTP username **and** the From address | **Yes** | none (the From would read `<undefined>`) | `no-reply@example.com` |
| `EMAIL_PASS` | `server/contact.ts` | SMTP password | **Yes** | none | `your-smtp-password` |
| `EMAIL_TO` | `server/contact.ts` | Recipient of enquiries | No | `customer.service@everlastwellness.com` | `inbox@example.com` |

**Where they are loaded from:** real environment variables (on the host), then `./.env` if the file exists (`process.loadEnvFile`, `server/index.ts`). Variables already set are never overwritten. `.env`, `.env*.local`, `*.local` and `server/.env` are git-ignored. `.env.example` is the committed template; its values are placeholders, except `EMAIL_TO`, which holds the business inbox address.

**Not an environment variable:** the canonical domain is the constant `SITE_URL` in `src/lib/site.ts`.

### Configuration files

| File | Controls |
| --- | --- |
| `package.json` | Scripts, dependencies, `engines` (Node `^20.19.0 \|\| >=22.12.0`), `overrides` (`@babel/plugin-transform-runtime`) |
| `vite.config.ts` | Plugins (React, Tailwind, imagetools), `@` alias, `cacheDir: .vite-cache`, `build.outDir: dist/client`, `manifest: true`, `ssr.noExternal` for fonts and react-icons. Every image under `src/assets` is cut to widths `[256, 384, 640, 750, 828, 1080, 1200, 1920, 2048]` (up to the original size) in AVIF + WebP at quality 75, with a 16px blur placeholder. |
| `tsconfig.json` | Strict TS; includes `src`, `server`, `scripts`, `vite.config.ts`; excludes `_legacy` |
| `eslint.config.mjs` | ESLint recommended + typescript-eslint + react-hooks; `_`-prefixed unused vars are allowed |
| `components.json` | shadcn CLI settings. Note: `tailwind.css` points to `src/app/globals.css`, which does not exist; the real file is `src/styles/globals.css`. `rsc: true` is also left over from Next.js. |
| `index.html` | HTML shell, `theme-color`, `author`, `keywords`, favicon, reload-scroll and preloader boot scripts |
| `src/styles/globals.css` | Tailwind v4 theme tokens (colours, fonts), type-scale utilities, animations, reduced-motion rules |
| `railway.json` | Railway `buildCommand: npm run build`, `startCommand: npm start` |
| `nixpacks.toml` | Install `npm ci --include=dev`, build `npm run build`, start `npm start` |
| `.node-version` | `24` |
| `.gitignore` | See the folder tree |

---

## H. SEO & Performance

### Titles and descriptions

Set by `<Seo>` in `src/components/site/seo.tsx`. The title template is `"<title> — Dr. Christeen Youssef"`.

| Page | `<title>` | Meta description |
| --- | --- | --- |
| `/` | Dr. Christeen Youssef — Aesthetic Dermatology & Wellness \| Abu Dhabi | Dr. Christeen Youssef — aesthetic dermatology, advanced wound care and wellness in Abu Dhabi, UAE. Evidence-based treatment with an emphasis on natural, lasting results. |
| `/about-me` | About Me — Dr. Christeen Youssef | The training, research and clinical philosophy behind Dr. Christeen Youssef's practice in Abu Dhabi. |
| `/before-and-after` | Before & After — Dr. Christeen Youssef | Documented patient results across aesthetic dermatology, scar revision and regenerative treatments. |
| `/blog` | Blog — Dr. Christeen Youssef | Articles on dermatology, regenerative medicine and wound care from Dr. Christeen Youssef. |
| `/blog/:slug` | `<post title> — Dr. Christeen Youssef` | The post's `excerpt` |
| `/reach-me` | Reach Me — Dr. Christeen Youssef | Contact Dr. Christeen Youssef's clinic in Abu Dhabi, UAE. |
| 404 | Page not found — Dr. Christeen Youssef | default; `robots: noindex, follow` |

Every page also gets `<link rel="canonical">` (from `SITE_URL` + path) and `robots: index, follow`. `index.html` adds `author` and `keywords` meta tags.

### Open Graph and Twitter

- `og:type` (`website`, or `article` for posts), `og:locale=en_AE`, `og:site_name`, `og:url`, `og:title`, `og:description`.
- `twitter:card=summary_large_image`, `twitter:title`, `twitter:description`.
- Non-article pages share the social title "Dr. Christeen Youssef — Aesthetic Dermatology & Wellness" and the description "Aesthetic dermatology, advanced wound care and wellness in Abu Dhabi, UAE."
- `og:image` / `twitter:image` (with width and height) are emitted **only for blog posts**, which use the post cover. Other pages have **no social image**.

### Sitemap and robots.txt

Both are generated by `scripts/prerender.ts` at build time.

- `sitemap.xml` lists `/` (1.0), `/about-me` (0.9), `/before-and-after` (0.8), `/blog` (0.8) and `/reach-me` (0.7), all `monthly` with the build date, plus `/blog/<slug>` for all 10 posts (0.6, `yearly`, lastmod = the post date). **Every URL in the sitemap is also in `ROUTES` (`src/entry-server.tsx`) and is prerendered, so all of them exist.**
- `robots.txt`:
  ```text
  User-Agent: *
  Allow: /
  Disallow: /api/
  Host: https://christeenyoussef.com
  Sitemap: https://christeenyoussef.com/sitemap.xml
  ```

### Structured data

- **BreadcrumbList** JSON-LD on every page that uses `PageHero` (`src/components/site/page-breadcrumb.tsx`): About, Before & After, Blog, Blog post and Reach Me. `<` is escaped.
- No `Physician`, `MedicalClinic`, `LocalBusiness` or `Article` schema: not identified in the source code.

### Analytics and tracking

Not identified in the source code. There are no analytics, tag-manager or pixel scripts.

### Performance techniques

| Technique | Where |
| --- | --- |
| Static prerendering of every route + hydration | `scripts/prerender.ts`, `src/main.tsx` |
| Route-level code splitting without a Suspense flash (`splitPage`) | `src/routes.tsx` |
| `modulepreload` of each page's chunk in its HTML | `chunkPreloads()` in `scripts/prerender.ts` |
| Font preloads (Cormorant 500 normal/italic, Manrope latin woff2), self-hosted via Fontsource | `fontPreloads()` in `scripts/prerender.ts` |
| Responsive AVIF + WebP srcsets, blur placeholders, priority/preload for heroes, lazy loading of the rest | `vite.config.ts`, `src/components/ui/image.tsx` |
| Hover/focus prefetch of the next page's chunk and hero image (`hero-images.json`) | `src/lib/prefetch-page.ts` |
| Long-term immutable caching of hashed assets; HTML revalidated on every request | `server/index.ts` |
| gzip compression | `compression()` |
| Scanner traffic answered in a few bytes | `PROBE` in `server/index.ts` |
| No map embed (SVG illustration instead) | `site/map-card.tsx` |
| Scroll listeners throttled with requestAnimationFrame; the progress bar writes the DOM directly | `site/header.tsx`, `layout/scroll-progress.tsx` |

---

## I. Security

| Area | Current state | Files |
| --- | --- | --- |
| Input validation | Zod on the client **and** the server. The server never trusts the client. | `src/components/ui/contact.tsx`, `server/contact.ts` |
| Output sanitisation | All user values are HTML-escaped in the email template. JSON-LD escapes `<`. | `src/lib/email-template.ts`, `site/page-breadcrumb.tsx` |
| Rate limiting | `/api/contact` 5 per 15 min; `/api/country` 30 per min; per visitor IP | `server/index.ts` |
| Body size | 20 KB JSON limit on `/api/contact` | `server/index.ts` |
| CORS | No CORS middleware. The API sends no `Access-Control-*` headers, so browsers on other origins cannot read its responses. JSON POSTs from other origins also fail the preflight. Non-browser clients can still call it. | `server/index.ts` |
| Authentication / authorisation | None; the site has no protected resources | — |
| Security headers / CSP | Only `x-powered-by` is disabled. **No Content-Security-Policy, HSTS, X-Frame-Options or X-Content-Type-Options headers are set** by the app. Not identified in the source code whether a proxy such as Cloudflare adds them. | `server/index.ts` |
| Scanner / probe filtering | Implemented (`PROBE` regex) | `server/index.ts` |
| Secrets handling | SMTP credentials are read from environment variables only; `.env` is git-ignored; nothing is exposed to the frontend bundle. SMTP errors are logged server-side and not returned to the client. | `server/contact.ts`, `.gitignore` |
| Path traversal (static) | The clean-URL handler checks `file.startsWith(dist)` before `sendFile` | `server/index.ts` |
| External links | `target="_blank"` links use `rel="noopener noreferrer"` | `site/map-card.tsx`, `blog/article-share.tsx`, `site/social-links.tsx` |

### Potential concerns

1. **TLS certificate verification is disabled for SMTP** (`tls.rejectUnauthorized: false` in `server/contact.ts`). The connection is encrypted, but the server certificate is not verified, so a man-in-the-middle could capture SMTP credentials and message content. Consider setting it to `true` once the provider's certificate is known to be valid.
2. **No CAPTCHA or honeypot** on the contact form. The rate limit is the only spam control.
3. **No security headers or CSP** are set by the application.
4. **Personal data in transit:** enquiries (name, phone, email, health-related message) are sent by email and not stored. Where the clinic's mailbox keeps them, data-retention and privacy obligations apply. There is no privacy-policy page or consent checkbox: not identified in the source code.
5. **`/api/country` sends visitor IP addresses to a third party** (ipapi.co) when the Cloudflare header is missing.
6. **Third-party image requests:** country flags are loaded from `flagcdn.com`, which exposes visitor IPs to that CDN.
7. **Fallback recipient hard-coded:** if `EMAIL_TO` is unset, mail goes to `customer.service@everlastwellness.com` (a business address, `server/contact.ts`).
8. **Secret scan:** no passwords, API keys or tokens were found in tracked files. `.env.example` holds placeholders only. No local `.env` file was present in the working copy at the time of writing.

---

## J. Dependencies

### Runtime dependencies (`dependencies`)

| Package | Used for in this project |
| --- | --- |
| `react`, `react-dom` | UI, SSR (`renderToString`) and hydration |
| `react-router` | Client routing (`BrowserRouter`), prerender routing (`StaticRouter`), `matchPath` |
| `react-helmet-async` | `<Seo>` head tags |
| `@base-ui/react` | Dialog (mobile menu, lightbox), Checkbox, and other primitives under `src/components/ui/` |
| `shadcn` | `shadcn/tailwind.css` imported in `globals.css`; CLI configuration |
| `tw-animate-css` | Animation utilities imported in `globals.css` |
| `class-variance-authority`, `clsx`, `tailwind-merge` | Class composition (`cn()` in `src/lib/utils.ts`, variants) |
| `cn` | **Not imported anywhere.** `cn()` is defined locally in `src/lib/utils.ts`. |
| `react-hook-form`, `@hookform/resolvers`, `zod` | Contact form state and validation (client); Zod also validates on the server |
| `gsap`, `@gsap/react` | ScrollTrigger effects, preloader, treatments scroller, expertise list (`src/lib/gsap.ts`) |
| `motion` | Testimonial transitions (`home/stories.tsx`) |
| `lucide-react` | UI icons |
| `react-icons` | Social and share brand icons |
| `@fontsource/cormorant-garamond`, `@fontsource-variable/manrope` | Self-hosted fonts |
| `embla-carousel-react` | Used only by `ui/carousel.tsx`, which is **not used** |
| `sonner`, `next-themes` | Used only by `ui/sonner.tsx`, which is **not used** |
| `express` | HTTP server |
| `compression` | gzip |
| `express-rate-limit` | API rate limits |
| `nodemailer` | SMTP email |
| `sharp` | Image processing during the build (vite-imagetools, blur placeholders) |
| `@emnapi/core`, `@emnapi/runtime` | Pinned so `npm ci` resolves on Linux (git commit `30ac8bf`) |

### Development dependencies

| Package | Purpose |
| --- | --- |
| `vite`, `@vitejs/plugin-react`, `@tailwindcss/vite`, `tailwindcss`, `vite-imagetools` | Build |
| `esbuild` | Compiles `scripts/prerender.ts` and `server/index.ts` |
| `tsx` | Runs the TypeScript dev server with watch |
| `typescript`, `@types/*` | Type checking (`npm run typecheck`) |
| `eslint`, `@eslint/js`, `typescript-eslint`, `eslint-plugin-react-hooks`, `globals` | Linting (`npm run lint`) |

**Formatter:** none configured (no Prettier config). **Tests:** none; there is no test framework, test files or test script.

---

## K. Deployment & Hosting

### Commands

| Command | Runs | Result |
| --- | --- | --- |
| `npm install` / `npm ci --include=dev` | — | Installs dependencies. devDependencies are required to build. |
| `npm run dev` | `tsx watch --ignore ./src --ignore ./dist server/index.ts --dev` | Express + Vite middleware on `http://localhost:3000`, hot reload, client-side rendering |
| `npm run build` | `vite build` → `vite build --ssr src/entry-server.tsx --outDir dist/server` → `npm run build:prerender` → `npm run build:server` | `dist/client` (assets + prerendered HTML, 404.html, sitemap.xml, robots.txt, hero-images.json) and `dist/node/server.js`. `dist/server` and `dist/client/.vite` are deleted after prerendering. |
| `npm run build:prerender` | esbuild `scripts/prerender.ts` → `dist/server/prerender.js`, then runs it | Static HTML |
| `npm run build:server` | esbuild `server/index.ts` → `dist/node/server.js` | Compiled server |
| `npm start` | `node dist/node/server.js` | Production server on `$PORT` (default 3000) |
| `npm run preview` | `npm run build && npm start` | Local production check |
| `npm run lint` | `eslint .` | Lint |
| `npm run typecheck` | `tsc --noEmit` | Type check |

### Hosting platform

**Railway, using Nixpacks.** This is verified from `railway.json` (Railway schema), `nixpacks.toml`, the README "Deployment (Railway)" section, code comments in `server/index.ts` and `vite.config.ts`, and git history (for example `04b5ba5 Railway: install once, Vite cache outside node_modules`).

Code comments in `server/index.ts` and `server/country.ts` say **Cloudflare** sits in front ("Railway (and Cloudflare in front of it)"). No Cloudflare configuration file is in the repository, so its exact settings are not identified in the source code.

### Production requirements

- Node.js `^20.19.0` or `>=22.12.0` (`.node-version` = 24).
- The `EMAIL_HOST`, `EMAIL_USER` and `EMAIL_PASS` environment variables (and optionally `EMAIL_PORT`, `EMAIL_SECURE`, `EMAIL_TO`, `PORT`).
- devDependencies installed during the build (`--include=dev`). Railway sets npm's `production` config.
- The build command must not reinstall: Nixpacks mounts `node_modules/.vite` as a cache, and a reinstall fails with `EBUSY` (README; `vite.config.ts` uses `cacheDir: '.vite-cache'` for this reason).
- Outbound SMTP access from the host to `EMAIL_HOST:EMAIL_PORT`.

### Deployment checklist

- [ ] `npm run lint` and `npm run typecheck` pass
- [ ] `npm run build` completes and logs `prerendered N routes + 404.html, sitemap.xml, robots.txt, hero-images.json`
- [ ] `npm start` locally, then check `/`, `/about-me`, `/before-and-after`, `/blog`, a blog post, `/reach-me` and an unknown URL (404)
- [ ] All `EMAIL_*` variables are set on Railway
- [ ] Send a test enquiry from `/reach-me` and confirm it arrives at `EMAIL_TO`
- [ ] `https://christeenyoussef.com/sitemap.xml` and `/robots.txt` are served
- [ ] If the domain changes, update `SITE_URL` in `src/lib/site.ts`

---

## L. Maintenance & Troubleshooting

### Common commands

```bash
npm install                 # install
cp .env.example .env        # then fill in the SMTP values
npm run dev                 # develop at http://localhost:3000
npm run preview             # build + run production locally
npm run lint && npm run typecheck
```

### Where to edit common things

| Change | File |
| --- | --- |
| Clinic name, address, hours, phone | `src/data/schedule.ts` (used by the header menu, footer, CTA band, Reach Me and map card) |
| Contact email shown on Reach Me | `contactEmail` default in `src/components/ui/contact.tsx` |
| Where enquiries are delivered | the `EMAIL_TO` environment variable (fallback in `server/contact.ts`) |
| Email template | `src/lib/email-template.ts` |
| Form fields / validation | `src/components/ui/contact.tsx` (client) **and** `server/contact.ts` (server); keep them in step |
| "I'm interested in" options | `src/data/services.ts` |
| Navigation items | `src/data/navigation.ts` (header, mobile menu, footer and breadcrumbs all read it) |
| Social links | `src/data/socials.ts` |
| Statistics (years, patients, awards) | `src/data/stats.ts` (Home hero, About). Note that `home/about.tsx` and `home/trust.tsx` hard-code their own figures. |
| Blog posts | `src/data/blog.ts` (images in `src/assets/blogs/…`). New posts are prerendered and added to the sitemap automatically. |
| Before & After cases, treatment labels | `src/data/before-after.ts` (images in `src/assets/before-after/`) |
| Testimonials | `src/data/testimonials.ts` |
| About page content | `src/data/about.ts` and `src/components/about/about-body.tsx` |
| Home page copy | the matching file in `src/components/home/` |
| Partner logos | `src/components/site/logo-marquee.tsx` (`PARTNERS`) + `src/assets/partners/` |
| Colours, fonts, type scale | `src/styles/globals.css` (tokens documented in `README.md`) |
| SEO defaults | `src/components/site/seo.tsx`; per page in `src/pages/*.tsx` |
| Canonical domain | `src/lib/site.ts` |
| Redirects | `server/index.ts` (`REDIRECTS`) **and** `src/App.tsx` (in-app `<Navigate>`) |
| Prices | Not applicable: the site shows no prices |

### How to add things

- **A page:** create `src/pages/<name>.tsx` with `<main id="content">` and `<Seo path="/<name>" … />`; add a `splitPage` export and a `SPLIT_ROUTES` entry in `src/routes.tsx`; add a `<Route>` in `src/App.tsx`; add the URL to `ROUTES` in `src/entry-server.tsx`; add it to `sitemap()` in `scripts/prerender.ts` if it should be indexed; and to `src/data/navigation.ts` if it belongs in the menu (required if it uses `PageHero`, because `PageBreadcrumb` throws for a section that is not in the navigation).
- **A section:** create a component in `src/components/<page>/` and render it in the page file. Use `data-reveal` attributes for scroll motion.
- **A component:** shared design-system parts go in `src/components/site/`, primitives in `src/components/ui/`.
- **An API endpoint:** add a handler in `server/<name>.ts`, then register it in `server/index.ts` **before** the `app.use('/api', …404)` line, with a rate limiter if it is public.

### Known limitations, inconsistencies and unused code

| Item | Detail |
| --- | --- |
| Unused UI components | `src/components/ui/aspect-ratio.tsx`, `badge.tsx`, `button.tsx` (imported only by other unused files), `card.tsx`, `carousel.tsx`, `cascade-text.tsx`, `dialog.tsx`, `field.tsx`, `navigation-menu.tsx`, `separator.tsx` (only by `field.tsx`), `sheet.tsx`, `sonner.tsx` |
| Unused data | `src/data/career.ts` (`careerTimeline`); `getCountryByCode` / `getCountryByDialCode` in `src/data/countries.ts` |
| Unused assets | `src/assets/main-banner.webp`, `src/assets/react.svg`, `src/assets/vite.svg`, `public/icons.svg` |
| Unused dependencies | `cn` (not imported); `embla-carousel-react`, `sonner` and `next-themes` are reachable only through unused components |
| Before & After labels | All 12 cases have `treatment: 'TODO'` / `category: 'Uncategorized'`; no category filter is rendered |
| Featured post mismatch | The Blog page features `blogPosts[0]` (array order: German university, 03/02/2026); the Home journal features the newest by date (American Board, 09/02/2026) |
| Stats inconsistency | Home About shows "5000+ procedures"; Home Trust and `stats.ts` show "22K+ patients"; values are hard-coded in several places |
| Stale comments/config | `contact.tsx` refers to `app/api/contact/route.ts` (does not exist); `components.json` points to `src/app/globals.css` (does not exist) and `rsc: true`; `README.md` says the env vars are "unchanged from the Next.js version" (historical) |
| Client/server phone rule | Client: 5–15 digits; server: ≥5 characters |
| Category eyebrow `EVENT` | Defined in `article-hero.tsx`, but no post uses that category |
| `PROJECT_PLAN (1).md` | Describes an earlier CSS-Modules design (now in `_legacy/`), not the current code |
| `_legacy/` | Not compiled; reference only |
| No tests | — |
| No persistence | Enquiries exist only as emails |

### Troubleshooting

| Symptom | Likely cause | Fix |
| --- | --- | --- |
| Form shows "Failed to send message. Please try again." | SMTP misconfigured, wrong credentials or port, or outbound SMTP blocked | Check the `EMAIL_*` variables and the server log line `Contact form send failed:` |
| Email arrives with a strange From address | `EMAIL_USER` unset | Set `EMAIL_USER` |
| Emails go to the wrong inbox | `EMAIL_TO` unset (fallback used) or wrong | Set `EMAIL_TO` |
| "Too many messages…" | Rate limit (5 per 15 min per IP) | Wait 15 minutes; behind a shared IP, testers hit it quickly |
| Phone field always defaults to the UAE | No `cf-ipcountry` header, ipapi.co limited or unreachable, or running locally | Expected fallback; check the log for `IP geolocation failed` |
| Railway build fails with `EBUSY … node_modules/.vite` | A second install in the build phase | Keep the install only in `nixpacks.toml`; the build runs `npm run build` only |
| Build fails because vite or esbuild is not found | devDependencies omitted | Use `npm ci --include=dev` |
| New page returns 404 in production | Not added to `ROUTES` in `src/entry-server.tsx` (so not prerendered) | Add it and rebuild |
| Page crashes with `PageBreadcrumb: "…" is not in the navigation data.` | `PageHero section` is not in `src/data/navigation.ts` | Add the nav item or use an existing section |
| Changing `src/lib/email-template.ts` does not affect emails in dev | `tsx watch` ignores `./src`, so the server does not restart for it (Vite hot-reloads only the browser) | Restart `npm run dev` |
| Hover prefetch of hero images does nothing in dev | `hero-images.json` exists only after a build | Expected; use `npm run preview` |
| Preloader appears every visit | `sessionStorage` blocked (private mode) | Expected behaviour |

---

## M. External Services & Integrations

| Service | Purpose | Integrated in | Configuration | Needed for the site to work? |
| --- | --- | --- | --- | --- |
| SMTP server (provider not identified in the source code) | Delivers contact enquiries | `server/contact.ts` | `EMAIL_HOST`, `EMAIL_PORT`, `EMAIL_SECURE`, `EMAIL_USER`, `EMAIL_PASS`, `EMAIL_TO` | Only for the contact form |
| ipapi.co | IP → country fallback | `server/country.ts` | none (free tier, no key) | No (falls back to the UAE) |
| Cloudflare (per code comments) | Proxy; supplies `cf-ipcountry` and `cf-connecting-ip` | read in `server/country.ts` and `server/index.ts` | Not identified in the source code | No |
| Railway (Nixpacks) | Hosting / build | `railway.json`, `nixpacks.toml` | Railway project settings | Yes (production host) |
| flagcdn.com | Country flag images (`https://flagcdn.com/w40/<code>.png`) | `src/data/countries.ts`, `ui/phone-field.tsx` | none | No (cosmetic) |
| Google Maps (link only) | Directions | `site/map-card.tsx` (`DIRECTIONS_URL`), `ui/contact.tsx` | none | No |
| WhatsApp / LinkedIn / Facebook share URLs | Article sharing | `blog/article-share.tsx` | none | No |
| Social profiles: Facebook, LinkedIn, Instagram, Snapchat, TikTok, WhatsApp (`wa.me/971600551615`), YouTube | Outbound links | `src/data/socials.ts`, `site/social-links.tsx` | none | No |
| YouTube video link | Linked inside a blog post | `src/data/blog.ts` | none | No |
| Fontsource (bundled, self-hosted) | Fonts | `src/main.tsx` | none | Bundled; no external request |
| Analytics, payments, CMS, database, CAPTCHA | — | Not identified in the source code | — | — |

---

## N. Implementation Status Summary

| Feature | Status |
| --- | --- |
| Home page (9 sections) | Implemented |
| About Me page | Implemented |
| Before & After gallery with compare slider and lightbox | Implemented |
| Before & After treatment labels | Partially implemented (all "TODO") |
| Before & After category filter | Not implemented |
| Blog listing with search, category filter, infinite loading | Implemented |
| Blog post page (TOC, share, related, earlier/later, lightbox) | Implemented |
| Reach Me page (clinic details, map card, socials) | Implemented |
| Contact form → SMTP email to clinic | Implemented |
| Confirmation email to the sender | Not implemented |
| Form submission storage | Not implemented |
| Spam protection: rate limit | Implemented |
| Spam protection: CAPTCHA / honeypot | Not implemented |
| Visitor country detection for the dial code | Implemented |
| 404 page (HTTP 404) | Implemented |
| Legacy URL redirects (301 + in-app) | Implemented |
| Static prerendering + hydration | Implemented |
| Code splitting + hover prefetch | Implemented |
| Responsive AVIF/WebP images | Implemented |
| SEO meta, canonical, Open Graph, Twitter | Implemented |
| Social image on non-article pages | Not implemented |
| Sitemap.xml and robots.txt | Implemented |
| BreadcrumbList structured data | Implemented |
| Business/physician structured data | Not implemented |
| Analytics | Not implemented |
| Desktop and mobile navigation | Implemented |
| Preloader and page transitions | Implemented |
| Scroll animations with reduced-motion support | Implemented |
| Accessibility features (skip link, ARIA, focus management) | Implemented |
| Authentication / user accounts | Not implemented |
| Online booking / payments | Not implemented |
| Dark mode | Not implemented |
| Security headers / CSP | Not implemented |
| Scanner-probe blocking | Implemented |
| Automated tests | Not implemented |
| Railway deployment config | Implemented |
