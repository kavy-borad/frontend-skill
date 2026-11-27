# Animation & Motion DNA

## Libraries & Ticker Architecture
- **GSAP + ScrollTrigger** for scroll-scrubbed timelines and sticky-track choreography.
- **Lenis (`lerp: 0.1`, `autoRaf: false`)** driven inside `gsap.ticker.add((t) => lenis.raf(t * 1000))` with `gsap.ticker.lagSmoothing(0)` and `lenis.on("scroll", ScrollTrigger.update)` — guarantees zero frame drift between smooth scroll and ScrollTrigger.
- **Framer Motion** for `AnimatePresence` transitions, `whileInView` card reveals, `useScroll` / `useMotionValueEvent`, and high-frequency `useMotionValue` rigs.
- **CSS Keyframes** for pre-hydration boot loader (`index.html`) and infinite marquees.

## Signature Motion Behaviors
1. **Pre-Hydration Split-Merge Boot Loader:**
   - Inline `<svg>` + `@keyframes` in `index.html` plays a one-time (`1 forwards`, `0.72s cubic-bezier(0.22, 1, 0.36, 1)`) split-merge mark immediately on HTML parse (zero white flash), then fades out smoothly (`0.16s`) once React mounts.
2. **Hero Bounded 2D Physics -> Scroll Scrub:**
   - Custom `requestAnimationFrame` 2D disc physics (`SUBSTEPS = 3`, `BASE_GRAVITY = 760`) inside a rounded-rectangle SVG loop.
   - **Critical Rule:** Re-clamp all bodies to bounds and rounded corners *after* pairwise disc-to-disc separation on every substep so crowded tokens never escape the box.
   - Fades out on scroll (`p >= 0.025`) while `ScrollTrigger` (`scrub: 0.65`) scrubs sequentially through feature icons and descriptions.
3. **Scroll-Scrubbed Unveil & Domes:**
   - `CustomProjectBanner`: `clipPath: inset(0% 100% 0% 0% round 24px)` -> `inset(0% 0% 0% 0% round 24px)` with `scrub: 0.9`.
   - `WhyChooseUsSection`: Concentric arches scale from `0.08` -> `1` (`scrub: 0.6`) with staggered card reveals (`stagger: 0.08`).
4. **Group SVG Reveals (Footer Wordmark):**
   - Never animate 200+ individual SVG `<rect>`/`<path>` nodes with `transformOrigin: "50% 50%"` (triggers `getBBox()` layout thrash). Group tiles into 3 `<g>` layers and animate once via `IntersectionObserver` (`force3D: true`).
5. **Scroll-Triggered Live Charts:**
   - Initialize chart data at `0`, sweep up when `IntersectionObserver` detects visibility (`threshold: 0.25`), and run gentle oscillating updates only while on screen and `!document.hidden`.

## Strict Motion Rules
- **Never combine `whileInView` on `<motion.div>` with CSS `transition-all`** — it causes visible card flicker on scroll. Put hover `transition-[transform,box-shadow]` on an inner wrapper.
- **No `backdrop-blur` on continuously moving 60fps elements** (prevents per-frame GPU backdrop readbacks).
- **Always honor `useReducedMotion()` and `@media (prefers-reduced-motion: reduce)`.**
