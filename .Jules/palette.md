## 2024-06-24 - Accessible Animated Navigation
**Learning:** Animated interactive elements (like Framer Motion layoutId pills) look great for mouse/touch users but can leave keyboard users guessing without visible focus states. Furthermore, relying only on visual styling for active state hides this context from screen readers.
**Action:** Always pair animated interactive navigation links with standard HTML accessibility attributes (`aria-current="page"`) and ensure they have explicit, visible focus states (`focus-visible:ring-2`) so keyboard users have clear feedback.
