## 2023-10-27 - Focus Visible for Framer Motion LayoutId

**Learning:** When using Framer Motion's `layoutId` for pill animations on active links, standard focus indicators might be difficult to spot or get overridden. Animated links obscure standard state management. Furthermore, the active visual pill state isn't announced to screen readers.
**Action:** Pair Framer Motion `layoutId` pill animations with `aria-current="page"` for correct screen reader announcement, and enforce explicit `focus-visible:ring` utilities so keyboard navigation states are clear regardless of the pill's animation status.
