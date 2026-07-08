## 2026-07-08 - Tactile Feedback for Utility and Navigation Elements
**Learning:** Floating action buttons (like mobile scroll controls) and custom navigation pills lacked clear tactile feedback (hover/focus states), making them feel unresponsive on pointer devices and inaccessible via keyboard navigation.
**Action:** Always include explicit `hover:bg-*` (or `hover:text-*`) and visible focus indicators (e.g., `focus-visible:ring-*`) to interactive utility components, ensuring they meet accessibility standards while providing satisfying micro-interactions.
