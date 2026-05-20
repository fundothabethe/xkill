---
name: theming
description: "Enforce consistent design tokens across a UI codebase: colours, typography scale, spacing, border radii, and shadows. Use when building a design system, adding dark mode, or auditing a UI for inconsistent hardcoded values. Covers CSS custom properties, Tailwind CSS theme config, CSS-in-JS (Emotion/Styled Components), and MUI/Chakra theme objects."
---

# Theming

## When to Use

Invoke this skill when:
- Setting up a design system or theming layer from scratch
- Auditing existing UI code for hardcoded values (hex colours, pixel sizes, etc.)
- Adding dark mode support to a project that does not have it
- Ensuring a new component uses existing design tokens rather than raw values

---

## Design Token Categories

Every theming system should define tokens for these categories:

| Category | Examples |
|----------|---------|
| **Colour** | `--color-primary`, `--color-surface`, `--color-text-muted`, `--color-error` |
| **Typography** | `--font-size-sm`, `--font-size-xl`, `--font-weight-semibold`, `--line-height-tight` |
| **Spacing** | `--space-1` (4px), `--space-2` (8px), `--space-4` (16px), `--space-8` (32px) |
| **Border radius** | `--radius-sm` (4px), `--radius-md` (8px), `--radius-full` (9999px) |
| **Shadows** | `--shadow-sm`, `--shadow-md`, `--shadow-lg` |
| **Z-index** | `--z-dropdown`, `--z-modal`, `--z-toast` |
| **Transition** | `--duration-fast` (150ms), `--duration-normal` (250ms), `--easing-out` (`ease-out`) |

---

## Procedure

### Step 1 — Discover the existing system
1. Check for `tailwind.config.*`, `theme.ts`, `tokens.css`, `_variables.scss`, or a `ThemeProvider` in the entry file.
2. If tokens already exist, **extend them** — do not create a parallel system.
3. If nothing exists, proceed to Step 2 to create one.

### Step 2 — Choose the theming approach

#### CSS Custom Properties (recommended for all stacks)
Define tokens in `:root` for light mode and inside `[data-theme="dark"]` or `@media (prefers-color-scheme: dark)` for dark mode:

```css
:root {
  --color-bg: #ffffff;
  --color-text: #111827;
  --color-primary: #2563eb;
  --color-primary-hover: #1d4ed8;
  --color-surface: #f9fafb;
  --color-border: #e5e7eb;

  --font-size-sm: 0.875rem;
  --font-size-base: 1rem;
  --font-size-lg: 1.125rem;
  --font-size-xl: 1.25rem;

  --space-1: 0.25rem;
  --space-2: 0.5rem;
  --space-4: 1rem;
  --space-8: 2rem;

  --radius-sm: 4px;
  --radius-md: 8px;
  --radius-lg: 12px;

  --shadow-sm: 0 1px 2px rgba(0, 0, 0, 0.05);
  --shadow-md: 0 4px 6px rgba(0, 0, 0, 0.07);
}

[data-theme="dark"],
@media (prefers-color-scheme: dark) {
  :root {
    --color-bg: #0f172a;
    --color-text: #f1f5f9;
    --color-primary: #3b82f6;
    --color-surface: #1e293b;
    --color-border: #334155;
  }
}
```

#### Tailwind CSS
Extend the theme in `tailwind.config.ts` — never hardcode arbitrary values in class names:

```ts
export default {
  darkMode: 'class', // or 'media'
  theme: {
    extend: {
      colors: {
        primary: { DEFAULT: '#2563eb', hover: '#1d4ed8' },
        surface: '#f9fafb',
      },
      fontFamily: {
        sans: ['Inter', 'system-ui', 'sans-serif'],
      },
      borderRadius: {
        DEFAULT: '8px',
        lg: '12px',
      },
    },
  },
}
```

#### CSS-in-JS (Emotion / Styled Components)
Export a typed theme object and provide it via `ThemeProvider`:

```ts
// theme.ts
export const lightTheme = {
  colors: { bg: '#ffffff', text: '#111827', primary: '#2563eb' },
  space: { 1: '0.25rem', 2: '0.5rem', 4: '1rem' },
  radii: { sm: '4px', md: '8px' },
} as const

export type Theme = typeof lightTheme
export const darkTheme: Theme = { ...lightTheme, colors: { bg: '#0f172a', text: '#f1f5f9', primary: '#3b82f6' } }
```

#### MUI / Chakra UI / shadcn/ui
Use the framework's `createTheme` / `extendTheme` / CSS variable convention — always override at the theme level, never inline:

```ts
// MUI
import { createTheme } from '@mui/material'
const theme = createTheme({ palette: { primary: { main: '#2563eb' } } })
```

### Step 3 — Audit for hardcoded values
Search the codebase for raw values that should be tokens:

- Hex colours: `/['"](#[0-9a-fA-F]{3,8})['"]/`
- RGB/HSL values: `/rgb\(|hsl\(/`
- Arbitrary pixel sizes not from a scale: `/\b(13|17|23|27|31)px\b/`
- Hardcoded font sizes in components

Replace every match with the appropriate token reference.

### Step 4 — Enforce dark mode
1. Ensure every colour token has a dark-mode counterpart.
2. Verify interactive states (hover, focus, active) are visible in both modes.
3. Check colour contrast ratios meet WCAG 2.1 AA (4.5:1 for normal text, 3:1 for large text).
4. Test with the OS dark mode toggle and, if applicable, a manual theme switcher.

### Step 5 — Document the token set
Add a brief comment block at the top of the token file listing categories and their purpose. If a Storybook exists, add a `Colors` and `Typography` story that renders all tokens.

---

## Key Principles

1. **Tokens, not raw values**: No raw hex, pixel size, or font-weight number should appear in component code.
2. **Semantic naming**: Name tokens by role (`--color-text-muted`), not by value (`--color-gray-400`).
3. **Dark mode by default**: Always define a dark variant when creating a new colour token.
4. **Single source of truth**: One token file or theme object — never split across multiple files without a clear hierarchy.
5. **Extend, don't fork**: If a design system already exists, add to it; do not create a parallel system.
