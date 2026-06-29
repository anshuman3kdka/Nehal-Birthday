## 2024-06-29 - Accessible Utility Controls
**Learning:** Utility controls, such as floating mobile scroll buttons, must include explicit hover states and visible focus indicators. Relying solely on `active:scale-95` and `transition-transform` neglects users navigating via keyboard and those relying on pointer hover feedback.
**Action:** When implementing floating action buttons or utility controls, always verify they contain `hover:bg-*` for pointer feedback and `focus-visible:ring-*` for clear keyboard navigation states, coupled with `transition-all` to ensure smooth visual changes.
