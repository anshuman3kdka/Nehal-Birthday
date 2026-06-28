## 2024-06-28 - Framer Motion CSS Transform Overrides and Layout Thrashing

**Learning:** When continuously updating layout properties (like `top` and `left`) using Framer Motion (e.g., custom cursors), it triggers CPU-bound layout thrashing which is bad for performance. Changing these to `x` and `y` uses GPU-accelerated CSS transforms instead. However, Framer Motion automatically overrides any existing inline `transform` property on the element. As a result, CSS rules like `transform: translate(-50%, -50%)` used for centering will break.

**Action:** Use negative margins (e.g., `margin-left` and `margin-top`) for element centering offsets instead of `transform: translate()` whenever those elements are animated using Framer Motion's `x` and `y` layout properties.

## 2024-06-28 - requestAnimationFrame Memory Leaks with Lenis

**Learning:** Setting up smooth scrolling with Lenis inside a React `useEffect` involves an endless `requestAnimationFrame` loop. If the animation frame ID is not explicitly canceled when the component unmounts, the loop continues running in the background, creating a memory leak and compounding performance hits.

**Action:** Always store the return value of `requestAnimationFrame` when initializing continuous loops in a `useEffect`, and strictly call `cancelAnimationFrame` with that ID in the cleanup function.
