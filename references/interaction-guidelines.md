# Interaction Guidelines

## Selection & Navigation
- **Explicit Click-to-Select:** For split spotlight + directory patterns (`IndustriesShowcase`), trigger selection strictly on `onClick` with `aria-pressed={isActive}`. Do not switch active panels on `onMouseEnter`, which makes clicking feel broken or accidental.
- **Flush Hover Affordances:** Use subtle color transitions (`hover:text-[#2f8ecd]`), sliding arrows (`translate-x`), or `group-hover:scale-110` on icons without shifting layout geometry.

## Tactile Physics & Pointer Rules
- On desktop (`!isMobile && !reducedMotion`), allow dragging, click-nudging (`Math.hypot(dx, dy) <= 6` to distinguish click from drag), and subtle cursor gravity bias.
- On mobile (`< 768px`), disable pointer drag to avoid fighting touch scrolling, and gate `DeviceOrientationEvent.requestPermission()` behind an unobtrusive opt-in pill if tilt is used.

## Mobile Scroll Hygiene
- **Floating Action Buttons (`FloatingContactIcons`):** Automatically fade out (`opacity-0 scale-90 pointer-events-none`) while scrolling on `< 768px`, restoring `300ms` after scroll stops. Desktop stays always visible.
- **Bottom Offer Tickers (`ScrollHideTicker`):** On `< 768px`, keep hidden whenever `scrollY > 100` (even during upscroll) so banners never cover mid-page reading.

## Form Interactions
- Pair tinted form containers (`bg-gradient-to-br from-blue-50/75 via-slate-50/85 to-indigo-50/65 border-blue-100/80`) with crisp `bg-white/90` inputs that highlight with `focus:bg-white focus:border-blue-500 focus:ring-4 focus:ring-blue-500/10`.
