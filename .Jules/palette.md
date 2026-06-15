## 2026-06-15 - [Navigation Interaction Accessibility]
**Learning:** Using inline styles for active link states (e.g., `style={{ color: ... }}`) overrides standard CSS hover interactions and ignores keyboard focus styles. Also, animated interactive elements need explicit ARIA states (like `aria-current`) for screen readers to understand the visual changes.
**Action:** Replace dynamic inline styles with conditional Tailwind utility classes to handle both active states and interactive hover/focus states smoothly. Always pair animated layout elements with standard ARIA attributes.
