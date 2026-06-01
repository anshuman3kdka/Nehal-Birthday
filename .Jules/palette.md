## 2024-05-24 - [Add Accessibility to Navigation]
**Learning:** Animated interactive elements using framer-motion like layoutId pill links should always be paired with standard HTML accessibility attributes (like `aria-current="page"`) and ensure they have visible focus states for keyboard users (e.g. `focus-visible:ring-2`). Doing this makes it easy for all users to use these cool custom elements.
**Action:** Always add `aria-current="page"` and `focus-visible` classes to animated navigation links.
