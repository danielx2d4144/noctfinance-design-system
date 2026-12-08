# Component and Surface Patterns

## Smoked glass

Use the shared glass treatment for floating navigation, cards, and compact controls where a layered surface is useful:

- Near-black fallback surface, thin light border, and rounded corners.
- When supported, a dark translucent tint with backdrop blur; never a bright or milky white glass effect.
- A faint top-lit hairline, restrained inset sheen, and soft dark elevation shadow.
- Keep blur and specular overlays behind content and non-interactive. Do not place a glass surface inside another backdrop-filter surface unless the nesting has been checked; nested backdrop roots can flatten the inner surface.

Use clear and frosted variants sparingly. A screen made entirely of glass loses hierarchy; use the base background and spacing to separate groups too.

## Ambient background and brand assets

- Carry the same near-black gradient and low-contrast atmosphere into NoctFinance product dashboards and other branded surfaces: two sparse star layers drift slowly behind content, with soft blurred green/white glows and a low teal-to-lime horizon glow. Keep the treatment subtle enough for dense data and disable its animation for reduced motion.
- The pointer spotlight is a faint radial green wash, not a cursor trail or foreground effect. It can be omitted from touch-only or performance-constrained surfaces, but do not drop the shared page background from a dashboard merely because it is not the homepage.
- The source glow colors are `rgba(225, 255, 232, 0.08)` / `rgba(120, 220, 150, 0.03)` for the upper-right glow, `rgba(16, 90, 52, 0.09)` for the deep-green body, and `rgba(20, 184, 140, 0.11)` → `rgba(52, 211, 120, 0.09)` → `rgba(163, 230, 53, 0.11)` for the horizon. The pointer wash uses `rgba(163, 230, 53, 0.04)` and `rgba(52, 211, 120, 0.018)`. Keep their opacity low.
- The portable skill includes the exact wordmark at [`../assets/noctfinance-wordmark.png`](../assets/noctfinance-wordmark.png), copied from `public/noctfinance-wordmark.png` (434 × 80). If the target project has no local copy, copy this asset into its public assets and render it at intrinsic aspect ratio; the homepage uses `22px` height in desktop navigation, `19px` on phones, and `26px` in the footer. The nav link supplies the accessible brand name, so the image itself uses empty alt text.
- Use local partner-logo assets from `public/partners/` when available. Preserve aspect ratio and transparent backgrounds; do not hotlink, recolor, stretch, or add a background. Give meaningful logos company-name alt text.

## Navigation

- Keep the wordmark at the far left in the same position as the homepage, followed by the navigation links and the right-side primary action. Desktop navigation is the same sticky, detached glass pill near the top (`12px` offset), aligned to the shared page container; use a `20px` radius and `13px 14px 13px 24px` padding.
- Links use mono typography, `12.5px` size and `26px` gaps, with muted text that brightens on hover. The primary action uses the same CTA family as other primary buttons.
- After a small scroll, add a stronger shadow rather than changing the nav's size or position.
- At `767px` and below, retain the wordmark and pill shape, hide the desktop link row and use the same `44px` square menu trigger with an anchored, near-opaque menu. Keep menu rows comfortably tappable (minimum `44px`) and preserve keyboard operation.
- For another NoctFinance product, keep this nav structure and styling but substitute the actual product routes, labels, and right-side action. Do not copy homepage navigation labels by default.

## Buttons and controls

- Main button: inline-flex, `48px` minimum height, `12px` radius, `15px` Space Grotesk at weight 600, with `24px` horizontal padding.
- Primary: `linear-gradient(112deg, #22d3ee 0%, #5eead4 46%, #a3e635 100%)`, `150% 100%` background size, dark `#04121a` text, a `0.55` white top inset, darker lower inset, and a soft cyan shadow (`0 12px 26px -10px rgba(34, 211, 238, 0.55)`). On hover, move the background to `100% 50%`, lift by `1px`, and shift the soft shadow toward lime. The active state presses by `1px` and `scale(0.985)`.
- Secondary: `rgba(255, 255, 255, 0.04)` fill, `1px solid rgba(255, 255, 255, 0.18)` border, and light text. Hover uses `0.08` white fill and `0.38` white border opacity.
- In the source app these are `.btn-gradient` and `.btn-outline`; recreate those exact treatments in another stack rather than choosing merely similar colors or shapes.
- Compact nav variant: `38px` high on desktop; preserve a `44px` touch target on mobile.
- Focus must be visible. The standard button focus outline is `2px` white with a `3px` offset; controls also use a cyan focus treatment where appropriate.
- Use arrows or other icons only when the component pattern calls for them; keep icons aligned to text and animate them subtly, not independently.

## Cards, panels, and labels

- Use the glass surface for cards that need elevation. Keep cards calm: thin border, rounded corners, and a small hover lift (`2px`) with a restrained cyan edge accent.
- Use a clear heading, short supporting copy, and optional structured details; avoid adding decorative sub-panels without a content reason.
- Technical or category labels use the muted mono label style. Do not use accent color for every label.
- Group a row of related cards as one responsive layout unit. Preserve the information hierarchy when switching from a desktop grid to a mobile arrangement.

## Forms

- Inputs share the control family: `48px` minimum height, `12px` radius, dark translucent fill, thin glass edge, and sans text.
- Focus brightens the fill slightly and uses a cyan border/ring. Error red (`#f87171`) is reserved for invalid/error state; pair it with explanatory text and accessible state attributes.
- Keep labels programmatically associated, errors announced, and submit state clear. On narrow screens, stack fields and buttons at full width rather than shrinking text or tap targets.

## Social buttons

- Reuse a `40px` square clear-glass button, `12px` radius, `17px` icon, and muted icon color that brightens on hover.
- Icon-only links need an accessible name; retain a visible keyboard focus outline.
- Keep button appearance consistent across locations. Change placement only when requested.

## Footer

- Desktop: brand block plus open link/social columns in the shared container; muted mono column headings; one divider-separated bottom line.
- Mobile: brand block first, then collapsed link accordions, then visible social controls, then a stacked bottom line. Accordion rows have a generous touch target, clear expanded state, and a restrained chevron/height transition.
- Adapt the number and names of columns to the product. Preserve this hierarchy and behavior without copying marketing copy.

## Cookie consent

- Present consent in a compact bottom-anchored smoked-glass panel, with explanatory text and clear accept/deny choices.
- Desktop uses a single horizontal row; mobile stacks the text and actions and keeps buttons at least `44px` high.
- The current source stores `accepted` or `denied` in local storage under `cookie-consent` and links to `/cookies`. Preserve that behavior when working in the source app. In another app, follow its actual consent requirements and data behavior; this visual skill does not define policy or consent semantics.
