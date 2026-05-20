---
name: ui-animations
description: "Apply smooth, purposeful UI animations. Use when building or enhancing UI components that need entrance animations, page transitions, hover effects, or micro-interactions. Covers Framer Motion (React), GSAP (vanilla JS / complex timelines), CSS transitions, and View Transitions API."
---

# UI Animations

## When to Use

Invoke this skill when:
- Building new UI components that should animate in/out or respond to interaction
- Adding page or route transitions to a web application
- Implementing micro-interactions (button feedback, loading states, notification toasts)
- Enhancing an existing component with motion that feels polished, not distracting

---

## Library Selection

Choose the animation library based on the current stack:

| Stack | Recommended library | Notes |
|-------|--------------------|----|
| React / Next.js | **Framer Motion** (`motion`) | Declarative, React-native, layout animations, gestures |
| Vue | **@vueuse/motion** or **AutoAnimate** | Composables-first, zero-config list animations |
| Vanilla JS / complex timelines | **GSAP** (GreenSock) | Industry-standard, ScrollTrigger, timeline control |
| CSS-only / simple transitions | **CSS transitions + `@keyframes`** | Zero bundle cost, prefer for opacity/transform-only moves |
| Multi-page / MPA navigation | **View Transitions API** | Native browser API, progressive enhancement |
| Svelte | **svelte/transition** built-ins | `fade`, `fly`, `slide`, `scale` — no extra dependency needed |

### Before adding a library
1. Check `package.json` — the project may already have one installed.
2. Prefer the library already present over introducing a new dependency.
3. Verify the library is actively maintained and has TypeScript types.

---

## Procedure

### Step 1 — Identify the animation type
Determine which category applies:
- **Entrance/exit**: element mounts or unmounts (fade-in, slide-up)
- **Layout**: element changes size or position (list reorder, expand/collapse)
- **Transition**: navigating between views or states
- **Micro-interaction**: response to user action (hover, focus, press, drag)
- **Ambient / continuous**: loaders, skeletons, shimmer effects

### Step 2 — Define the motion
- **Duration**: 150–300 ms for micro-interactions; 250–500 ms for entrances; 300–600 ms for page transitions.
- **Easing**: use `ease-out` for entrances (fast start, gentle stop), `ease-in` for exits, `ease-in-out` for layout shifts.
- **Properties to animate**: prefer `transform` and `opacity` only — they are GPU-composited and do not trigger layout reflow.
- **Avoid**: animating `width`, `height`, `top`, `left`, `margin`, `padding` directly — use `transform: scale()` and `translate()` instead.

### Step 3 — Implement

#### Framer Motion (React)
```tsx
import { motion, AnimatePresence } from 'framer-motion'

// Entrance animation
<motion.div
  initial={{ opacity: 0, y: 16 }}
  animate={{ opacity: 1, y: 0 }}
  exit={{ opacity: 0, y: -8 }}
  transition={{ duration: 0.25, ease: 'easeOut' }}
>
  {children}
</motion.div>

// Wrap conditional renders with AnimatePresence for exit animations
<AnimatePresence mode="wait">
  {isVisible && <motion.div key="panel" .../>}
</AnimatePresence>
```

#### GSAP (vanilla JS / complex timelines)
```ts
import { gsap } from 'gsap'

// Entrance on mount
gsap.from(elementRef, { opacity: 0, y: 20, duration: 0.3, ease: 'power2.out' })

// Staggered list
gsap.from('.list-item', { opacity: 0, y: 16, stagger: 0.06, duration: 0.3 })

// Cleanup on unmount (React useEffect)
return () => { gsap.killTweensOf(elementRef) }
```

#### CSS transitions (simple cases)
```css
.card {
  opacity: 0;
  transform: translateY(12px);
  transition: opacity 200ms ease-out, transform 200ms ease-out;
}
.card.visible {
  opacity: 1;
  transform: translateY(0);
}
```

### Step 4 — Respect user motion preferences
Always wrap significant motion in a `prefers-reduced-motion` check:

```css
@media (prefers-reduced-motion: reduce) {
  * { animation-duration: 0.01ms !important; transition-duration: 0.01ms !important; }
}
```

In Framer Motion:
```tsx
import { useReducedMotion } from 'framer-motion'
const reduced = useReducedMotion()
const variants = reduced ? {} : { initial: { opacity: 0, y: 16 }, animate: { opacity: 1, y: 0 } }
```

### Step 5 — Review
- Does the animation serve a purpose (direct attention, communicate state change, provide feedback)?
- Is it fast enough to feel responsive and not slow enough to feel sluggish?
- Does it degrade gracefully for users with `prefers-reduced-motion`?
- Is it consistent with other animations in the product (same easing, similar durations)?

---

## Key Principles

1. **Purpose over decoration**: Every animation must communicate something (state change, hierarchy, causality). Remove any animation that exists only for aesthetics.
2. **Subtlety wins**: 200 ms looks polished; 800 ms looks broken. When in doubt, go faster.
3. **GPU-only properties**: `opacity` and `transform` only — never animate layout properties.
4. **Accessibility first**: Always honour `prefers-reduced-motion`.
5. **Single library per project**: Do not mix Framer Motion and GSAP in the same project without a strong reason.
