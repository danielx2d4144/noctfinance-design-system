# Motion and Accessibility

Motion is restrained and supports hierarchy; it must not make content harder to read, reach, or operate.

## Scroll reveals

- Begin hidden only after JavaScript successfully opts in; without JavaScript, content is visible.
- Use one reusable reveal mechanism: IntersectionObserver, a `15%` visibility threshold, and a once-only transition.
- Reveal with opacity `0 → 1` and `translateY(24px) → 0` over `0.6s` with `ease-out`.
- Animate meaningful groups (heading with intro, a card row, a diagram panel), not individual letters or every child element.
- Do not replay or hide a group after it has appeared. Use transform and opacity only; do not animate layout dimensions or position properties.
- Under `prefers-reduced-motion: reduce`, show everything immediately with no reveal transition.

## Existing motion patterns

- Hero text and actions reveal on load; the stat row follows with a subtle `120ms` delay.
- The privacy boundary diagram and loan scenes contain their own internal animation. Reveal their containing group; do not replace, retime, or apply the reveal to their animated internals.
- Partner marquees move linearly in opposite directions, with one loop taking about `36s` and `38s`. Pause only on hover-capable pointers. Keep them static when reduced motion is requested.
- The page background has slow ambient motion, and the cookie panel has a short entrance animation. Keep these low contrast and disable motion where the source does.
- The nav gains shadow on scroll; this is a state change, not a scroll-scrubbed animation.
- Existing hover feedback is small: brighten text/surface, shift a CTA gradient, or lift a card/button by a couple of pixels. Avoid parallax, scroll-linked transforms, pulsing, and large spring motion.

## Accessibility requirements

- Respect `prefers-reduced-motion` for both reveal and component animation. Do not leave opacity-zero content when scripts fail or motion is reduced.
- Keep focus visible and contrast adequate against dark surfaces. Do not make hover the only way to discover a control.
- Use semantic headings, buttons, links, forms, and disclosure controls. Give icon-only buttons accessible names and use `aria-expanded` / `aria-controls` for accordions.
- Preserve keyboard operation and meaningful focus order, especially in menus, mobile accordions, and dialogs.
- Keep touch targets around `44px` or larger; do not reduce type or controls just to fit a row.
- Use color for hierarchy and state without making it the only indicator of meaning.
