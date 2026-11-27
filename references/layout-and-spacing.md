# Layout & Spacing System

## Container Widths
- **Standard Content Sections:** `max-w-7xl mx-auto px-4 sm:px-6 md:px-12`
- **Focused Feature Domes:** `max-w-6xl mx-auto px-4 md:px-6`
- **Wide Editorial / Footer / Contact:** `max-w-[1400px]` to `max-w-[1600px] mx-auto px-6 md:px-12`

## Grid & Composition Patterns
1. **Asymmetric 12-Column Split (`lg:grid-cols-12 gap-6 lg:gap-8 items-start`):**
   - Left (`lg:col-span-5 lg:sticky lg:top-28`): Visual spotlight / summary card.
   - Right (`lg:col-span-7`): Open editorial index list or interactive directory.
2. **3-Column Open Architectural Row:**
   - `grid grid-cols-1 md:grid-cols-3 divide-y md:divide-y-0 md:divide-x divide-slate-200/80 border-y border-slate-200/80`
   - Ideal for FAQs, principles, or key metrics without boxed cards.
3. **Sticky Scroll Track (Avoid GSAP `pin-spacer`):**
   - Wrap a `sticky top-0 min-h-screen` viewport inside a taller outer track (`h-[...vh]`) and scrub GSAP `ScrollTrigger` from `top top` to `bottom bottom`. This avoids DOM mutation and layout jumps.

## Spacing Rhythm
- **Section Vertical Padding:** `py-12 md:py-16` (compact bands) to `py-24` (primary bands).
- **Grid Gaps:** `gap-3.5 sm:gap-5 md:gap-7` for dense grids; `gap-6 md:gap-8` for standard cards.
- **Hidden Scrollbar:** Apply `scrollbar-width: none`, `-ms-overflow-style: none`, and `::-webkit-scrollbar { display: none }` on `html, body` and horizontal drag-scroll rows (`overflow-x: clip`).
