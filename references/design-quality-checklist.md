# Design Quality Checklist

Run this audit before completing any UI or frontend task built with `website-design-dna`:

- [ ] **Visual Restraint:** Crisp white/slate surfaces, `#001F3F` dark anchors, and `#2f8ecd` accents; no gratuitous neon, heavy drop shadows, or clutter.
- [ ] **No Unnecessary Containers:** Section eyebrows are bare uppercase labels (no pill boxes); icons are standalone or watermarked cleanly.
- [ ] **Non-Card Alternatives Used Where Appropriate:** Directories, FAQs, and indices use hairline dividers (`divide-y` / `divide-x`) rather than repetitive boxed cards.
- [ ] **Typography Hierarchy:** Tight display headings (`tracking-tight`), readable body widths (`max-w-xl`–`max-w-3xl`), `tabular-nums` on numbers/indices.
- [ ] **Scroll & Motion Smoothness:**
  - [ ] No `transition-all` on Framer Motion `whileInView` elements.
  - [ ] No `backdrop-blur` on continuously moving 60fps elements.
  - [ ] Lenis + GSAP share one ticker (`autoRaf: false`) if both are present.
  - [ ] SVG group reveals (`<g>`) rather than hundreds of per-node `getBBox()` tweens.
  - [ ] `sessionStorage` / `localStorage` writes on scroll are debounced.
- [ ] **Responsive Adaptation:** Mobile (`< 768px`), tablet (`768px–1023px`), and desktop (`>= 1024px`) are intentionally adapted; floating mobile UI clears content and progress bars.
- [ ] **Accessibility & Build:** `useReducedMotion()` respected everywhere; `aria-hidden` on decorative layers; `tsc --noEmit` / build passes with zero errors.
