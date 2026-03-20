# Visual Rules

Seed rules. Start small and evolve.

## Alignment
- Labels and content areas should share a clean left edge.
- Icons should not create fake misalignment.
- Wrapper elements should not shift visual baselines without reason.

## Spacing
- Prefer a stable spacing rhythm over ad-hoc values.
- Remove extra separators before adding more structure.
- Empty visual weight is still visual weight; treat whitespace as part of layout.

## Hierarchy
- Secondary actions should not visually overpower primary information.
- Pure display actions should be visually weaker than edit/confirm actions.
- Hover emphasis should not distort the information hierarchy.

## Consistency
- Fixes should be checked against similar components.
- Do not patch one local issue by introducing a new style dialect.

## Debugging
- Do not trust screenshots alone.
- Confirm via DOM + computed style + bounding rect.
- Find the real component entry point before editing code.
