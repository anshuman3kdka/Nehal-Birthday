## 2024-05-18 - Prevent Memory Leaks in Continuous Animation Loops
**Learning:** When using libraries like Lenis that rely on `requestAnimationFrame` for continuous update loops, initializing them inside a React `useEffect` without capturing the animation frame ID causes memory leaks. The loop will continue running even after the component unmounts.
**Action:** Always store the ID returned by `requestAnimationFrame` and explicitly call `cancelAnimationFrame(id)` in the `useEffect` cleanup function.
