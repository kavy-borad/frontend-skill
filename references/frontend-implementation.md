# Frontend Implementation Philosophy

## Stack & Routing
- **React + TypeScript + Vite + Tailwind CSS v4** (`@tailwindcss/vite`).
- **Eager Route Imports:** Primary routes are imported eagerly in `App.tsx` (avoiding `React.lazy` route-level Suspense) so route clicks open instantaneously without network-chunk lag.
- **Scroll Restoration (`ScrollManager`):**
  - Maintain an in-memory `Map<string, number>` keyed by router entry `key`.
  - Update the map immediately on scroll, but **debounce `sessionStorage.setItem` (`250ms`)** during active scrolling and flush synchronously on `pagehide`/`beforeunload`.

## Performance Guardrails
1. **Immediate Boot Reveal:** Inline critical loader HTML+CSS in `index.html` before the app script so slow hydration never flashes a blank white screen.
2. **Pause Off-Screen Work:** Use `IntersectionObserver` + `document.hidden` listeners on canvas/physics/chart loops (`useHeroPhysics`, `Quotation` ECharts).
3. **Avoid `ScrollTrigger` Pin-Spacer Mutations:** Prefer CSS `sticky` containers inside outer scroll tracks.
4. **Canvas DPR Capping:** Cap `window.devicePixelRatio` at `1.5` on mobile and `2` on desktop; redraw only on `ResizeObserver`.

## Accessibility
- Check `useReducedMotion()` in every motion component and provide static fallbacks.
- Mark decorative grids, watermarks, and mascots `aria-hidden="true"`.
- Use native `<button type="button">` and `<Link>` elements with descriptive `aria-label` / `aria-pressed`.
