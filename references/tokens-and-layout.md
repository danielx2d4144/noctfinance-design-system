# Color, Typography, Spacing, and Layout

These are the current homepage design tokens. Keep their roles consistent when mapping them into another framework or token format.

## Color

| Role | Value |
| --- | --- |
| Base background `--bg` | `#050706` |
| Primary panel `--panel` | `#0c0f0d` |
| Secondary panel `--panel-2` | `#090b0a` |
| Main text `--txt` | `#e8ebe9` |
| Muted text `--txt-2` | `#a5aba8` |
| Quiet / label text `--txt-3` | `#69706c` |
| Accent cyan `--cyan` | `#22d3ee` |
| Accent lime `--lime` | `#a3e635` |
| Standard divider `--line` | `rgba(255, 255, 255, 0.08)` |
| Glass edge / specular `--g-edge`, `--g-spec` | `rgba(255, 255, 255, 0.1)` |

The page layers a subtle vertical background gradient over the base: `#020302` at 0%, `#030504` at 45%, `#040a07` at 78%, and `#050d09` at 100%. The brand gradient is `linear-gradient(90deg, #22d3ee, #a3e635)`; the primary button uses a 112-degree variant with `#5eead4` as its middle stop. Use the gradient as a deliberate accent, not as a general background fill.

Supporting state colors are limited: primary-button text is `#04121a`, selected text on cyan is `#06262b`, and form errors use `#f87171`. Keep error red semantic; it is not a brand accent. Selection uses cyan with dark text.

### Glass surface tokens

| Variant | Blur | Tint |
| --- | --- | --- |
| Clear | `12px` | `rgba(12, 15, 13, 0.42)` |
| Regular (default) | `22px` | `rgba(12, 15, 13, 0.62)` |
| Frosted | `32px` | `rgba(13, 17, 15, 0.78)` |

Default glass saturation is `120%`, brightness is `1`, and the standard radius is `14px`. Use an opaque `--panel` fallback when backdrop blur is unavailable. The nav is intentionally lighter: `10px` blur, `rgba(19, 19, 22, 0.3)` tint, `150%` saturation, and `0.5` brightness. On phones, regular/frosted blur is reduced to `14px` / `18px`. The mobile menu uses an almost-opaque `#0e0e11` surface so its content remains legible over the nav.

## Typography

- Sans: **Space Grotesk**, weights 400, 500, 600, and 700. Use it for headings, body copy, and primary controls.
- Mono: **JetBrains Mono**, weights 400, 500, and 600, normal and italic. Use it for compact labels, metadata, status text, and technical details.
- Body baseline: `16px`, line-height `1.6`.
- Main heading baseline: weight 700, tight line-height around `1.04–1.12`, and negative letter spacing. Homepage hero: `clamp(36px, 5.2vw, 68px)`; general `h1`: `clamp(40px, 6vw, 76px)`.
- Section headings: `clamp(30px, 3.8vw, 48px)`, line-height `1.1`.
- Intro text: muted, `clamp(17px, 1.7vw, 20px)` with line-height `1.55`; ordinary muted descriptions are commonly `14–16px`.
- Small uppercase labels: mono, about `11.5px`, muted, with `0.08em` letter spacing.

Keep hierarchy and contrast ahead of decorative type treatments. Do not use mono for long-form reading or sans as a substitute for technical labels.

## Spacing and geometry

- Centered page maximum: `1240px`.
- Page-edge spacing: `clamp(16px, 4vw, 28px)`.
- Standard section top spacing: `clamp(88px, 13vw, 168px)`.
- Hero top spacing: `clamp(40px, 8vh, 80px)`.
- Common card/grid gap: `20px`; standard card padding: about `32px 30px`.
- Standard glass radius: `14px`; nav radius: `20px`; button radius: `12px`.
- Use fluid `clamp()` spacing and type where the source does; avoid fixed desktop dimensions that force overflow on smaller screens.
- Reading-focused content is narrower than the page container (for example, long-form article content uses a `760px` maximum).

The homepage uses centered section containers with generous vertical separation. Carry over the container and spacing rhythm, but choose alignment and density for the new screen rather than centering every dashboard panel.
