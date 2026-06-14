## 2024-05-15 - Memory Leak in Lenis initialization
**Learning:** Found a memory leak pattern in App.jsx. Lenis smooth scrolling requestAnimationFrame loop does not clean up the requestAnimationFrame ID when the component unmounts. This codebase specific performance convention is explicitly detailed in memory.
**Action:** Always store the animation frame ID returned by requestAnimationFrame when initiating continuous loops like Lenis `raf`, and call `cancelAnimationFrame` in the `useEffect` cleanup function.
