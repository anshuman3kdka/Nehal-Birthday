## 2025-07-01 - Prevent Memory Leaks in Smooth Scrolling Setup
**Learning:** Initializing continuous loops like `requestAnimationFrame` for smooth scrolling (e.g., Lenis) inside a React `useEffect` without proper cleanup leads to memory leaks and background processing when the component unmounts.
**Action:** Always store the animation frame ID and call `cancelAnimationFrame(id)` in the `useEffect` cleanup function alongside other destroy methods (like `lenis.destroy()`).
