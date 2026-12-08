# Responsive Patterns

The source site's main responsive breakpoints are `900px`, `767px`, `720px`, and `560px`; small hero-height adjustments also use `500px` width with short viewport heights. Use the same breakpoints when recreating the source layout. When translating to another framework, map these values to its existing breakpoint system instead of adding near-duplicate breakpoints.

## Layout adaptation

- At `900px` and below, multi-column split content collapses to one column, the four-item stats row becomes two columns, and the blog card grid becomes two columns.
- At `767px` and below, the nav link row becomes the mobile menu; the footer becomes brand → accordions → visible socials → stacked bottom line; the blog grid becomes one column.
- The homepage's three protocol cards use a horizontally swipeable, snap-aligned row on phones with a partial next-card preview. Do not apply this pattern to every card list automatically; use it when the content benefits from comparison without taking excessive vertical space.
- The partner rows extend full-bleed inside a clipped section, retain their edge fade and readable logo height, and continue moving on touch devices. The section—not the page—clips the marquee overflow.
- At `560px` and below, the waitlist field and button stack at full width and the FAQ list uses the available width.
- At `720px` and below, the loan-scene diagram drops its desktop height cap so labels remain legible.

## Mobile checks

- Validate at `390px` and `360px` viewport widths, or the nearest equivalents supported by the target tool.
- Confirm there is no page-level horizontal scroll; clip intentional marquees at their section boundary.
- Let headings and body copy wrap naturally. Do not force desktop line lengths or shrink type to preserve them.
- Maintain readable spacing, contrast, and touch targets. Stack controls when needed; avoid making an entire screen feel cramped.
- Check the footer accordions both collapsed and expanded, menu operation, form focus/error/success states, and reduced motion.
