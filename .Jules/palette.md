## 2024-05-20 - [Hover Styles and ARIA properties on Animated Components]
**Learning:** Using inline styles for active link colors in React prevents CSS hover states from functioning correctly. Additionally, Framer Motion animated components should always be paired with proper `aria-current` and `focus-visible` attributes.
**Action:** Use Tailwind classnames to style active components and ensure that interactive components, especially animated ones, are tested with `focus-visible` to maintain keyboard accessibility.
