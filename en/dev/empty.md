# EMPTY: Empty — Implementation Requirements

## Intent

This file specifies implementation requirements for the `Empty` component family so that an implementation is interchangeable with the reference source in [`reference/typescript/empty.tsx`](../../reference/typescript/empty.tsx).
The parts are plain styled `div` wrappers with no primitive dependency; only `EmptyMedia` carries a `cva` variant table.

## Exports and slots

### EMPTY-5

The module shall export exactly six components: `Empty`, `EmptyHeader`, `EmptyTitle`, `EmptyDescription`, `EmptyContent`, and `EmptyMedia`.

When a part renders, it shall render a single `div` element carrying the `data-slot` value listed below and shall spread the consumer-supplied props onto that element, except that `className` shall be merged into the `class` attribute per [EMPTY-6](#empty-6) and `EmptyMedia`'s `variant` prop shall be consumed per [EMPTY-7](#empty-7) rather than spread:

| Export | Rendered element | `data-slot` | Accepted props |
| ------ | ---------------- | ----------- | -------------- |
| `Empty` | `div` | `empty` | `React.ComponentProps<"div">` |
| `EmptyHeader` | `div` | `empty-header` | `React.ComponentProps<"div">` |
| `EmptyMedia` | `div` | `empty-icon` | `React.ComponentProps<"div"> & VariantProps<typeof emptyMediaVariants>` |
| `EmptyTitle` | `div` | `empty-title` | `React.ComponentProps<"div">` |
| `EmptyDescription` | `div` | `empty-description` | `React.ComponentProps<"p">` |
| `EmptyContent` | `div` | `empty-content` | `React.ComponentProps<"div">` |

Note two reference-source quirks that shall be preserved: `EmptyMedia`'s slot value is `empty-icon` (not `empty-media`), and `EmptyDescription` accepts `<p>` props but renders a `div`.

### EMPTY-6

When a part renders, its `class` attribute shall resolve to the base class string below merged with the consumer `className` via the `cn` helper (Tailwind-merge semantics), so that a conflicting consumer utility replaces the base utility:

| Part | Base classes |
| ---- | ------------ |
| `Empty` | `flex min-w-0 flex-1 flex-col items-center justify-center gap-6 rounded-lg border-dashed p-6 text-center text-balance md:p-12` |
| `EmptyHeader` | `flex max-w-sm flex-col items-center gap-2 text-center` |
| `EmptyMedia` | per the `cva` table in [EMPTY-7](#empty-7) |
| `EmptyTitle` | `text-lg font-medium tracking-tight` |
| `EmptyDescription` | `text-sm/relaxed text-muted-foreground [&>a]:underline [&>a]:underline-offset-4 [&>a:hover]:text-primary` |
| `EmptyContent` | `flex w-full max-w-sm min-w-0 flex-col items-center gap-4 text-sm text-balance` |

### EMPTY-7

When `EmptyMedia` renders, it shall compute its classes from a `cva` definition exactly matching the table below, shall default `variant` to `"default"`, and shall set `data-variant` to the resolved variant:

| `cva` slot | Value |
| ---------- | ----- |
| Base | `mb-2 flex shrink-0 items-center justify-center [&_svg]:pointer-events-none [&_svg]:shrink-0` |
| `variant: default` | `bg-transparent` |
| `variant: icon` | `flex size-10 shrink-0 items-center justify-center rounded-lg bg-muted text-foreground [&_svg:not([class*='size-'])]:size-6` |
| `defaultVariants` | `variant: "default"` |

The module shall not export the `emptyMediaVariants` definition.

## Dependencies, tokens, and composition constraints

### EMPTY-8

The implementation shall have exactly the following dependency and styling surface:

| Aspect | Value |
| ------ | ----- |
| npm imports | `cva` and `VariantProps` from `class-variance-authority`; `cn` from the project-local `@/lib/utils` |
| npm dependencies declared by the registry item | none |
| Registry dependencies | none (the registry item declares no `registryDependencies` field) |
| Semantic theme tokens consumed | `--muted` (via `bg-muted`), `--foreground` (via `text-foreground`), `--muted-foreground` (via `text-muted-foreground`), `--primary` (via `[&>a:hover]:text-primary`), `--radius` (via `rounded-lg`) |

### EMPTY-9

The parts shall render fixed `div` elements and shall provide no `asChild` or `render` prop for element substitution.

The parts shall enforce no required nesting: when a part renders outside its conventional parent, it shall render the same element, attributes, and classes as when nested.

The conventional composition is informative only: `Empty` wrapping an `EmptyHeader` (which wraps `EmptyMedia`, `EmptyTitle`, and `EmptyDescription`) followed by an `EmptyContent`.
