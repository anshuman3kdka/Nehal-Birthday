## 2024-06-21 - Animated Navigation Pills Need ARIA Current
**Learning:** When using Framer Motion layoutId for active state indicators (pills) on navigation links, the visual distinction is hidden from screen readers, and custom styled links often lack visible focus states.
**Action:** Always pair animated visual active states with `aria-current="page"` and explicit `focus-visible:ring-2` to ensure the interaction is perceivable to assistive tech and keyboard users.
