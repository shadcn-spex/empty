# EMPTY: Empty — Acceptance Tests

## Intent

This file specifies acceptance tests for the `Empty` package as Given-When-Then scenarios mapped to GEARS (Given → Where/While, When → When, Then → shall).
Each item verifies the cited items in [`../user/empty.md`](../user/empty.md) and [`../dev/empty.md`](../dev/empty.md).

## Rendering and slots

### EMPTY-10

Verifies: [EMPTY-1](../user/empty.md#empty-1), [EMPTY-5](../dev/empty.md#empty-5)

Where a page mounts an `Empty` wrapping an `EmptyHeader` (which wraps an `EmptyMedia`, an `EmptyTitle`, and an `EmptyDescription`) followed by an `EmptyContent`:

- The DOM shall contain exactly one `div` per part carrying, respectively, `data-slot="empty"`, `data-slot="empty-header"`, `data-slot="empty-icon"`, `data-slot="empty-title"`, `data-slot="empty-description"`, and `data-slot="empty-content"`.
- The element carrying `data-slot="empty"` shall have computed styles `display: flex`, `flex-direction: column`, `align-items: center`, `justify-content: center`, `text-align: center`, and `border-style: dashed`.

### EMPTY-11

Verifies: [EMPTY-2](../user/empty.md#empty-2), [EMPTY-7](../dev/empty.md#empty-7)

Where an `EmptyMedia` is mounted without a `variant` prop, the element carrying `data-slot="empty-icon"` shall carry `data-variant="default"` and the `bg-transparent` class, and shall carry neither the `size-10` nor the `bg-muted` class.

### EMPTY-12

Verifies: [EMPTY-2](../user/empty.md#empty-2), [EMPTY-7](../dev/empty.md#empty-7)

Where an `EmptyMedia` with `variant="icon"` wraps an SVG icon carrying no `size-*` class, the element carrying `data-slot="empty-icon"` shall carry `data-variant="icon"`, measure 40px × 40px, and have a computed background color equal to the resolved `--muted` token value, and the SVG shall measure 24px × 24px.

### EMPTY-13

Verifies: [EMPTY-3](../user/empty.md#empty-3), [EMPTY-6](../dev/empty.md#empty-6)

Where an `EmptyDescription` contains a direct child `<a href="#">Learn more</a>`:

- The anchor's computed `text-decoration-line` shall be `underline` and its computed `text-underline-offset` shall be `4px`.
- When the pointer hovers the anchor, the anchor's computed `color` shall equal the resolved `--primary` token value.

## Interaction and accessibility

### EMPTY-14

Verifies: [EMPTY-4](../user/empty.md#empty-4)

Where a page renders, in document order, a button `#before`, the full `Empty` composition of [EMPTY-10](#empty-10) whose `EmptyContent` additionally wraps a button `#action`, and a button `#after`:

- While focus is on `#before`, when the user presses `Tab`, focus shall land on `#action`; when the user presses `Tab` again, focus shall land on `#after`; no `div` rendered by the parts shall receive focus at any step.
- While focus is on `#after`, when the user presses `Shift+Tab`, focus shall land on `#action`; when the user presses `Shift+Tab` again, focus shall land on `#before`; no `div` rendered by the parts shall receive focus at any step.
- Every element rendered by the parts shall be a `div` carrying no `role`, no `aria-*`, and no `tabindex` attribute.
- When `Enter`, `Space`, or `ArrowDown` is dispatched to the element carrying `data-slot="empty"`, the parts' DOM attributes and the focus location shall remain unchanged.

### EMPTY-15

Verifies: [EMPTY-4](../user/empty.md#empty-4), [EMPTY-7](../dev/empty.md#empty-7)

Where an `EmptyMedia` (either variant) wraps an SVG icon, the SVG's computed `pointer-events` shall be `none`, and when the user clicks at the SVG's center, the click event's target shall be the element carrying `data-slot="empty-icon"` rather than the SVG.

## Implementation surface

### EMPTY-16

Verifies: [EMPTY-5](../dev/empty.md#empty-5), [EMPTY-6](../dev/empty.md#empty-6)

Where an `Empty` is mounted with `id="empty-state"`, `data-testid="empty"`, and `className="p-10"`, the element carrying `data-slot="empty"` shall carry `id="empty-state"` and `data-testid="empty"`, and its class list shall contain `p-10` and shall not contain `p-6`.

### EMPTY-17

Verifies: [EMPTY-9](../dev/empty.md#empty-9)

Where an `EmptyTitle` is mounted at the document root outside any other part, it shall render a `div` carrying `data-slot="empty-title"` and the classes `text-lg`, `font-medium`, and `tracking-tight`, identical to its rendering when nested inside an `EmptyHeader`.
