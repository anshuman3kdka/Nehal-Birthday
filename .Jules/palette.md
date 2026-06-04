## 2023-10-27 - Navigational Interactions
**Learning:** Using inline styles for conditional rendering like `active` state overrides CSS hover styles, causing poor UX when interacting with nav links. Adding `aria-current` paired with a layoutId pill ensures clear state communication to screen readers.
**Action:** Replace inline styles with Tailwind utility classes for active states to allow `hover:` and `focus-visible:` variants to work correctly. Always pair visual active indicators with semantic `aria-current` attributes.
