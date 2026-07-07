## 2025-07-07 - Dynamic Active States Override Hover
**Learning:** Using inline styles for dynamic active navigation states (like setting color when active) inadvertently overrides standard CSS hover interactions because of inline style specificity.
**Action:** Always prefer using Tailwind utility classes with arbitrary modifiers (e.g., `aria-[current=page]:text-[#f2d8c8]`) along with standard `aria-current="page"` to handle dynamic active states while preserving CSS specificity for interactive hover and focus states.
