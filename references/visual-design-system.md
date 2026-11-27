# Visual Design System

## Identity & Mood
- **Swiss-Tech Architectural Minimalism:** Clean white (`#FFFFFF`) and soft slate (`#F8FAFC`) canvases paired with crisp `1px` structural hairlines, subtle blueprint grid lines (`rgba(148, 163, 184, 0.14)`), and `+` crosshairs (`rgba(148, 163, 184, 0.48)`).
- **High-Contrast Anchors:** Deep Navy (`#001F3F` / `#0F172A`) reserved for primary CTAs, dark feature banners, and key headings.
- **Electric Sky-Blue Signature:** `#2f8ecd` (with `#2563EB` / `#3B82F6` supporting accents) used intentionally for active states, links, indicators, and progress bars.

## Core Color Tokens

| Role | Token / Value | Usage |
|---|---|---|
| Primary Navy | `#001F3F`, `#0F172A` (`slate-900`) | Primary CTA buttons, dark banners, SVG loop strokes, headings |
| Primary Sky Blue | `#2f8ecd` | Brand accent, active borders, links, focus cues |
| Electric Blue | `#2563EB` (`blue-600`), `#3B82F6` (`blue-500`) | Active dots, icons, progress gradients |
| Canvas White | `#FFFFFF` | Primary page background, boot loader, spotlight surfaces |
| Surface Soft | `#F8FAFC` (`slate-50`), `#F4F8FD` | Alternating section bands, card footers |
| Text Primary | `#0F172A` (`slate-900`), `#111827` (`gray-900`) | Display & section titles |
| Text Muted | `#475569` (`slate-600`), `#64748B` (`slate-500`) | Body copy, metadata, footer links |
| Hairline Border | `rgba(226, 232, 240, 0.8)` (`border-slate-200/80`) | Section dividers, list separators, clean borders |
| Multi-Accent Palette | `text-blue-600`, `text-purple-600`, `text-cyan-600`, `text-emerald-600`, `text-amber-500`, `text-rose-500` | Distinct icon differentiation across stat/feature grids |

## Surface & Depth Rules
- **Hairlines over Heavy Shadows:** Prefer `1px` borders (`border-slate-200/80`, `border-blue-100`) and subtle surface contrast over large drop shadows (`shadow-xl`/`shadow-2xl`).
- **Directional Hero Wash:** Use subtle asymmetric washes (pure white content side transitioning to soft `rgba(239, 246, 255, 0.65)` -> `rgba(224, 231, 255, 0.88)` on the visual side) rather than full-page noisy gradients.
- **No Unnecessary Icon/Label Containers:**
  - Keep section eyebrows as bare uppercase text + optional pulsing dot (no pill background/border).
  - Keep icons standalone where possible; if a card uses a tinted surface, match it to the icon's semantic color (`bg-blue-50/75`, `bg-indigo-50/75`, `bg-sky-50/75`) or use a low-opacity background watermark silhouette (`w-36 h-36`, `opacity-[0.08]`) instead of stacked white boxes.
