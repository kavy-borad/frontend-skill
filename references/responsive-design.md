# Responsive Design DNA

Adapt layouts intentionally per viewport rather than naively scaling desktop down.

## Breakpoints
Standard Tailwind breakpoints: `sm (640px)`, `md (768px)`, `lg (1024px)`, `xl (1280px)`, `2xl (1536px)`.

## Viewport-Specific Adaptations

| Component | Mobile (`< 768px`) | Tablet (`768px–1023px`) | Desktop (`>= 1024px`) |
|---|---|---|---|
| **Blueprint Grid (`HeroArchitectureBg`)** | `3` columns, `dpr <= 1.5` | `6` columns, `dpr <= 2` | `6` columns, ambient right glow visible |
| **Physics Tokens (`HeroTechNodes`)** | `4` tokens (`radius: 20`), no drag | `4` tokens (`radius: 20`) | All `7` tokens (`radius: 24`), drag + nudge |
| **WhyChooseUs** | Non-pinned scroll-scrubbed reveal | Non-pinned scroll-scrubbed reveal | `lg:sticky` track + concentric arch scale |
| **Navbar** | Hamburger + spring-staggered drawer | Hamburger + spring-staggered drawer | Centered dark pill nav + mega dropdown |
| **ScrollMascot** | `64px`, `left: 10px`, `bottom: calc(2px + safe-area)` | `96px`, `left: 20px`, `bottom: 22px` | `120px`, `left: 24px`, `bottom: 22px` |
| **Floating Contact** | Auto-hides while scrolling (`300ms` restore) | Always visible (`right-6 bottom-8`) | Always visible (`right-6 bottom-8`) |
| **Offer Ticker** | Hidden whenever `scrollY > 100` | Hides on downscroll, shows on upscroll | Hides on downscroll, shows on upscroll |
| **Footer Chevrons** | Hidden (`hidden lg:block`) | Hidden (`hidden lg:block`) | Flush-left `absolute -left-5` on hover |
