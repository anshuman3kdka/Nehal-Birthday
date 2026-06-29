## 2025-02-23 - React Strict Mode & requestAnimationFrame

**Learning:** When starting continuous `requestAnimationFrame` loops inside `useEffect` (like for `Lenis` smooth scrolling), failing to clean them up with `cancelAnimationFrame` leads to massive performance degradation in development mode and subtle memory leaks in production. This is especially severe in React 18+ Strict Mode, where components mount, unmount, and remount, spawning multiple concurrent non-terminating animation loops.

**Action:** Always capture the `frameId` returned by `requestAnimationFrame` when inside a `useEffect`, and strictly call `cancelAnimationFrame(frameId)` in the cleanup function before destroying the associated instance.