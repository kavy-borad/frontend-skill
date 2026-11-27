# KarmaDude Website â€” Complete Design DNA Report

## 1. Executive Summary
This project (`karma-dude`) is a **React 19 + TypeScript + Vite 6 + Tailwind CSS v4** digital agency & product engineering website. Its visual identity blends **Swiss architectural precision** (1px canvas blueprint grids, crosshair `+` markers, hairline dividers, tabular step indices) with **electric sky-blue / deep-navy tech accents**, **purposeful scroll-driven storytelling** (GSAP ScrollTrigger + Lenis), and **bespoke interactive physics & SVG motion** (custom 2D disc physics in the hero, scroll-reactive mascot, pixel-tile wordmark, pre-hydration split-merge K loader).

---

## 2. Visual Identity
- **Overall Style:** Editorial Swiss-Tech / Architectural Minimalism on crisp white (`#ffffff`) and soft slate (`#f8fafc`) surfaces, contrasted with deep navy (`#001F3F` / `#0F172A`) and electric sky blue (`#2f8ecd` / `#2563EB`).
- **Brand Personality:** Engineering-first, confident, modern, tactile, and transparent â€” prioritizing clarity and craft over flashy dark-mode neon or heavy drop shadows.
- **Hierarchy & Composition:**
  - Asymmetric split hero (`flex-1` typography left + `HeroRightLoop` physics/scroll arena right) over a directional white-to-blue-tint architectural grid.
  - Alternating rhythm of full-bleed light sections, soft gradient/dome bands (`WhyChooseUsSection`), dark navy high-contrast CTA anchors (`#001F3F`), and clean hairline-divided editorial lists (`IndustriesShowcase`, Contact FAQ).
- **Anti-Generic Distinction:**
  - Custom HTML5 `<canvas>` 1px blueprint grid with `+` crosshairs (`HeroArchitectureBg`) instead of generic stock blobs.
  - Pre-hydration inline SVG split-merge K loader (`index.html`) handing off seamlessly to React (`PageLoader`).
  - Interactive 2D rigid-body physics tokens bounded inside a rounded-rectangle SVG loop (`HeroRightLoop` + `useHeroPhysics`), transitioning into a scroll-scrubbed showcase.
  - Open hairline-divided index lists and watermarked contact blocks instead of repetitive boxed cards everywhere.

---

## 3. Design Philosophy
1. **White-First Clarity:** Light surfaces dominate (`#ffffff`, `#f8fafc`); dark navy (`#001F3F` / `#0F172A`) is reserved for primary CTAs, headers, and high-impact banners.
2. **Flat / Hairline Depth over Heavy Shadows:** Cards and lists favor crisp `1px` borders (`border-slate-200/80`, `border-blue-100`) and subtle background tints over heavy drop shadows.
3. **Typography-Led Eyebrows:** Section eyebrows are bare uppercase tracking labels (`tracking-widest`, `text-xs font-bold uppercase`) with optional pulsing status dots â€” avoiding unnecessary pill boxes.
4. **Intentional Motion:** Motion is choreographed to reinforce structure (scroll-scrubbed reveals, physics interactions, one-time glitch/rewrite text reveals), while respecting `useReducedMotion()`.

---

## 4. Color System
Extracted directly from `src/components/`, `src/index.css`, and `index.html`:

| Token Role | Hex / CSS Value | Usage |
|---|---|---|
| **Primary Brand Navy** | `#001F3F` / `#0F172A` (`slate-900`) | Primary buttons, dark CTA banners, hero loop stroke, headings |
| **Primary Brand Sky Blue** | `#2f8ecd` | Primary brand accent, links, active borders, K logo wing |
| **K Logo Deep Navy** | `#20264b` | Preloader K stem |
| **Electric Blue Accent** | `#2563EB` (`blue-600`) / `#3B82F6` (`blue-500`) | Active dots, icons, progress gradients, mascot |
| **Surface White** | `#FFFFFF` | Page canvas, loader background, spotlight cards |
| **Surface Soft Slate** | `#F8FAFC` (`slate-50`) / `#F4F8FD` | Alternating bands, subtle card footers |
| **Hero Right Tint Gradient** | `linear-gradient(95deg, #ffffff 0%, #ffffff 48%, rgba(239,246,255,0.65) 62%, rgba(219,234,254,0.78) 82%, rgba(224,231,255,0.88) 100%)` | Hero directional wash |
| **Text Primary** | `#0F172A` (`slate-900`) / `#111827` (`gray-900`) | Headlines, titles |
| **Text Body / Muted** | `#475569` (`slate-600`) / `#64748B` (`slate-500`) | Descriptions, footer links |
| **Hairline Border** | `rgba(226, 232, 240, 0.8)` (`border-slate-200/80`) | Dividers, clean borders |
| **Semantic Multi-Accent** | `#0284C7` (sky), `#15803D` (emerald), `#B45309` (amber), `#9333EA` (purple), `#F97316` (orange), `#C2410C` (aws-orange), `#F43F5E` (rose) | Stat cards, tech tokens, service pages |

---

## 5. Typography System
- **Font Family:** Tailwind `font-sans` (`@apply font-sans` in `src/index.css`; system UI / clean geometric sans stack).
- **Scale & Hierarchy:**
  - **Hero H1 / Page Display:** `text-5xl md:text-7xl font-bold tracking-tight leading-[0.9]` to `leading-tight`.
  - **Section H2:** `text-3xl sm:text-4xl md:text-5xl lg:text-6xl font-bold tracking-tight`.
  - **Card / Subsection H3:** `text-lg sm:text-xl md:text-2xl font-bold`.
  - **Eyebrow Labels:** `text-[10px] sm:text-xs font-bold uppercase tracking-widest` or `tracking-[0.2em]`.
  - **Body Copy:** `text-sm sm:text-base md:text-lg text-slate-600 leading-relaxed`.
  - **Tabular Indices:** `tabular-nums` on step numbers (`01`â€“`08`) and counters.
- **Text Motion:**
  - `GlitchWord`: 4-step (`120ms/step`, `~0.48s` total) one-time alphanumeric scramble + horizontal clip slice (`inset(...)`) on scroll-into-view (`once: true, amount: 0.45`).
  - `RewriteParagraph`: Ghost-guided `requestAnimationFrame` character sweep (`0.046 chars/ms`, `~2.4s/card`) with pulsing caret, sequenced across sibling cards.

---

## 6. Layout System
- **Container Widths:** `max-w-7xl` (`1280px`) on Home & standard sections; `max-w-[1400px]` in Footer/Contact; `max-w-[1600px]` in Contact hero; `max-w-6xl` in `WhyChooseUsSection`.
- **Sticky Scroll Tracks:** `Hero` and `WhyChooseUsSection` use CSS `sticky` inside taller scroll tracks (`gsap.matchMedia()` + `ScrollTrigger` scrubbing `top top` to `bottom bottom`), avoiding GSAP `pin-spacer` DOM mutations.
- **Asymmetric Splits:** `lg:grid-cols-12` (`lg:col-span-5` sticky spotlight + `lg:col-span-7` editorial index list in `IndustriesShowcase` and `Contact`).
- **Scrollbar:** Hidden site-wide via `scrollbar-width: none`, `-ms-overflow-style: none`, and `::-webkit-scrollbar { display: none }`.

---

## 7. Spacing System
- **Section Vertical Padding:** `py-12 md:py-16` (compact bands) up to `py-24` (major bands).
- **Container Horizontal Padding:** `px-4 sm:px-6 md:px-12`.
- **Grid Gaps:** `gap-3.5 sm:gap-5 md:gap-7` (feature grids), `gap-6 lg:gap-8` (asymmetric splits).
- **Card Internal Padding:** `p-4 sm:p-6 md:p-7` (dense cards) to `p-8 md:p-12` (hero/form containers).

---

## 8. Component Patterns
1. **Navbar (`Navbar.tsx`):** Transparent over Home hero, transitioning on scroll (`window.scrollY > window.innerHeight - 100`) to `bg-white/95 backdrop-blur-md`; centered dark pill nav bar (`bg-[#2d3748] backdrop-blur-xl rounded-full`) on desktop; spring-staggered mobile drawer (`stiffness: 300, damping: 25`).
2. **Hero Physics & Scroll Loop (`HeroRightLoop.tsx`, `HeroTechNodes.tsx`, `useHeroPhysics.ts`):** Custom 2D rigid-body disc physics (`SUBSTEPS = 3`, `BASE_GRAVITY = 760`, rounded-rectangle boundary clamping after pairwise separation) that fades out on scroll as `ScrollTrigger` scrubs through big centered tech cards + slim progress bar.
3. **Editorial Index List (`IndustriesShowcase.tsx`):** Sticky visual spotlight card paired with a non-card hairline-divided (`divide-y`) clickable index list with left accent bar and sliding arrow.
4. **Open Architectural FAQ & Watermarked Contact Blocks (`Contact.tsx`):** 3-column `divide-x` FAQ row and borderless watermarked contact blocks (`w-36 h-36` low-opacity Lucide icons in `-bottom-5 -right-5`).
5. **Footer (`Footer.tsx`, `FooterPixelWordmark.tsx`):** 4-column grid with flush-left hover chevrons (`absolute -left-5`), outlined email CTA (`rounded-xl border`), and GPU-animated pixel-tile SVG wordmark.
6. **Floating Utilities:** Bottom-right `FloatingContactIcons` (auto-hides while scrolling on `< 768px`) and bottom-left `ScrollMascot` (velocity-driven 4-phase SVG run oscillator).

---

## 9. Animation Library Analysis
Verified from `package.json`:
- **`gsap` (`^3.15.1`) + `ScrollTrigger`:** Scroll-scrubbed timelines (`HeroRightLoop`, `WhyChooseUsSection`, `CustomProjectBanner`, `ServicesCircuitBg`) and `IntersectionObserver` group reveals (`FooterPixelWordmark`).
- **`lenis` (`^1.3.28`):** Global smooth wheel/touch scrolling (`lerp: 0.1`, `autoRaf: false`) driven by `gsap.ticker` in `SmoothScrollProvider.tsx` so Lenis and `ScrollTrigger` share one rAF loop.
- **`framer-motion` (`^12.12.1`):** Component mount/unmount (`AnimatePresence`), `whileInView` reveals, `useScroll`/`useMotionValueEvent`, `useMotionValue`/`useSpring` (mascot rig), and `useReducedMotion()`.
- **CSS Keyframes:** Pre-hydration `#kd-boot-loader` (`index.html`), `PageLoader` split-merge (`index.css`), mobile marquee (`25s linear infinite`).
- **`echarts` (`^5.6.0`):** Interactive Before/After bar chart & Satisfaction pie chart in `Quotation.tsx` with `IntersectionObserver` scroll trigger and live oscillation.
- **Custom Physics (`useHeroPhysics.ts`):** Pure TypeScript rAF 2D disc physics (no external physics engine).

---

## 10. Animation Behavior Catalog

| Element | Trigger | Start -> End | Duration / Easing | Library |
|---|---|---|---|---|
| **Boot K Loader** | HTML parse | Split stem/wing (`Â±135px/155px`) -> merged `scale(1)` | `0.72s cubic-bezier(0.22,1,0.36,1)` once | Inline CSS (`index.html`) |
| **Hero Loop Path** | Mount | `pathLength: 0 -> 1` + travelling dash (`strokeDashoffset: -936`) | `1.05s` reveal, `4.5s linear infinite` pulse | Framer Motion |
| **Hero Tech Nodes** | Mount / Drag / Click / Tilt | Bounded 2D gravity & elastic collisions inside rounded box | Continuous rAF (`3` substeps) until sleep | Custom `useHeroPhysics` |
| **Hero Tech Showcase** | Scroll (`top top` -> `bottom bottom`) | Physics fades out; 7 tech icons & descriptions scrub sequentially | `scrub: 0.65`, `back.out(1.35)` | GSAP ScrollTrigger |
| **GlitchWord** | InView (`once: true, amount: 0.45`) | 4 alphanumeric scramble frames + `clipPath` slice -> settled word | `4 * 120ms = 480ms` once | React + `useInView` |
| **RewriteParagraph** | Sequential `active` prop | `0 -> text.length` chars at `0.046 chars/ms` over ghost text | `~2.4s` per card via rAF | Custom rAF |
| **WhyChooseUs Domes** | Scroll (`top top` -> `bottom bottom`) | Outer/inner domes `scale(0.08)->1`, cards `y:44, scale:0.93 -> 0, 1` | `scrub: 0.6`, `stagger: 0.08` | GSAP ScrollTrigger |
| **CustomProjectBanner** | Scroll (`top 82%` -> `top 26%`) | `clipPath: inset(0 100% 0 0 round 24px)` -> full unveil | `scrub: 0.9`, `power2.out` | GSAP ScrollTrigger |
| **Ourworks Cards** | InView (`once: true, amount: 0.08`) | `opacity: 0, y: 20` -> `1, 0` | `0.4s [0.22,1,0.36,1]` | Framer Motion |
| **Footer Wordmark** | `IntersectionObserver (0.15)` | 3 SVG `<g>` groups `opacity:0, y:12` -> `1, 0` | `0.45sâ€“0.5s power3.out` | GSAP + IO |
| **ScrollMascot** | Lenis / window scroll velocity | Idle breathing -> 4-phase run cycle -> stopping -> happy/sleepy | `0.48s` / `0.34s` stride cycle | Framer MotionValues |

---

## 11. Motion Principles
1. **One-Time Reveals by Default:** Section headers, glitch words, rewrite paragraphs, and footer wordmark play once (`once: true` / `played` flag) so scrolling back up never feels repetitive.
2. **GPU-Only Properties:** Animate `transform` (`translate3d`, `scale`, `rotate`), `opacity`, and `clip-path` â€” never animate `width`, `height`, `top`, `left`, or `box-shadow` in scroll loops.
3. **Never Mix `transition-all` with Framer Motion:** Hover transitions (`transition-[transform,box-shadow]`) live on an inner wrapper, never on the `<motion.div>` being animated by `whileInView`.
4. **Group SVG Animations:** Animate `<g>` containers rather than hundreds of individual `<rect>`/`<path>` nodes.
5. **Single Shared Ticker:** Lenis runs with `autoRaf: false` inside `gsap.ticker` so smooth scroll and `ScrollTrigger` never drift by a frame.

---

## 12. Interaction Patterns
- **Strict Click-to-Select Lists:** `IndustriesShowcase` uses `onClick` + `aria-pressed` (not hover-switching) for deliberate selection.
- **Physics Tactility:** Desktop tokens support pointer drag, click nudge, and subtle cursor-tilt gravity; mobile disables pointer drag and offers an opt-in iOS DeviceOrientation tilt button.
- **Mobile Scroll Hygiene:** `FloatingContactIcons` fades out while scrolling on `< 768px` (`300ms` restore) and `ScrollHideTicker` stays hidden past `scrollY > 100` on mobile so bottom UI never collides with content.

---

## 13. Responsive Design Rules
- **Breakpoints:** Tailwind defaults (`sm: 640px`, `md: 768px`, `lg: 1024px`, `xl: 1280px`, `2xl: 1536px`).
- **Intentional Mobile Adaptations:**
  - `HeroArchitectureBg` switches from `6` grid columns on desktop to `3` on mobile (`dpr` capped at `1.5` on mobile, `2` on desktop).
  - `HeroTechNodes` renders `4` tokens on mobile/tablet (`radius: 20`) vs all `7` on desktop (`radius: 24`).
  - `WhyChooseUsSection` uses sticky scroll choreography on `lg+` and non-pinned scroll-scrubbed reveal on `< 1024px`.
  - `ScrollMascot` scales from `120px` (`bottom: 22px, left: 24px`) on desktop down to `64px` (`bottom: calc(2px + env(safe-area-inset-bottom, 0px)), left: 10px`) on mobile.
  - `Footer` hides hover chevrons on `< lg`.

---

## 14. Frontend Architecture
- **Stack:** React 19, TypeScript (`~5.7.2`), Vite 6, React Router DOM 7 (`BrowserRouter`), Tailwind CSS v4 (`@tailwindcss/vite`).
- **Eager Route Loading:** All routes in `App.tsx` are eagerly imported (no `React.lazy` route chunks) to guarantee zero click-navigation lag.
- **Scroll Restoration:** `ScrollManager` maintains an in-memory `Map<string, number>` + `250ms` debounced `sessionStorage` persistence, restoring scroll immediately on `POP` / reload.

---

## 15. Asset Usage
- **Images:** `.webp` and `.png` assets under `src/assets/` (`KARMDUDE NEW.webp`, `Sercives/`, `product image/`, `Developer_Image/`), with `loading="lazy"` on below-the-fold cards.
- **Icons:** `@fortawesome/fontawesome-free` (tech & UI icons), `lucide-react` (nav, footer, contact), `react-icons` (social brand icons), and custom inline SVGs (`NextJsSymbol`, `MascotCharacter`, `FooterPixelWordmark`, `ServicesCircuitBg`).

---

## 16. Performance Techniques
1. **Zero White-Screen Boot:** Pre-hydration inline SVG + CSS keyframe loader in `index.html`.
2. **Debounced Storage Writes:** `sessionStorage.setItem` debounced `250ms` during scroll, flushed on `pagehide`/`beforeunload`.
3. **Avoid Per-Frame Backdrop Blur on Moving Elements:** Moving physics tokens omit `backdrop-blur` to prevent per-frame GPU readbacks.
4. **Pause Off-Screen Animations:** `useHeroPhysics` and `Quotation` ECharts pause via `IntersectionObserver` and `document.hidden`.
5. **CSS Sticky Over GSAP Pinning:** Avoids `pin-spacer` DOM reflows.

---

## 17. Accessibility Patterns
- `useReducedMotion()` checked in every animated component (`HeroRightLoop`, `HeroTechNodes`, `WhyChooseUsSection`, `CustomProjectBanner`, `GlitchWord`, `RewriteParagraph`, `FooterPixelWordmark`, `ScrollMascot`, `PageLoader`), plus `@media (prefers-reduced-motion: reduce)` in CSS.
- Decorative backgrounds, grids, and mascots marked `aria-hidden="true"`.
- Interactive controls use native `<button type="button">` with `aria-label` / `aria-pressed`.

---

## 18. Verified Facts vs. Inferred Details
- **Verified from source:** All package versions, hex/RGBA colors, Tailwind classes, GSAP/Lenis/Framer Motion timings, `useHeroPhysics` constants, `FooterPixelWordmark` group animation, `ScrollManager` debounce, and responsive breakpoints.
- **Inferred:** Live visual frame timings on low-end mobile devices (not benchmarked on physical mobile hardware in this session); design intent of non-inspected backup/form pages (`Quotation_backup.tsx`, `StudentForm.tsx`).

---

## 19. Reusable Design Rules
1. Pair crisp light architectural surfaces (`#ffffff` / `#f8fafc` + `1px` grid/hairlines) with `#001F3F` dark navy anchors and `#2f8ecd` sky-blue accents.
2. Keep section eyebrows as clean uppercase labels without pill boxes.
3. Prefer open hairline-divided grids (`divide-x` / `divide-y`) and watermarked blocks over repetitive white-card grids.
4. Sync Lenis (`autoRaf: false`) inside `gsap.ticker` whenever both smooth scroll and `ScrollTrigger` are used.
5. Never put CSS `transition-all` on a Framer Motion animated element.

---

## 20. Anti-Patterns to Avoid
- Overusing `rounded-full` pill containers around every label, icon, or badge.
- Combining `whileInView` with `transition-all` (causes visible scroll flicker).
- Animating hundreds of individual SVG `<rect>`/`<path>` nodes with `transformOrigin: "50% 50%"` on scroll.
- Running `sessionStorage.setItem` synchronously on every `scroll` event.
- Applying `backdrop-blur` to continuously moving 60fps elements.
- Leaving floating mobile widgets visible during active mobile scroll when they overlap bottom progress/content.
