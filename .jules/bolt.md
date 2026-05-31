## 2025-03-01 - GPU-Accelerated Cursor Animations
**Learning:** Animating `left` and `top` properties via Framer Motion forces continuous CPU-bound layout recalculations for every pointer move, causing performance degradation, especially on complex pages.
**Action:** Use Framer Motion's `x` and `y` properties instead, which translates to GPU-accelerated `transform: translate3d`. Since Framer Motion overrides inline CSS `transform` during `x`/`y` animations, use negative `margin-top` and `margin-left` in CSS for centering instead of `transform: translate(-50%, -50%)`.
