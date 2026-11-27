# Typography System

## Font Stack & Base
- Use clean geometric sans-serif (`font-sans` via Tailwind `@apply font-sans` in base layer).
- Prioritize crisp weight contrast (`font-bold` headings vs `font-normal` / `font-light` body copy) and tight display tracking.

## Hierarchy Scale

| Role | Classes / Sizing | Tracking & Leading |
|---|---|---|
| **Hero / Page Display (`h1`)** | `text-5xl md:text-7xl font-bold` | `tracking-tight leading-[0.9]` to `leading-tight` |
| **Section Heading (`h2`)** | `text-3xl sm:text-4xl md:text-5xl lg:text-6xl font-bold` | `tracking-tight leading-tight` |
| **Card / Block Title (`h3`)** | `text-lg sm:text-xl md:text-2xl font-bold` | `leading-snug` |
| **Section Eyebrow** | `text-[10px] sm:text-xs font-bold uppercase` | `tracking-widest` or `tracking-[0.2em]`, bare text (no pill box) |
| **Body Copy** | `text-sm sm:text-base md:text-lg text-slate-600` | `leading-relaxed`, constrained `max-w-xl`–`max-w-3xl` |
| **Step / Stat Indices** | `text-xs font-bold tabular-nums` | `tabular-nums` prevents layout jitter during counting/lists |

## Signature Text Motion
1. **One-Time Glitch Accent (`GlitchWord`):**
   - Apply only to 1–2 key words in a section headline (`useInView(..., { once: true, amount: 0.45 })`).
   - 4 alphanumeric scramble steps at `120ms/step` (`~0.48s` total) with subtle horizontal `clip-path: inset(...)` slices, then settle permanently.
2. **Ghost-Guided Paragraph Rewrite (`RewriteParagraph`):**
   - Render full paragraph immediately at low opacity (`opacity-35`) as a stable layout guide (zero CLS), then sweep full-opacity text across via `requestAnimationFrame` (`~46 chars/sec`) with a pulsing `2px` caret.
   - Sequence sibling cards one-by-one via `onComplete`.
