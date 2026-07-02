## 2024-07-02 - [Fix memory leak in requestAnimationFrame]
**Learning:** When initializing continuous loops like `requestAnimationFrame` for smooth scrolling (e.g., Lenis) inside a React `useEffect`, the loop must be explicitly canceled using `cancelAnimationFrame` in the cleanup function. Otherwise, the loop continues running even after the component unmounts, leading to CPU overuse and memory leaks.
**Action:** Always store the ID returned by `requestAnimationFrame` and call `cancelAnimationFrame(id)` in the `useEffect` cleanup function when working with continuous animation loops.
