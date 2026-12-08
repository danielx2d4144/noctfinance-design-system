# NoctFinance Design System

A portable design skill for building NoctFinance product interfaces. It helps coding agents carry the visual language of the NoctFinance homepage into dashboards and other applications while adapting navigation labels, routes, content, and screen composition to the product being built.

The package is framework-agnostic. It describes the design system and provides the local NoctFinance wordmark; it does not contain application components or require a specific frontend stack.

## What this provides

- The homepage's current color palette, typography, spacing, and container rules.
- The visual shell: background and ambient treatment, navigation geometry and wordmark placement, and button styling.
- Glass, card, form, social button, footer, and cookie-consent patterns.
- Motion, responsive behavior, reduced-motion handling, and accessibility requirements.
- A local copy of the NoctFinance wordmark at `assets/noctfinance-wordmark.png`.

The skill is guidance, not a mandate to reproduce the homepage. For a dashboard, keep the same branded shell and component styling while designing dashboard-specific information architecture, content, and interactions. Replace marketing navigation labels and routes with the dashboard's actual destinations.

## Package contents

```text
noctfinance-design-system/
├── SKILL.md
├── README.md
├── assets/
│   └── noctfinance-wordmark.png
└── references/
    ├── components-and-patterns.md
    ├── motion-and-accessibility.md
    ├── responsive-patterns.md
    └── tokens-and-layout.md
```

Keep the complete directory together. `SKILL.md` links to the reference files, and the logo asset is included so an agent can use it even when the website repository is not available.

## Use with an AI coding agent

### 1. Clone the skill

Clone this repository into the target application repository, using the skills directory recognized by your agent. For example:

```powershell
git clone https://github.com/<owner>/<repository>.git .agents\skills\noctfinance-design-system
```

The exact discovery directory depends on the agent and its version. Check that agent's current documentation for its supported project-level or user-level skills path. If it expects a different directory, clone or copy the folder there instead. Do not clone the skill over the target application's root.

If the agent supports user-level skills and you want to use this design system across multiple projects, install the folder in its user-level skills directory instead of repeating the project-level installation.

### 2. Make the wordmark available to the app

The skill includes the exact wordmark at:

```text
assets/noctfinance-wordmark.png
```

If the target application does not already contain the wordmark, copy it into that app's public/static assets. For a conventional Next.js application:

```powershell
New-Item -ItemType Directory -Force public
Copy-Item .agents\skills\noctfinance-design-system\assets\noctfinance-wordmark.png public\noctfinance-wordmark.png
```

Adjust the source path if the skill was installed into another supported skills directory. Render the image at its original aspect ratio; do not stretch, recolor, or add a background. In the homepage, the asset is 434 by 80 pixels and is rendered at 22px high in desktop navigation, 19px on phones, and 26px in the footer.

### 3. Ask the agent to use the skill

Once installed, start a new agent session if required by that tool, then make the skill explicit in the task prompt. For example:

> Use the NoctFinance Design System skill in `.agents\skills\noctfinance-design-system\SKILL.md` to build the dashboard. Keep the homepage's background, logo placement, nav shape and behavior, and button styling consistent. Replace marketing navigation labels and routes with dashboard destinations. Do not copy the homepage content or section layout. Read the relevant references and verify desktop, phone, and reduced-motion behavior.

For agents that automatically discover installed skills, you can refer to it by its name: `noctfinance-design-system`. If the agent does not support skills, include `SKILL.md` and the relevant files from `references/` in its project instructions or task context.

## Portability notes

- The skill defines visual guidance; it does not provide production-ready navigation, form, or dashboard components.
- Implement the patterns using the target application's framework, routing, and component conventions.
- Reuse existing product functionality and accessibility behavior. Do not copy cookie-consent semantics into another application unless they apply there.
- If working in the NoctFinance website repository, inspect its current source before relying on copied token values; the live code is authoritative if it has changed.
- Preserve the brand palette and fonts. Product-specific data visualizations may need accessible semantic colors, but keep those additions limited to their functional meaning and consistent with the system.

## Source of the design rules

The design details were extracted from the NoctFinance homepage styles and components, principally `app/globals.css`, `app/layout.tsx`, `app/interactions.tsx`, and the corresponding UI components. The reference documents contain the current values and implementation notes.

## License and brand assets

The included wordmark is a NoctFinance brand asset, provided for use in NoctFinance interfaces. Keep its proportions and appearance intact. Before redistributing this package publicly or using the wordmark in a third-party product, confirm that the repository's license and brand permissions cover that use.
