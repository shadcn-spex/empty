# EMPTY: Empty — User-Visible Behavior

## Intent

This package pins the user-visible behavioral contract of the `Empty` component family from shadcn/ui [[1]]: `Empty`, `EmptyHeader`, `EmptyMedia`, `EmptyTitle`, `EmptyDescription`, and `EmptyContent`.
The upstream source is the shadcn/ui registry item [[2]], distributed under the MIT License (Copyright (c) 2023 shadcn).
The parts compose a non-interactive empty-state placeholder (no data, no results, nothing configured yet); they render static styled containers and hold no state of their own.

## Rendering

### EMPTY-1

When an `Empty` composition renders, each part shall display as the block described below, with the root stacking its children as a vertically and horizontally centered column of center-aligned text:

| Part | Visual outcome |
| ---- | -------------- |
| `Empty` | Root container: centered flex column with dashed border style, rounded corners, 24px gap between children, and 24px padding (48px at the `md` breakpoint and up). |
| `EmptyHeader` | Centered column capped at 24rem width with an 8px gap between children. |
| `EmptyMedia` | Leading visual (icon, avatar, or image) centered with an 8px bottom margin; variants per [EMPTY-2](#empty-2). |
| `EmptyTitle` | Title line in 18px medium-weight text with tight letter spacing. |
| `EmptyDescription` | Supporting line in small, relaxed-leading text in the muted foreground color. |
| `EmptyContent` | Action area: centered column at full width capped at 24rem, 16px gap between children, small text. |

### EMPTY-2

Where `EmptyMedia` receives a `variant` prop, the media part shall display the matching visual variant below and shall expose the resolved variant in its `data-variant` attribute:

| Variant | `data-variant` | Visual outcome |
| ------- | -------------- | -------------- |
| `default` (also when the prop is omitted) | `default` | Transparent background; content rendered at its natural size. |
| `icon` | `icon` | Fixed 40px × 40px tile with rounded corners, the muted background color, and the foreground text color; a nested SVG without an explicit `size-*` class shall render at 24px × 24px. |

### EMPTY-3

Where an `EmptyDescription` contains a direct anchor (`<a>`) child, the anchor shall display underlined with a 4px underline offset.

While the pointer hovers such an anchor, the anchor shall display in the primary theme color.

## Interaction and accessibility

### EMPTY-4

The `Empty` parts shall render only generic `div` elements with no ARIA `role`, no `aria-*` attributes, no accessible name, and no `tabindex` attribute of their own.

The parts shall define no keyboard interactions; the complete keyboard behavior is:

| Key | Outcome |
| --- | ------- |
| `Tab` / `Shift+Tab` | Focus shall skip every element rendered by the parts themselves; focusable consumer children (e.g., buttons inside `EmptyContent`) shall receive focus in normal document order. |
| Any other key | The parts shall produce no change in DOM state, attributes, or focus location. |

Where an SVG element is nested anywhere inside `EmptyMedia`, the SVG shall receive no pointer events (clicks at its location shall target the surrounding media element).

## References

[1]: https://ui.shadcn.com/docs/components/radix/empty "shadcn/ui — Empty"
[2]: https://ui.shadcn.com/r/styles/new-york-v4/empty.json "shadcn/ui registry item: empty (new-york-v4)"
