---
name: performance
description: "Identify and resolve performance bottlenecks in web applications. Use when pages are slow to load, components render too often, bundles are too large, or network waterfalls are blocking content. Covers React rendering, lazy loading, memoisation, bundle analysis, image optimisation, and network/data fetching patterns."
---

# Performance

## When to Use

Invoke this skill when:
- A page or component feels slow and the cause is unknown
- React DevTools or a profiler shows excessive re-renders
- Lighthouse or Core Web Vitals scores are poor (LCP, CLS, INP/FID)
- Bundle size is too large and needs to be reduced
- Network tab shows a request waterfall that is blocking paint
- Implementing a feature that involves large lists, heavy computations, or real-time data

---

## Performance Categories and Fixes

### 1. React Rendering Optimisation

**Diagnose first**: Open React DevTools → Profiler tab → record an interaction → identify components that render without their props or state changing.

#### Unnecessary re-renders
```tsx
// Problem: Child re-renders on every parent render
const Child = ({ onPress }: { onPress: () => void }) => <button onClick={onPress}>Go</button>

// Fix: memoize the component and stabilise the callback reference
const Child = React.memo(({ onPress }: { onPress: () => void }) => (
  <button onClick={onPress}>Go</button>
))

const Parent = () => {
  const handlePress = useCallback(() => { /* ... */ }, []) // stable reference
  return <Child onPress={handlePress} />
}
```

#### Expensive computations in render
```tsx
// Problem: Runs on every render
const sorted = items.sort((a, b) => a.name.localeCompare(b.name))

// Fix: Memoize the result — only recomputes when `items` changes
const sorted = useMemo(() => [...items].sort((a, b) => a.name.localeCompare(b.name)), [items])
```

#### Rules for memoisation
- Use `useMemo` / `useCallback` only when the computation is genuinely expensive OR when the result is passed to a `React.memo` child.
- Do not memoize cheap computations — the overhead of the hook exceeds the saving.
- Prefer `useReducer` over multiple `useState` calls for related state to prevent staggered re-renders.

#### Context over-triggering
- Split large context objects — put frequently-changing values (e.g. auth user) in a separate context from rarely-changing config.
- Or use a state manager (Zustand, Jotai) that supports granular subscriptions.

### 2. Virtualisation for Large Lists

Never render more than ~50–100 DOM nodes for a scrollable list:

```tsx
// TanStack Virtual (framework-agnostic, works with React)
import { useVirtualizer } from '@tanstack/react-virtual'

const rowVirtualizer = useVirtualizer({
  count: items.length,
  getScrollElement: () => parentRef.current,
  estimateSize: () => 48,
})

return (
  <div ref={parentRef} style={{ height: '400px', overflow: 'auto' }}>
    <div style={{ height: rowVirtualizer.getTotalSize() }}>
      {rowVirtualizer.getVirtualItems().map(item => (
        <div key={item.key} style={{ position: 'absolute', top: item.start }}>
          {items[item.index].name}
        </div>
      ))}
    </div>
  </div>
)
```

### 3. Code Splitting and Lazy Loading

#### Route-level splitting (React)
```tsx
import { lazy, Suspense } from 'react'

const Dashboard = lazy(() => import('./pages/Dashboard'))

<Suspense fallback={<PageSkeleton />}>
  <Dashboard />
</Suspense>
```

#### Component-level splitting
Lazy-load heavy components (rich text editors, chart libraries, map components) that are not needed on initial paint:
```tsx
const RichEditor = lazy(() => import('./components/RichEditor'))
```

#### Dynamic imports (vanilla JS / non-React)
```ts
const { Chart } = await import('chart.js')
```

### 4. Bundle Size

**Diagnose**: Run `npx vite-bundle-visualizer` (Vite) or `npx webpack-bundle-analyzer` (webpack) to identify large modules.

Checklist:
- [ ] Replace `import _ from 'lodash'` with `import debounce from 'lodash/debounce'` (tree-shaking)
- [ ] Remove unused dependencies from `package.json`
- [ ] Use `date-fns` instead of `moment.js` (moment is 67 kB gzipped vs 13 kB)
- [ ] Ensure barrel files (`index.ts` that re-export everything) do not block tree-shaking — use named imports
- [ ] Move large, rarely-used libraries behind dynamic imports

Target: < 200 kB gzipped for the initial JS bundle (adjust for app type).

### 5. Image Optimisation

- Use modern formats: **WebP** or **AVIF** for photos; **SVG** for icons and illustrations.
- Always specify `width` and `height` on `<img>` elements to prevent Cumulative Layout Shift (CLS).
- Use `loading="lazy"` for below-the-fold images.
- Serve responsive images with `srcset` and `sizes`.
- In Next.js: always use `<Image>` from `next/image` — it handles all of the above automatically.

```html
<img
  src="hero.webp"
  alt="Dashboard overview"
  width="1200"
  height="630"
  loading="eager"
  fetchpriority="high"
/>
```

### 6. Network and Data Fetching

**Identify waterfall requests**: Open the Network tab in DevTools, sort by Start Time, look for requests that cannot start until a previous one completes.

Fixes:
- **Parallelise independent requests**: `Promise.all([fetchUser(), fetchConfig()])` instead of sequential awaits.
- **Prefetch on hover / route change**: Use TanStack Query's `prefetchQuery` or Next.js `router.prefetch`.
- **Cache aggressively**: Set appropriate `Cache-Control` headers; use HTTP ETags for conditional requests.
- **Avoid request waterfalls in components**: Move data fetching up the component tree (server components, loaders, or parent components) so child components receive data as props.
- **Pagination over full-list fetches**: Never fetch an unbounded list — use cursor-based or offset pagination.

### 7. Core Web Vitals

| Metric | Target | Primary causes |
|--------|--------|---------------|
| **LCP** (Largest Contentful Paint) | < 2.5 s | Slow server, unoptimised hero image, render-blocking resources |
| **CLS** (Cumulative Layout Shift) | < 0.1 | Missing image dimensions, dynamically injected content above the fold |
| **INP** (Interaction to Next Paint) | < 200 ms | Long tasks on the main thread, heavy event handlers, synchronous layout |

---

## Procedure

### Step 1 — Measure before optimising
Never optimise based on assumptions. Collect a baseline:
1. Run Lighthouse in Chrome DevTools (incognito, throttled to "Mobile" preset).
2. Open React DevTools Profiler and record the slow interaction.
3. Check the Network tab for large transfers or waterfall patterns.

### Step 2 — Identify the biggest impact item
Fix in order: rendering issues > bundle size > network waterfalls > micro-optimisations.

### Step 3 — Apply fixes (one at a time)
Apply one fix, measure again, confirm improvement before moving to the next. Do not batch multiple changes — you need to know which fix helped.

### Step 4 — Verify no regression
Run the existing test suite. Check that the optimisation did not break correctness (memoisation bugs, lazy-loading race conditions, etc.).

---

## Key Principles

1. **Measure first**: Optimise only what is provably slow. Premature optimisation is the root of all evil.
2. **Critical path first**: Focus on what blocks the user from seeing or interacting with content.
3. **Memoisation is not free**: Every `useMemo`/`useCallback` adds overhead — only use when the benefit is clear.
4. **Virtualise, don't paginate**: For in-memory large lists, virtual scrolling beats hiding rows.
5. **Bundles compound**: Every dependency you add ships to every user — audit before adding.
