# Component Patterns

## 1. Editorial Index List (Non-Card Directory)
Replace repetitive 2x4 white card grids with hairline-divided interactive rows (`divide-y divide-slate-200/80 border-y border-slate-200/80`):
- Left active accent bar (`w-[3px] h-7 rounded-full bg-[#2f8ecd]`)
- Tabular index (`01`–`08` in `tabular-nums`)
- Colored icon (standalone, no box)
- Bold title + subtle uppercase category tag + right arrow sliding in on active/hover.

## 2. Open 3-Column Architectural FAQ / Feature Strip
Use `grid grid-cols-1 md:grid-cols-3 divide-y md:divide-y-0 md:divide-x divide-slate-200/80 border-y border-slate-200/80` with `py-6 sm:py-8 md:px-8 first:md:pl-0 last:md:pr-0`. Pair standalone colored icons with `01`–`03` tabular indices instead of white boxed cards.

## 3. Watermarked Borderless Info Blocks
For contact/address blocks, omit white card boxes and small upper icon boxes. Instead place a large low-opacity icon silhouette (`w-36 h-36 opacity-[0.08]`) in `-bottom-5 -right-5 rotate-12 pointer-events-none` inside `relative overflow-hidden` containers.

## 4. Navigation & Footer Alignment
- **Navbar:** Transparent on hero, transitions to `bg-white/95 backdrop-blur-md` past `innerHeight - 100`. Desktop uses a centered dark pill (`bg-[#2d3748] backdrop-blur-xl rounded-full`).
- **Footer Link Flush Alignment:** Position hover `ChevronRight` icons with `hidden lg:block absolute -left-5` (no `gap-2` pushing resting text right) so links align flush-left with column headings.
- **Footer Email CTA:** Refined outlined button (`rounded-xl bg-white border border-slate-200/90`) with brand-colored `Mail` icon and `ArrowUpRight` hover cue instead of heavy dark pills.

## 5. Multi-Color Stat Cards
Differentiate stat cards with distinct semantic icon + border pairs (`blue-600`, `purple-600`, `cyan-600`, `emerald-600`, `amber-500`, `rose-500`) and animated `CounterNumber` (`expo ease-out` over `2.2s`).
