---
name: noctfinance-design-system
description: Apply NoctFinance's visual language and interaction patterns when designing or implementing its product interfaces.
---

# NoctFinance Design System

Use this skill when creating or changing NoctFinance interfaces, including product dashboards, account views, forms, and marketing pages. It carries the visual language of the NoctFinance homepage into new product contexts; it is not a request to reproduce the homepage layout or copy.

## Principles

- Treat the documented tokens and patterns as the design source of truth. If the NoctFinance source repository is available, check its current CSS and components before making a change.
- Preserve the graphite near-black base, restrained cyan-to-lime accent, Space Grotesk / JetBrains Mono pairing, and smoked-glass material. Do not introduce a new brand color, font, texture, or animation language.
- For a NoctFinance dashboard or other branded product, carry the homepage's visual shell across: use the same background and ambient treatment, the same nav geometry with the wordmark in the same left position, and the same button variants. Change navigation labels/routes and screen content to fit the product; do not copy the marketing page's content or section layout.
- Translate the rules into the target project's framework and existing component conventions. Prefer shared tokens and reusable components over one-off styling.
- Adapt composition to the task. A dashboard should use the same branded shell and component styling, but should not inherit the homepage's hero, section order, or marketing copy unless requested.
- Keep any product's content, behavior, information architecture, and data density appropriate to that product. Do not copy homepage text or invent NoctFinance claims.
- Follow explicit user direction when it intentionally differs from this system, and call out meaningful trade-offs.

## Workflow

1. Identify the target screen, framework, existing design tokens, and any established interaction patterns.
2. Read the relevant references below. Map the tokens to the target stack instead of duplicating raw values throughout components.
3. Compose the screen from clear hierarchy, restrained surfaces, and appropriate controls. Reuse an existing component when available.
4. Implement responsive layouts, keyboard/focus states, and reduced-motion behavior alongside the default state.
5. Verify the requested screen at desktop and narrow phone widths; check for horizontal overflow, clipped content, and inaccessible controls.
6. Report which design patterns were applied and note any intentional departures.

## References

- [Color, typography, spacing, and layout tokens](references/tokens-and-layout.md)
- [Component and surface patterns](references/components-and-patterns.md)
- [Motion and accessibility](references/motion-and-accessibility.md)
- [Responsive behavior](references/responsive-patterns.md)

The values are extracted from the NoctFinance homepage source. In the source repository, the primary references are `app/globals.css`, `app/layout.tsx`, `app/interactions.tsx`, and the corresponding components under `app/`. If those files have changed, prefer the current source over stale copied values.

## Sharing this skill

Share the complete `noctfinance-design-system/` folder so `SKILL.md`, `assets/`, and `references/` stay together. For automatic discovery, place the folder in the target agent's supported skills directory. If an agent does not support skill discovery, provide it the `SKILL.md` and the referenced files as working context.
