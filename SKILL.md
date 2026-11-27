---
name: frontend-design
description: Create premium, modern, visually distinctive websites and frontend experiences using a detailed design system covering layout composition, typography, color, spacing, motion design, animations, interactions, responsive behavior, and frontend implementation quality. Use when building or redesigning websites, landing pages, SaaS applications, dashboards, and frontend interfaces.
---

# Frontend Design Skill

Apply a disciplined, Swiss-tech architectural design system — crisp light canvases (`#FFFFFF` / `#F8FAFC`), deep navy anchors (`#001F3F` / `#0F172A`), electric sky-blue accents (`#2f8ecd`), hairline dividers, intentional GPU-composited motion, and responsive-first execution — adapted cleanly to each project's brand and content.

## Workflow

1. **Understand Requirements First:** Clarify the user's product, audience, content, and functional goals before designing or coding.
2. **Inspect Existing Code:** Check `package.json`, framework, routing, styling setup, and existing components. Reuse installed dependencies and preserve existing business logic.
3. **Read Relevant References Before Designing:**
   - [Visual Design System](references/visual-design-system.md) — Surface philosophy, color tokens, gradients, hairlines, and anti-clutter rules.
   - [Typography System](references/typography-system.md) — Scale, weights, tracking, bare eyebrows, tabular numerals, and text reveals.
   - [Layout & Spacing](references/layout-and-spacing.md) — Container widths, asymmetric splits, sticky scroll tracks, and spacing rhythm.
   - [Animation & Motion](references/animation-and-motion.md) — GSAP + Lenis ticker sync, Framer Motion, CSS keyframes, and zero-flicker rules.
   - [Component Patterns](references/component-patterns.md) — Editorial index lists, open FAQ grids, watermarked blocks, headers, footers, and charts.
   - [Interaction Guidelines](references/interaction-guidelines.md) — Click-to-select, hover states, physics tactility, and mobile scroll hygiene.
   - [Responsive Design](references/responsive-design.md) — Intentional viewport adaptations across mobile, tablet, and desktop.
   - [Frontend Implementation](references/frontend-implementation.md) — Architecture, performance, routing, and accessibility.
   - [Design Quality Checklist](references/design-quality-checklist.md) — Pre-completion audit gate.
4. **Adapt Intelligently:** Preserve the visual craft, hierarchy, restraint, and motion philosophy while adapting structure, copy, and palette to the target product. Avoid generic AI templates and avoid copying the exact same page layout across unrelated products.
5. **Maintain Restraint & Performance:**
   - Avoid excessive gradients, heavy drop shadows, gratuitous glassmorphism, and unnecessary boxed cards or pill containers.
   - Never combine CSS `transition-all` with Framer Motion `whileInView` on the same element.
   - Respect `prefers-reduced-motion` (`useReducedMotion()` + CSS media query) on every animation.
6. **Verify Visual & Code Quality:** Run through [Design Quality Checklist](references/design-quality-checklist.md) and confirm type-checking/build passes cleanly.
