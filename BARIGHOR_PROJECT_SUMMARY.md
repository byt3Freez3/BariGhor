# BariGhor — Project Architecture, UI/UX & Backend Implementation Blueprint

> **Purpose:** Complete technical and product reference for the **BariGhor** codebase (`c:\Users\User\OneDrive\Documents\ZZZ\BariGhor`), documenting its current SSR frontend, multi-city routing, architectural services configurator, market benchmarks, design system, schemas, input points, and the exact specifications required to build a dynamic backend, Admin Panel (CMS), and full property e-commerce platform.

---

## 1. Executive Summary

**BariGhor** (`ব` / *BariGhor*) is a curated single-owner real estate publication, neighbourhood intelligence platform, property brokerage, and vertically integrated architectural/construction services storefront operating across **Kolkata and West Bengal** (11 live cities across Tier 1 and Tier 2, 12 detailed localities, 20 verified properties, and turnkey Interiors & Construction packages).

Currently, the application runs as a **TanStack Start (SSR)** web application backed by static TypeScript data modules (`src/lib/data.ts`, `src/data/regions.ts`, `src/data/market-benchmarks.ts`, `src/data/services*.ts`). Enquiry telemetry (`src/lib/enquiries.ts`) already posts to `/api/enquiries` with a `localStorage` fallback (`barighor_enquiry_log`), while shortlists, recently viewed homes, configurator selections, and recent searches persist in `localStorage`. Converting BariGhor into a fully dynamic e-commerce property platform requires replacing the static datasets with database-backed TanStack Start Server Functions / APIs, media storage, OTP authentication, payment/escrow workflows, and an Admin Panel CMS.

> **Architectural Guardrails (`AGENTS.md` & `eslint.config.js`):**
> - Keep BariGhor as a **TanStack Start route-based app** (do not migrate to Next.js/Remix conventions).
> - Preserve SSR compatibility and client-safe data boundaries; use `*.server.ts` or `@tanstack/react-start/server-only` for server-only code (never import Next.js `server-only`).
> - Do not rewrite published git history (`main` syncs directly with Lovable).

---

## 2. Tech Stack

### Core Framework & Runtime
| Layer | Technology | Version / Details |
| :--- | :--- | :--- |
| **Meta-Framework** | `@tanstack/react-start` | `^1.168.60` (SSR, server entry, request middleware, CSRF) |
| **Routing** | `@tanstack/react-router` | `^1.170.41` (file-based routing, View Transitions, 301 redirects, `routeTree.gen.ts`) |
| **Data Fetching / Cache** | `@tanstack/react-query` | `^5.101.1` (injected via router context in `src/router.tsx`) |
| **UI Library** | `react` / `react-dom` | `^19.2.0` |
| **Build Tool** | `vite` + `nitro` | `vite@8.1.5`, `nitro@3.0.260603-beta` (`rolldown` override `1.2.1`) |
| **Preset / Config** | `@lovable.dev/vite-tanstack-config` | `^2.24.0` (TanStack Start, Tailwind, Nitro Cloudflare target, tsconfig paths) |
| **Language** | `typescript` | `^5.8.3` (strict mode enabled) |

### Styling, UI, Search & Visualization
| Layer | Technology | Version / Details |
| :--- | :--- | :--- |
| **CSS Framework** | `tailwindcss` + `@tailwindcss/vite` | `^4.2.1` (Tailwind v4 `@theme inline` & `@utility` syntax) |
| **Animations** | `tw-animate-css` + `framer-motion` | `^1.3.4` / `^13.4.4` (plus View Transitions API & central `src/lib/motion.ts`) |
| **Component Primitives** | `shadcn/ui` (`new-york`, `slate`) + 28 `@radix-ui/react-*` packages | Configured in `components.json`, stored in `src/components/ui/` |
| **Fuzzy Search** | `fuse.js` | `^7.5.0` (`src/lib/search.ts` unified catalog search with history re-ranking) |
| **Charts** | `recharts` | `^2.15.4` (locality price-trend `AreaChart` on `/$citySlug/localities/$localitySlug`) |
| **Icons & Feedback** | `lucide-react` (`^0.575.0`), `sonner` (`^2.0.7`) | Toast notifications + iconography |
| **Additional UI Tooling** | `cmdk`, `embla-carousel-react`, `input-otp`, `react-day-picker`, `vaul`, `date-fns`, `react-resizable-panels` | Command palette (`⌘K`), drawers, calendars, OTP inputs |

### Client State, Validation & QA Testing
| Layer | Technology | Version / Details |
| :--- | :--- | :--- |
| **Global Client State** | `zustand` | `^5.0.15` (`src/lib/store.ts`) |
| **Forms & Validation** | `zod` (`^3.25.76`), `react-hook-form` (`^7.71.2`), `@hookform/resolvers` (`^5.2.2`) | Search param schemas + form validation |
| **Unit / Integration Tests** | `vitest` | `^5.0.5` (`vitest.config.ts`, `src/test/barighor.test.ts`, `npm test`) |
| **E2E & Accessibility** | `@playwright/test` (`^1.64.1`), `@axe-core/playwright` (`^4.14.0`) | `playwright.config.ts`, `e2e/*.spec.ts`, `npm run test:e2e` |
| **Performance CI** | `@lhci/cli` | `^0.15.1` (`lighthouserc.json`, `npm run lighthouse`) |

### TypeScript Strictness (`tsconfig.json`)
- `strict: true`, `noPropertyAccessFromIndexSignature: true`, `noUncheckedIndexedAccess: true`, `exactOptionalPropertyTypes: true`, `noImplicitOverride: true`, `noImplicitReturns: true`, path alias `@/*` → `./src/*`.

---

## 3. Project Directory Structure

```text
BariGhor/
├── AGENTS.md / components.json / eslint.config.js / tsconfig.json / vite.config.ts
├── package.json                      # dev, build, lint, format, test, test:e2e, lighthouse
├── vitest.config.ts                  # Vitest configuration
├── playwright.config.ts              # Playwright E2E configuration
├── lighthouserc.json                 # Lighthouse CI thresholds
├── e2e/                              # Playwright + Axe-core specs (5 suites)
│   ├── configurator-and-services.spec.ts
│   ├── grids-availability-benchmarks.spec.ts
│   ├── motion-and-density.spec.ts
│   ├── motion.spec.ts
│   └── video-backdrop.spec.ts
├── public/
│   ├── favicon.svg / robots.txt / sitemap.xml
│   ├── images/addons/*.svg           # 13 architectural/interior add-on SVGs
│   └── video/                        # hero-loop.mp4, hero-loop.webm, hero-poster.jpg
└── src/
    ├── router.tsx                    # TanStack Router + QueryClient + scrollRestoration
    ├── routeTree.gen.ts              # Auto-generated route manifest (DO NOT edit manually)
    ├── server.ts                     # Nitro/h3 SSR entry with error normalization & HTML fallback
    ├── start.ts                      # TanStack Start middleware (errorMiddleware + CSRF for serverFn)
    ├── styles.css                    # Tailwind v4 tokens, washes, motion tokens, View Transitions
    ├── assets/                       # Bundled photography (hero, new-town, salt-lake, alipore)
    ├── hooks/use-mobile.tsx          # 768px responsive breakpoint hook
    ├── test/barighor.test.ts         # Vitest unit/integration test suite
    ├── data/                         # Structured domain content modules
    │   ├── regions.ts                # 11 Live Cities (Tier 1 & Tier 2) + tier3Districts placeholder
    │   ├── market-benchmarks.ts      # Public benchmarks (NHB RESIDEX, RBI HPI, WB Reg, WBRERA) + delta math
    │   ├── services.ts               # Services copy dictionaries, legal disclaimers, cost calculators
    │   ├── services-placeholder.ts   # 3 Interiors + 3 Construction tiers, matched AddOns
    │   ├── services-portfolio.ts     # 8 completed projects (4 interiors, 4 construction)
    │   ├── services-content.ts       # Hub, process steps, FAQs, structural copy
    │   └── seed-placeholders.ts      # Placeholder seed utilities
    ├── lib/                          # Core business logic, state, search & telemetry
    │   ├── data.ts                   # 20 Properties, 12 Localities, 5 JournalArticles + filterProperties()
    │   ├── regions.ts                # Re-exports `@/data/regions`
    │   ├── properties.ts             # Legacy unused snippet file
    │   ├── store.ts                  # Zustand store (filters, city, lang, shortlist, recentlyViewed)
    │   ├── search.ts                 # Fuse.js unified catalog search + recent searches + ranking blend
    │   ├── enquiries.ts              # `postEnquiry()` (/api/enquiries + localStorage) & `logSearchQuery()`
    │   ├── motion.ts                 # Centralized durations, easings, stagger presets, `useReducedMotion`
    │   ├── utils.ts                  # `cn()` + `formatINR(lakhs)`
    │   ├── error-capture.ts / error-page.ts / lovable-error-reporting.ts
    ├── components/                   # Reusable feature & UI components
    │   ├── site-chrome.tsx           # `Brand`, `SiteHeader` (dropdowns, shortlist badge), `SiteFooter`
    │   ├── city-selector.tsx         # Tier 1 & Tier 2 city switcher with route preloading & View Transitions
    │   ├── command-palette.tsx       # ⌘K fuzzy search dialog with match highlighting & recent searches
    │   ├── hero-search.tsx           # Buy/Rent/New Launch tabs + 5-control desktop bar / mobile Sheet
    │   ├── property-card.tsx         # Listing card w/ availability chip, verified link, shortlist heart, benchmark
    │   ├── animated-property-grid.tsx# AnimatePresence layout grid for filtered listings
    │   ├── availability-chip.tsx     # Greyscale-accessible status badges (Available / Under offer / Token / Sold)
    │   ├── market-price-benchmark.tsx# Card & detail `/sq ft` delta indicator + source + 180d staleness badge
    │   ├── market-aggregate-bar.tsx  # Summary bar above grids showing portfolio avg vs market benchmark
    │   ├── property-configurator.tsx # 3-step Interiors/Construction configurator w/ localStorage & enquiry POST
    │   ├── property-discovery.tsx    # `StickyDiscoveryBar`, `ScrollAwareNudge`, `InFlowTeaser`
    │   ├── emi-calculator.tsx        # Reducing-balance EMI estimator (8.50% benchmark + tweened display)
    │   ├── blur-image.tsx / count-up.tsx / tweened-price.tsx / reveal.tsx / section-heading.tsx
    │   ├── faq-accordion.tsx / video-backdrop.tsx / whatsapp-action.tsx
    │   └── ui/                       # 46 shadcn/ui Radix primitives
    └── routes/                       # File-based TanStack Start routes (25 route entries)
```

---

## 4. Page & Subpage Overview and Structure

### 4.1 City-Scoped Routing Architecture
BariGhor uses URL-based city routing (`/$citySlug/*`) backed by `src/routes/$citySlug.tsx` (validates `citySlug` via `getCityBySlug`, syncs `selectedCity` to Zustand + `localStorage`, and renders `<Outlet />`). Legacy unprefixed routes (`/`, `/properties`, `/localities`, `/search`, `/properties/$slug`, `/localities/$slug`) perform **301/beforeLoad redirects** using the stored `barighor_city` (default `"kolkata"`).

### 4.2 Complete Route Inventory

| Route File | URL Path | Role / Behavior | Key Sections & Features |
| :--- | :--- | :--- | :--- |
| `__root.tsx` | *Global* | HTML shell + `QueryClientProvider` | Google Fonts (`DM Sans`, `Outfit`, `Lora`), SEO meta, `NotFoundComponent`, `ErrorComponent` |
| `index.tsx` | `/` | Redirect | `beforeLoad` redirects to `/$citySlug` (reads `barighor_city` or `"kolkata"`) |
| `$citySlug.tsx` | `/$citySlug` | City Layout | Validates city (`notFound()` if invalid), syncs `selectedCity` store/storage |
| `$citySlug.index.tsx` | `/$citySlug/` | City Home Page | Hero + `HeroSearch` -> Trust Signals (`CountUp`) -> Conditional `#curated-results` + `MarketAggregateBar` -> City & Neighbourhood Grid -> Featured Home Spotlight -> `EmiCalculator` -> Market Journal preview |
| `$citySlug.properties.index.tsx` | `/$citySlug/properties` | City Catalog | Sticky desktop filters + mobile bottom `Sheet` (`listing`, `type`, `locality`, `budget`, `bhk`, `possession`, `verifiedOnly`, `hideSold`), URL-synced Zod search params, `MarketAggregateBar`, `AnimatedPropertyGrid` |
| `$citySlug.properties.$propertySlug.tsx` | `/$citySlug/properties/$propertySlug` | Property Detail | JSON-LD (`RealEstateListing` + `BreadcrumbList`), Breadcrumb, `21/9` Gallery + thumbnails, `AvailabilityChip`, `MarketPriceBenchmark`, 6-spec grid, 3 Tabs (`Overview`, `Floor Plan`, `Due Diligence`), Sticky Pricing Sidebar (`Shortlist`, `WhatsApp`, disabled `Book a Private Site Tour`), **Integrated `PropertyConfigurator`** (Interiors or Plot Construction based on `propertyCategory`), `StickyDiscoveryBar` / `ScrollAwareNudge` / `InFlowTeaser`, Embedded `EmiCalculator`, Related Homes |
| `$citySlug.localities.index.tsx` | `/$citySlug/localities` | City Localities | Deep-dive locality cards filtered by city with price bands, editorial notes, highlights |
| `$citySlug.localities.$localitySlug.tsx` | `/$citySlug/localities/$localitySlug` | Locality Dossier | Hero -> 4-stat bar -> Description & Ground Reality card -> **Recharts `AreaChart` (`2023–2026` rates)** + Yield/Demand -> Transit & Drainage sidebar -> Local Homes grid |
| `$citySlug.search.tsx` | `/$citySlug/search` | City Search | Full Zod-validated search (`q`, `listing`, `type`, `locality`, `budget`, `bhk`, `possession`, `sortBy`, `verifiedOnly`, `hideSold`), keyword filter, `MarketAggregateBar` |
| `shortlist.tsx` | `/shortlist` | Saved Homes | Reads `shortlist[]` from Zustand/`localStorage`, `AnimatePresence` cards, **Side-by-Side Comparison Matrix** (when `>= 2` saved), WhatsApp bulk-share URL builder, Contextual Interiors bridge |
| `services.index.tsx` | `/services` | Services Hub | `VideoBackdrop` hero (`#0A3632`), 4-step Unified House process, Interiors vs Construction cards, Portfolio highlights, FAQs (`FaqAccordion`), JSON-LD `HomeAndConstructionBusiness` |
| `services.interiors.tsx` | `/services/interiors` | Interiors Service | `VideoBackdrop` hero, 3 Tiers (`Essential`, `Comfort`, `Signature Luxe`) with expandable inclusions, Add-ons showcase, Completed Interiors portfolio, FAQs |
| `services.construction.tsx` | `/services/construction` | Construction Service | `VideoBackdrop` hero, 3 Tiers, Civil & Site Add-ons, Completed Construction portfolio, Seismic Zone IV engineering highlights, FAQs |
| `about.tsx` | `/about` | About BariGhor | Single-owner ethos, 4-Pillar verification summary, WBRERA Agent Licence (`WBRERA/A/KOL/2023/000184`, `14 Camac Street`), Accolades, Buyer Seminars |
| `about.verification.tsx` | `/about/verification` | 4-Pillar Audit | Deep breakdown of Title Search, Sanctioned Blueprints, Physical Survey, and WBRERA Escrow |
| `cities.index.tsx` / `cities.$slug.tsx` | `/cities`, `/cities/$slug` | Regions Directory | Tier 1 & Tier 2 regions directory + City detail / waitlist fallback |
| `journal.index.tsx` / `journal.$slug.tsx` | `/journal`, `/journal/$slug` | Editorial Journal | 5 bilingual field guides + `/journal/understanding-wbhira-wbrera` redirect |
| `sign-in.tsx` | `/sign-in` | Buyer Portal | Mock OTP flow (Phone/Email) + authenticated screen with disabled `Pay Token Advance (Escrow Gateway)` |
| `properties.index.tsx`, `properties.$slug.tsx`, `property.$slug.tsx`, `localities.index.tsx`, `localities.$slug.tsx`, `search.tsx` | Legacy URLs | 301 Redirects | Redirect cleanly to `/$citySlug/...` |

---

## 5. Current Static Data Schemas & Normalized Target Database Schema

### 5.1 Current Frontend Models

1. **`Property` (`src/lib/data.ts`, 20 records `prop-1`..`prop-20`):**
   - Core identity: `id`, `slug`, `citySlug`, `title`, `bengaliTitle`, `locality`, `localitySlug`, `locationDetails`.
   - Classification & Availability: `listingType` (`"buy" | "rent" | "new_launch"`), `propertyType` (`"Apartment" | "Independent House" | "Villa" | "Plot" | "Commercial"`), `propertyCategory` (`"apartment" | "villa" | "independent_house" | "plot" | "commercial"`), `availability` (`"available" | "under_offer" | "token_received" | "sold"`), `availabilityUpdatedAt` (`YYYY-MM-DD`), `unitsTotal`, `unitsRemaining`.
   - Pricing & Specs: `price`, `priceNumericLakhs`, `bhk`, `bhkCount`, `sqft`, `pricePerSqFt`, `floor`, `facing`, `possessionDate` (used by `getDerivedPossessionStatus()`), `status`.
   - Compliance & Trust: `reraProjectNo`, `developer`, `tenure_type` (`"Freehold" | "Leasehold" | "Co-operative Share"`), `approval`, `metro`, `floodRisk`, `verified` (boolean), `verifiedDate`, `isFeatured`.
   - Media & Layout: `image_url`, `gallery_images`, `floor_plan_url`, `floorPlanSpecs` (`carpetAreaSqFt`, `balconyAreaSqFt`, `livingDiningSqFt`, `masterBedroomSqFt`, `kitchenSqFt`), `description`, `highlights`, `amenities`.
2. **`Locality` (`src/lib/data.ts`, 12 records):**
   - Includes `slug`, `name`, `bengali`, `citySlug`, `tagline`, `description`, `priceRange`, `avgPriceSqFt`, `avgPricePerSqft`, `priceTrendPercent`, `price_trend` (`yoyGrowth`, `historicalRates[]`, `rentalYield`, `demandRating`), `propertyCount`, `rating` (editorial 0–5), `reviewCount`, `connectivityNotes`, `nearestMetro`, `nearestMetroDistance`, `floodRiskRating`, `verifiedHomesCount`, `connectivity_score`, `airportTime`, `metroConnectivity`, `floodRiskNote`, `hero_image`, `keyHighlights`, `editorialNote`.
3. **`City` (`src/data/regions.ts`, 11 live records):**
   - `slug`, `nameEn`, `nameBn`, `tier` (`1 | 2 | 3`), `district`, `status` (`"live" | "coming_soon"`), `heroImage`, `priceBandMin`, `priceBandMax`, `priceBand`, `avgPricePerSqft`, `blurbEn`, `blurbBn`, `localities[]`.
4. **`LocalityBenchmark` (`src/data/market-benchmarks.ts`, 6 records):**
   - `localitySlug`, `avgPricePerSqft`, `priceBandLow`, `priceBandHigh`, `yoyChangePercent`, `circleRatePerSqft`, `sourceLabel`, `sourceUrl`, `asOfDate`, `enteredBy: "admin"`.
   - Includes `isBenchmarkStale()` (180-day threshold), `computePriceBenchmarkComparison()`, and `computeMarketAggregate()`.
5. **`ServicePackage`, `AddOn`, `PortfolioProject` (`src/data/services*.ts`):**
   - Packages keyed by `serviceType` (`"interiors" | "construction"`) and `tier` (`"essential" | "comfort" | "premium"`) with `indicativePricePerSqft`, `comparison` metrics, and `included[]`.
   - Add-ons keyed by `priceUnit` (`"fixed" | "per_sqft"`) and `appliesTo: PropertyCategory[]`.
6. **`JournalArticle` (`src/lib/data.ts`, 5 records):**
   - `slug`, `title`, `bengaliTitle`, `category`, `readTime`, `date`, `author`, `excerpt`, `content[]`, `keyTakeaways[]`.
7. **`EnquiryPayload` (`src/lib/enquiries.ts`):**
   - Captures `propertyId`, `propertyTitle`, `propertyPrice`, `serviceType`, `selectedTier`, `selectedAddOns[]`, `indicativeEstimatedCost`, `enquiryType` (`"full_selection" | "property_only" | "search_log"`), `searchTerm`, `resultCount`, `timestamp`.

---

### 5.2 Target Relational Database Schema (PostgreSQL + Drizzle ORM)

To replace static TS files, power the Admin Panel CMS, and support full property + services e-commerce:

1. **`cities`** — `id`, `slug` (unique), `name_en`, `name_bn`, `tier`, `district`, `status` (`live` | `coming_soon` | `archived`), `hero_image_url`, `price_band_min`, `price_band_max`, `price_band_label`, `avg_price_per_sqft`, `blurb_en`, `blurb_bn`, `sort_order`, `updated_at`.
2. **`localities`** — `id`, `city_id` (FK), `slug` (unique), `name_en`, `name_bn`, `tagline`, `description`, `price_range`, `avg_price_sqft_label`, `avg_price_per_sqft`, `yoy_growth`, `rental_yield`, `demand_rating`, `editorial_rating`, `connectivity_score`, `connectivity_notes`, `nearest_metro`, `nearest_metro_distance`, `airport_time`, `flood_risk_rating`, `flood_risk_note`, `hero_image_url`, `key_highlights` (JSONB), `editorial_note`, `is_published`, `updated_at`.
3. **`locality_price_trends`** — `id`, `locality_id` (FK), `year`, `avg_rate_sqft`, `sort_order`.
4. **`market_benchmarks`** — `id`, `locality_id` (FK unique), `avg_price_per_sqft`, `price_band_low`, `price_band_high`, `yoy_change_percent`, `circle_rate_per_sqft`, `source_label`, `source_url`, `as_of_date`, `updated_by` (FK → `users`), `updated_at`.
5. **`developers`** — `id`, `name`, `slug`, `rera_id`, `contact_phone`, `contact_email`, `verified`.
6. **`properties`** — `id`, `ref_code` (unique), `slug` (unique), `city_id` (FK), `locality_id` (FK), `developer_id` (FK), `title_en`, `title_bn`, `location_details`, `listing_type`, `property_type`, `property_category`, `availability` (`available` | `under_offer` | `token_received` | `sold`), `availability_updated_at`, `units_total`, `units_remaining`, `price_lakhs`, `token_amount_inr`, `bhk_label`, `bhk_count`, `sqft`, `price_per_sqft`, `rera_project_no`, `tenure_type`, `approval`, `metro`, `flood_risk`, `floor`, `facing`, `possession_date`, `construction_status`, `description_en`, `description_bn`, `highlights` (JSONB), `amenities` (JSONB), `floor_plan_specs` (JSONB), `floor_plan_pdf_url`, `verified`, `verified_date`, `is_featured`, `is_published`, `updated_at`.
7. **`property_media`** — `id`, `property_id` (FK), `media_type` (`hero` | `gallery` | `floorplan` | `rera_doc` | `sanction_doc`), `url`, `alt_text`, `sort_order`, `is_primary`.
8. **`service_packages` & `service_addons` & `service_portfolio`** — Admin-editable tiers (`essential`/`comfort`/`premium`), rates (`indicative_price_per_sqft`), inclusions, add-on catalog (`applies_to` JSONB), and portfolio case studies.
9. **`journal_articles`** — `id`, `slug` (unique), `title_en`, `title_bn`, `category`, `read_time`, `published_label`, `author`, `excerpt`, `content_blocks` (JSONB), `key_takeaways` (JSONB), `cover_image_url`, `is_published`, `published_at`.
10. **`users`, `auth_otps`, `sessions`** — Roles (`buyer`, `advisor`, `admin`, `super_admin`), phone/email OTP verification, HTTP-only session tokens.
11. **`user_shortlists`** — `(user_id, property_id)` synced with `barighor_shortlist` `localStorage` on login.
12. **`enquiries` & `search_telemetry`** — Persists `POST /api/enquiries` (`full_selection`, `property_only`, `site_tour`, `whatsapp_click`, `blueprint_request`) and anonymized `search_log` analytics.
13. **`city_waitlist`** — Captures `email`/`phone` for coming-soon cities/districts.
14. **`property_bookings` & `escrow_payments`** — Manages unit reservations, KYC checks, Razorpay/Cashfree or RTGS UTR token advances, WBRERA escrow references, and PDF receipts.
15. **`site_settings` & `audit_logs`** — Stores editable homepage hero copy, trust metrics, EMI benchmark rate, WhatsApp advisory desk phone (`919073599355`), and Admin mutation history.

---

## 6. Input Points & Persistence Map

### 6.1 Client Storage Keys (`src/lib/store.ts`, `src/lib/search.ts`, `src/components/property-configurator.tsx`, `src/lib/enquiries.ts`)
| Storage Key | Managed By | Purpose | Backend Sync Target |
| :--- | :--- | :--- | :--- |
| `barighor_city` | `useAppStore` / `$citySlug` | Active city slug (default `"kolkata"`) | User profile / URL route |
| `barighor_lang` | `useAppStore` | `"en"` \| `"bn"` UI language | User profile preference |
| `barighor_shortlist` | `useAppStore` | Array of saved property IDs | `user_shortlists` table |
| `barighor_recently_viewed` | `useAppStore` | Last 6 viewed property IDs | User browsing history |
| `barighor_recent_searches` | `src/lib/search.ts` | Last 10 search terms + timestamps (for Fuse.js boost) | Optional user search history |
| `barighor_config_<propertyId>` | `PropertyConfigurator` | Saved service tier + add-on IDs | `enquiries` / quote drafts |
| `barighor_enquiry_log` | `postEnquiry` | Offline fallback cache of up to 30 payloads | `POST /api/enquiries` |

### 6.2 Active & Stubbed UI Input Points
- **City Selector (`city-selector.tsx`):** Popover/Sheet switching `selectedCity`, navigating to `/$citySlug/...` with route preloading and `document.startViewTransition`.
- **Command Palette (`command-palette.tsx`, `⌘K`):** Live Fuse.js fuzzy search across localities (`0.4` weight), titles (`0.3`), cities (`0.2`), descriptions (`0.1`), and Bengali titles (`0.1`), blended with recent-search recency/frequency weighting; calls `logSearchQuery()` (anonymized telemetry).
- **Hero Search (`hero-search.tsx`):** Listing-type tabs (`Buy`, `Rent`, `New Launch`) + `Property Type`, `Locality`, `Budget`, `BHK` (Desktop grid / Mobile bottom `Sheet`).
- **Properties & Search Filter Bars (`$citySlug.properties.index.tsx`, `$citySlug.search.tsx`):** Zod-validated URL query parameters (`q`, `listing`, `type`, `locality`, `budget`, `bhk`, `possession`, `sortBy`, `verifiedOnly`, `hideSold`).
- **Property Configurator (`property-configurator.tsx`):** Tier selector (`Essential` / `Comfort` / `Signature Luxe`), category-matched add-on checkboxes, live `TweenedPrice` calculation, and `"Enquire with my selection"` / `"Enquire about the property only"` buttons calling `postEnquiry()` + opening WhatsApp.
- **EMI Calculator (`emi-calculator.tsx`):** Loan Amount (`20–500` Lakhs) and Tenure (`5–30` Years) range sliders at `8.50% p.a.` reducing balance.
- **Stubs Requiring Backend Wiring:**
  1. `SignInPage` (`/sign-in`): Mocked 4-digit OTP and disabled `"Pay Token Advance (Escrow Gateway)"` button.
  2. Property Detail (`/$citySlug/properties/$propertySlug`): Disabled `"Book a Private Site Tour"` button.
  3. Coming-Soon City Waitlist (`cities.$slug.tsx`): `onSubmit={e => e.preventDefault()}` stub.
  4. `/api/enquiries` endpoint: Client `postEnquiry()` already calls `fetch("/api/enquiries", { method: "POST" })` — implement this TanStack Start server route/handler in the backend!

---

## 7. UI/UX, Layout & Design System Details

### 7.1 Color Tokens & Contextual Surfaces (`src/styles.css`)
- **Canvas & Surfaces:** Warm paper `#f9f7f1` (`--background`), `#FAF8F3` (`--canvas-base`), crisp white `#ffffff` (`--card`), dark mode `#0a1c1a` / `#0f2825`.
- **Brand Primary / Hero:** Deep Bengal Forest Green `#0a3632` (`--primary`, `--hero`).
- **Accent & Copper:** Warm Ochre/Bronze `#a16207` (`--accent`, `--copper`) on light surfaces, automatically overridden to `#c5933a` inside `.bg-primary`, `.bg-hero`, and `[data-tone="inverse"]` for guaranteed **WCAG AA contrast (4.80:1)**, and `#92400e` inside `.band*` powdery-green washes.
- **Powdery-Green Wash Alternation:** `.band`, `.band-wash-a`, `.band-wash-b`, `.band-wash-deep` use layered radial + linear gradients (`#FAF8F3`, `#F4F8F1`, `#EAF1E6`, `#E4EDDE`) with translucent `rgba(255, 255, 255, 0.88)` floating cards.
- **Semantic Tokens:** `--sage: #52796f`, `--gold: #d4a373`, `--whatsapp: #25d366`, `--destructive: #be123c`.

### 7.2 Typography, Motion & Accessibility
- **Fonts:** `--font-display: "Outfit", "Lora", "Newsreader", Georgia, serif`; `--font-sans: "DM Sans", "Work Sans", ui-sans-serif, system-ui, sans-serif`.
- **Central Motion System (`src/lib/motion.ts` + `src/styles.css`):**
  - Strict GPU-only animations (`transform` and `opacity` only), zero bounce/spring overshoot, easing `cubic-bezier(0.22, 1, 0.36, 1)`.
  - Durations: `fast: 150ms`, `base: 250ms`, `route: 300ms`, `slow: 400ms`, `page: 500ms`.
  - Max stagger cap: `600ms` (`STAGGER_PRESETS_MS`).
  - **View Transitions API:** Cross-fades (`300ms`), shared element transitions on property images (`viewTransitionName: prop-img-${slug}`, `400ms`), and persistent `site-header`.
  - **Accessibility:** `prefers-reduced-motion` clamps durations to `0.01ms` and disables view transitions; `AvailabilityChip` uses distinct icon + border weight + background + typography for greyscale accessibility; verified via `@axe-core/playwright`.

---

## 8. Backend & Admin Panel Blueprint

### 8.1 Server Architecture (TanStack Start + Nitro)
1. **API & Server Functions:**
   - Implement `POST /api/enquiries` (server route or Nitro handler) first since `src/lib/enquiries.ts` already calls it.
   - Replace static imports in route `loader`s with TanStack Start `createServerFn` queries backed by PostgreSQL + Drizzle ORM (protected by `csrfMiddleware` in `src/start.ts`).
2. **Object Storage & CDN:**
   - Store property photos, hero videos, 30-year title PDFs, CAD floorplans, and WBRERA certificates in Cloudflare R2 or AWS S3 with Admin presigned uploads.
3. **E-Commerce & Transactional Flows:**
   - **Site Tour Scheduler:** Replace disabled button on `/$citySlug/properties/$propertySlug` with `react-day-picker` date/slot modal → `enquiries` table + advisor assignment.
   - **Token Advance & Escrow Checkout:** Enable `"Pay Token Advance (Escrow Gateway)"` with Razorpay/Cashfree integration + RTGS UTR verification, atomic `units_remaining` decrement, `availability` transition (`available` → `token_received` / `sold`), and GST/escrow receipt generation.
   - **Unified Configurator Quotes:** Persist `PropertyConfigurator` quotes into `enquiries` with server-verified tier/add-on pricing so Admin advisors receive structured BOQ estimates.

### 8.2 Admin Panel (`/admin/*`) Modules
Build `/admin` as a protected layout route (`beforeLoad` RBAC check for `admin`/`super_admin`/`advisor`) reusing `src/components/ui/sidebar.tsx`, `table.tsx`, `form.tsx`, `chart.tsx`, and `sonner`:
- `/admin`: Executive KPIs, enquiry funnel, search telemetry (`search_log` zero-result gaps), and Recharts trends.
- `/admin/properties`: Full CRUD, availability lifecycle (`available` / `under_offer` / `token_received` / `sold`), unit counts, WBRERA & 4-pillar verification flags, gallery & CAD uploads.
- `/admin/localities` & `/admin/benchmarks`: Locality dossiers, 4-year price history, and official public benchmarks (`NHB RESIDEX`, `RBI HPI`, `WB Registration`, `WBRERA`) with 180-day staleness alerts.
- `/admin/cities`: Manage Tier 1/2/3 rollouts (`live` / `coming_soon`) and waitlist exports.
- `/admin/services`: Edit Interiors & Construction tier rates (`₹/sq ft`), inclusions, add-ons, and portfolio case studies.
- `/admin/journal`: Bilingual Market Journal CMS.
- `/admin/leads` & `/admin/orders`: CRM for property/service enquiries, site tours, and escrow token bookings.
- `/admin/settings`: Dynamic control of hero copy/video, trust metrics, EMI benchmark rate, and WhatsApp desk number.

---

## 9. Cleanup & Technical Debt Notes for Backend Integration
1. **Unify Duplicate Modules:** `src/lib/properties.ts` is an obsolete leftover file; `src/lib/regions.ts` is only a re-export shim for `src/data/regions.ts`.
2. **Normalize Schema Aliases:** Consolidate `tenure`/`tenure_type`, `galleryImages`/`gallery_images`, `image`/`hero_image`, and `connectivityScore`/`connectivity_score` into single canonical database columns/DTO fields.
3. **Filter Boundary Precision:** In `filterProperties()` (`src/lib/data.ts`), budget ranges like `25l-50l` and `50l-1cr` currently use inclusive bounds on both ends (`< 25 || > 50` and `< 50 || > 100`). Use half-open SQL ranges (`>= min AND < max`) in production queries.
4. **Dynamic Config & Stubs:** Wire `cities.$slug.tsx` waitlist form (`preventDefault()` stub) to `POST /api/waitlist`, add `"waitlist"` and `"verification"` to `WhatsAppActionProps["context"]` in `src/components/whatsapp-action.tsx`, and replace hardcoded domain URLs (`https://build-it-better-five.vercel.app`) with an environment variable (`VITE_SITE_URL`).
