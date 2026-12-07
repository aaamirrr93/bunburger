# Bun Buddy's --- Project Structure & Architecture

**Brand:** Bun Buddy's / بان بادیز برگر\
**Primary language:** Persian (Farsi), RTL\
**Framework:** Next.js App Router + TypeScript\
**Core experience:** Scroll-driven 3D burger disassembly and reassembly\
**Ordering:** External Snappfood link; no internal cart or checkout

------------------------------------------------------------------------

## 1. Architecture goals

The project must be:

-   **Componentized:** small components with clear, single
    responsibilities.
-   **Data-driven:** restaurant details, menu items, navigation, and
    external links live outside presentation components.
-   **3D-isolated:** Three.js/React Three Fiber code must not be coupled
    to ordinary page layout.
-   **Scroll-synchronized:** GSAP ScrollTrigger owns the main
    scroll-driven animation timeline.
-   **Persian-first:** RTL is the default, with correct handling of
    Latin brand names, phone numbers, and URLs.
-   **Responsive:** desktop, tablet, and mobile experiences are
    intentionally designed.
-   **Accessible:** website content remains usable if WebGL is
    unavailable or motion is reduced.
-   **Testable:** every phase has explicit checks and cannot proceed
    until its issues are resolved and the user approves.

Do not add a backend, authentication, database, cart, checkout, or
payment system unless explicitly requested.

## 2. Recommended technology responsibilities

  -----------------------------------------------------------------------
  Technology                          Responsibility
  ----------------------------------- -----------------------------------
  Next.js App Router                  Routing, layouts, metadata, server
                                      rendering

  TypeScript                          Static typing and contracts

  Tailwind CSS                        Responsive styling and design
                                      tokens

  shadcn/ui                           Accessible primitives where
                                      appropriate

  React Three Fiber                   React integration for the 3D scene

  Three.js                            3D rendering and object/material
                                      behavior

  Drei                                Reusable Three.js helpers and model
                                      loading

  GSAP + ScrollTrigger                Scroll-scrubbed burger
                                      disassembly/reassembly

  Framer Motion (optional)            Small UI transitions only; not the
                                      main 3D scroll timeline

  Vitest / Testing Library            Unit and component tests

  Playwright                          Browser-level and end-to-end tests
  -----------------------------------------------------------------------

Use compatible, stable package versions. Avoid unnecessary dependencies.
Inspect the existing repository before changing its dependencies or
configuration.

## 3. Proposed project structure

Adapt this structure to the repository after inspection. Do not move or
rename existing files without a clear reason.

``` text
bun-buddys/
├── public/
│   ├── fonts/
│   ├── images/
│   │   ├── brand/
│   │   ├── products/
│   │   ├── restaurant/
│   │   └── supporting/
│   ├── models/
│   │   └── burger/
│   └── textures/
│
├── src/
│   ├── app/
│   │   ├── layout.tsx
│   │   ├── page.tsx
│   │   ├── globals.css
│   │   ├── not-found.tsx
│   │   └── ...
│   │
│   ├── components/
│   │   ├── layout/
│   │   │   ├── SiteHeader.tsx
│   │   │   ├── MobileNavigation.tsx
│   │   │   └── SiteFooter.tsx
│   │   ├── hero/
│   │   ├── burger-3d/
│   │   │   ├── BurgerExperience.tsx
│   │   │   ├── BurgerCanvas.tsx
│   │   │   ├── BurgerScene.tsx
│   │   │   ├── BurgerCamera.tsx
│   │   │   ├── BurgerLighting.tsx
│   │   │   ├── ingredients/
│   │   │   │   ├── TopBun.tsx
│   │   │   │   ├── Lettuce.tsx
│   │   │   │   ├── Tomato.tsx
│   │   │   │   ├── Cheese.tsx
│   │   │   │   ├── BeefPatty.tsx
│   │   │   │   └── BottomBun.tsx
│   │   │   ├── IngredientLabels.tsx
│   │   │   └── WebGLFallback.tsx
│   │   ├── menu/
│   │   │   ├── MenuSection.tsx
│   │   │   ├── MenuCategoryNavigation.tsx
│   │   │   ├── MenuGrid.tsx
│   │   │   ├── MenuCard.tsx
│   │   │   └── ProductDetailsDialog.tsx
│   │   ├── burger-builder/
│   │   ├── about/
│   │   ├── reviews/
│   │   ├── location/
│   │   └── ui/
│   │
│   ├── config/
│   │   ├── site.config.ts
│   │   ├── restaurant.config.ts
│   │   ├── navigation.config.ts
│   │   ├── social.config.ts
│   │   └── animation.config.ts
│   │
│   ├── data/
│   │   ├── menu.ts
│   │   ├── burger-ingredients.ts
│   │   └── reviews.ts
│   │
│   ├── hooks/
│   │   ├── useBurgerScroll.ts
│   │   ├── useReducedMotion.ts
│   │   └── useMediaQuery.ts
│   │
│   ├── lib/
│   │   ├── utils.ts
│   │   ├── format-price.ts
│   │   └── menu-utils.ts
│   │
│   ├── types/
│   │   ├── menu.ts
│   │   ├── restaurant.ts
│   │   └── burger.ts
│   │
│   └── providers/
│       └── ...
│
├── tests/
│   ├── unit/
│   ├── components/
│   └── e2e/
│
├── assets/
│   ├── brand/
│   ├── products/
│   ├── restaurant/
│   ├── ingredients/
│   └── 3d/
│
├── docs/
│   └── ...
│
├── assets-inventory.md
├── structure.md
├── package.json
└── ...
```

The `assets/` directory is the source/working asset collection.
Production-ready assets should be copied or optimized into `public/`.
Keep original assets unchanged.

## 4. Architecture responsibilities

### 4.1 App and page layer

-   `src/app/layout.tsx`: root document, Persian language, RTL
    direction, font setup, global metadata, and shared providers.
-   `src/app/page.tsx`: compose the homepage sections in the correct
    order.
-   Keep page composition readable; do not implement full sections
    directly inside the page file.
-   Prefer Server Components unless browser APIs, state, event handlers,
    or WebGL require a Client Component.

### 4.2 Layout and UI components

Own navigation, footer, buttons, dialogs, cards, typography, and
responsive layout.

-   Do not access menu data directly from unrelated components.
-   Keep visual primitives reusable but avoid creating abstractions for
    one-off elements without a clear benefit.
-   Use semantic HTML and accessible interaction patterns.

### 4.3 Menu and restaurant data

-   `data/menu.ts` contains the actual menu dataset.
-   `config/restaurant.config.ts` contains address, telephone, rating
    metadata, service options, and external destinations.
-   `types/menu.ts` defines category and product contracts.
-   Menu components receive typed data through props.
-   Keep unknown or unavailable prices explicitly absent/null; never
    convert them to zero or fabricate values.
-   Preserve source product names and descriptions. Record any uncertain
    or unavailable fields for manual review.
-   Store the Snappfood destination centrally and use it for all
    external ordering CTAs.

### 4.4 3D rendering layer

-   `BurgerCanvas` owns the Canvas boundary and rendering configuration.
-   `BurgerScene` composes camera, lighting, environment, and burger
    objects.
-   Each ingredient is an independent mesh or model component.
-   Ingredient geometry and material implementation should be isolated
    from scroll logic.
-   Model loading must have loading and error states.
-   Provide a non-WebGL fallback so the rest of the site remains usable.

### 4.5 Animation layer

-   `useBurgerScroll` or a dedicated animation controller owns GSAP
    ScrollTrigger setup and cleanup.
-   Animation configuration belongs in `config/animation.config.ts`.
-   Define assembled and exploded transforms in typed configuration
    data.
-   Animate object transforms from one GSAP timeline scrubbed by
    ScrollTrigger.
-   Do not create separate competing scroll listeners or timers for each
    ingredient.
-   Revert/kill GSAP contexts and ScrollTriggers on unmount and when
    relevant responsive conditions change.
-   Ensure refresh, resize, reverse scroll, and navigation do not create
    duplicate triggers or stale references.

### 4.6 Burger customization experience

If implemented, this is a visual exploration tool only.

-   Keep selected ingredient state local to the builder unless multiple
    distant components genuinely need it.
-   Do not imply that custom combinations can be ordered.
-   Clearly distinguish the visual builder from the restaurant's actual
    menu.

## 5. Reusable component contracts

  --------------------------------------------------------------------------
  Component                  Responsibility          Expected inputs /
                                                     behavior
  -------------------------- ----------------------- -----------------------
  `SiteHeader`               Main navigation and     Navigation config,
                             ordering CTA            external order URL

  `MobileNavigation`         Mobile menu interaction Open state, navigation
                                                     items

  `HeroSection`              Brand introduction and  Brand content, image/3D
                             hero CTAs               entry point

  `BurgerExperience`         Layout for pinned 3D    Ingredient content,
                             experience and text     animation settings

  `BurgerCanvas`             WebGL Canvas boundary   Scene settings,
                                                     fallback boundary

  `BurgerScene`              Compose the 3D scene    Model and scene
                                                     configuration

  Ingredient components      Render one ingredient   Model/geometry,
                                                     material, transform

  `IngredientLabels`         Display active          Ingredient metadata and
                             ingredient information  active progress

  `MenuSection`              Menu section            Categories and products
                             composition             

  `MenuCategoryNavigation`   Category                Category list, active
                             selection/scrolling     category

  `MenuGrid`                 Render product          Typed product array
                             collection              

  `MenuCard`                 Present one product     Product data, selection
                                                     callback

  `ProductDetailsDialog`     Accessible product      Selected product, close
                             details                 behavior

  `AboutSection`             Restaurant introduction Approved copy and
                                                     imagery

  `ReviewsSection`           Verified review summary Verified rating/count
                                                     and approved review
                                                     data

  `LocationSection`          Address, phone,         Restaurant
                             map/directions          configuration

  `SiteFooter`               Footer content and      Brand and navigation
                             links                   configuration
  --------------------------------------------------------------------------

Keep component props minimal and typed. Avoid passing entire
configuration objects when a component needs only a few fields.

## 6. Type and data model guidance

Use explicit types similar to the following. Adapt field names and
optionality to the verified source data.

``` ts
export interface MenuCategory {
  id: string;
  nameFa: string;
  nameEn?: string;
  productIds: string[];
}

export interface MenuProduct {
  id: string;
  categoryId: string;
  nameFa: string;
  nameEn?: string;
  descriptionFa?: string;
  price?: number;
  priceCurrency?: "IRR" | "IRT";
  image?: string;
  ingredients?: string[];
  sourceUrl?: string;
  isAvailable?: boolean;
}

export interface RestaurantInfo {
  name: string;
  nameFa: string;
  phone: string;
  addressFa: string;
  addressEn?: string;
  website: string;
  snappfoodUrl: string;
  rating?: number;
  reviewCount?: number;
}
```

Important data rules:

-   Verify whether displayed Snappfood prices are in rial or toman
    before storing them.
-   Never silently multiply/divide prices.
-   Keep formatted display strings out of the canonical numeric data
    where practical.
-   Do not invent menu products, ingredients, prices, reviews, opening
    hours, or social accounts.
-   Keep source/reference notes for fields that need verification.

## 7. RTL, typography, and responsive rules

-   Persian is the default language and direction.
-   Set `lang="fa"` and `dir="rtl"` at the document root.
-   Use logical CSS properties (`margin-inline`, `padding-inline`,
    `inset-inline`) instead of assuming left-to-right layout.
-   Use `dir="ltr"` selectively for phone numbers, URLs, and Latin-only
    values.
-   Load the selected Persian font locally when licensing and files
    permit.
-   Test Persian numerals, punctuation, mixed-script text, and price
    formatting.
-   Design mobile layouts deliberately; do not only scale down desktop
    layouts.
-   Avoid horizontal overflow at common viewport widths.
-   Respect `prefers-reduced-motion`.

## 8. Asset management rules

-   Inspect the supplied `/assets` directory before building visual
    sections.
-   Create and maintain `assets-inventory.md`.
-   Record each asset's path, type, dimensions/model details, intended
    use, related menu product, and optimization status.
-   Preserve original logo and photography files.
-   Never replace the original logo with an AI-generated substitute.
-   Use authentic restaurant product photography for actual menu
    products when available.
-   Do not use unrelated stock imagery to represent a specific menu
    item.
-   Use licensed or approved assets only.
-   Optimize production copies into `public/`; do not destructively edit
    originals.
-   Record missing assets and propose a fallback rather than silently
    pretending they exist.

## 9. Performance and reliability

-   Lazy-load the 3D experience when appropriate.
-   Dynamically import browser-only 3D code to avoid server-side WebGL
    errors.
-   Avoid rendering the Canvas unnecessarily across unrelated state
    changes.
-   Compress and optimize GLB/GLTF models and textures.
-   Consider Draco for geometry and KTX2/Basis for textures when the
    loading pipeline supports them.
-   Use responsive image sizes and modern image formats.
-   Dispose of Three.js resources when no longer needed.
-   Avoid duplicate ScrollTriggers and event listeners.
-   Monitor frame rate and memory usage on a representative mobile
    device.
-   Keep content, menu, contact, and ordering usable without WebGL.

## 10. Testing requirements

Each phase must be tested before it can be considered complete.

Minimum checks:

-   TypeScript type check.
-   ESLint.
-   Production build when appropriate.
-   Unit/component tests for data formatting and interactive components.
-   Playwright checks for navigation, menu, product details, external
    ordering links, and responsive layouts.
-   Browser verification of the 3D scene and scroll reversal.
-   Accessibility and reduced-motion checks.

For the 3D experience explicitly test:

1.  Initial assembled state.
2.  Slow downward scrolling.
3.  Fast downward scrolling.
4.  Slow upward scrolling.
5.  Fast upward scrolling.
6.  Scroll reversal midway through the animation.
7.  Refresh while the page is scrolled.
8.  Resize between desktop and mobile breakpoints.
9.  Component unmount/remount without duplicate ScrollTriggers.
10. WebGL unavailable or model-loading failure.

Do not report a test as passed unless it was actually run.

## 11. Phase gates, user approval, and Git commits

The project must be implemented in phases. **The agent must stop after
every phase and wait for the user's explicit confirmation before
starting the next phase.**

Required workflow for every phase:

1.  State the phase objective and planned work.
2.  Implement only the work belonging to that phase.
3.  Run the relevant tests and checks.
4.  Fix all issues discovered in that phase.
5.  Re-run the failed checks and relevant regression checks.
6.  Review the changed files and remove temporary/debug code.
7.  Create a Git commit for the completed logical unit, provided the
    repository is a Git repository and the checks pass.
8.  Report the phase summary, files changed, tests run and results,
    commit hash, and any remaining known limitations.
9.  Ask the user for explicit confirmation to proceed.
10. **Stop and wait. Do not begin the next phase until the user
    confirms.**

Do not interpret silence, a tool result, or an earlier general
instruction as approval to continue.

### Git commit rules

-   Inspect `git status` before making changes.
-   Never overwrite, discard, reset, or include unrelated user changes.
-   Never commit secrets, `.env` files, credentials, private keys, or
    generated files that should be ignored.
-   Stage only files belonging to the completed phase.
-   Use clear conventional commit messages, for example:
    -   `chore: establish project architecture`
    -   `feat: implement Persian RTL design foundation`
    -   `feat: build restaurant menu and content sections`
    -   `feat: add modular 3D burger scene`
    -   `feat: implement scroll-driven burger animation`
    -   `perf: optimize assets and production experience`
-   Do not create an empty commit.
-   If tests fail, fix them before committing.
-   If a failure cannot be resolved, do not claim the phase is complete
    or create a completion commit. Report the blocker and ask how to
    proceed.
-   If Git is not initialized, explain this and ask before initializing
    it.
-   If committing is blocked by repository policy or environment
    limitations, report that clearly and do not claim a commit was
    created.

### Mandatory phase sequence

  -----------------------------------------------------------------------
  Phase                   Scope                   Approval required after
                                                  phase
  ----------------------- ----------------------- -----------------------
  0                       Repository inspection,  Yes
                          asset inventory,        
                          architecture,           
                          `structure.md`          

  1                       Design system, Persian  Yes
                          fonts, RTL, layout      
                          foundation              

  2                       Website sections, menu, Yes
                          restaurant content,     
                          ordering links          

  3                       Independent 3D          Yes
                          ingredient models and   
                          assembled scene         

  4                       Scroll-driven           Yes
                          disassembly and reverse 
                          reassembly              

  5                       Optional burger         Yes
                          interaction, UI polish, 
                          accessibility           

  6                       Performance, SEO,       Yes
                          responsive QA, final    
                          production verification 
  -----------------------------------------------------------------------

A phase is not complete merely because its code has been written. It is
complete only after its tests and fixes, review, and commit (where
permitted) have been handled and the user has approved moving forward.

## 12. Definition of done

The project is complete only when:

-   The implemented structure matches this document or deviations are
    documented.
-   The website is Persian-first and correctly RTL.
-   Restaurant facts and menu data are verified and not fabricated.
-   Original brand assets are respected.
-   The actual menu and external Snappfood ordering links work.
-   The 3D ingredients are independently controllable.
-   Scroll down separates the burger and scroll up reassembles it.
-   The animation remains synchronized during reversal and refresh.
-   Mobile and reduced-motion experiences remain usable.
-   WebGL/model failure does not break the website.
-   Required tests and production build pass.
-   Every phase has a recorded summary and commit status.
-   The user has explicitly approved each phase transition.
