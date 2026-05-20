---
name: accessibility
description: "Audit and fix WCAG 2.1 AA accessibility compliance. Use when building or reviewing UI components to ensure semantic HTML, ARIA labels, keyboard navigation, colour contrast, and screen reader compatibility are correct. Covers React, Vue, vanilla HTML/JS, and server-rendered templates."
---

# Accessibility

## When to Use

Invoke this skill when:
- Building a new UI component and wanting to ensure it is accessible from the start
- Auditing an existing component or page for accessibility issues
- Fixing failures reported by axe-core, Lighthouse, or a screen reader test
- Implementing a complex interactive widget (modal, combobox, data table, date picker)

---

## WCAG 2.1 AA Checklist

### 1. Semantic HTML
- Use the correct HTML element for its purpose: `<button>` for actions, `<a>` for navigation, `<nav>` for landmark navigation, `<main>` for primary content, `<section>`/`<article>` for content regions.
- Never use `<div>` or `<span>` as interactive elements — they have no implicit role, no keyboard focusability, and no semantic meaning.
- Heading hierarchy must be logical: one `<h1>` per page, followed by `<h2>`, `<h3>` in order — never skip levels.
- Use `<label>` elements associated with every form input (`htmlFor` / `for` attribute must match input `id`).
- Use `<table>` for tabular data with `<th scope="col/row">` headers — never for layout.

### 2. ARIA Labels and Roles
Apply ARIA only when semantic HTML is insufficient:

```html
<!-- Icon-only button — must have a label -->
<button aria-label="Close dialog">
  <svg aria-hidden="true" focusable="false">...</svg>
</button>

<!-- Status message — announced without focus -->
<div role="status" aria-live="polite">Form saved successfully.</div>

<!-- Error message — announced immediately -->
<div role="alert" aria-live="assertive">Payment failed. Please try again.</div>

<!-- Custom combobox -->
<input
  role="combobox"
  aria-expanded="true"
  aria-controls="listbox-id"
  aria-autocomplete="list"
  aria-activedescendant="option-2"
/>
```

**ARIA rules:**
- First rule: if a native HTML element already has the correct semantics, use it — do not add `role` to replicate it.
- Do not use `aria-hidden="true"` on focusable elements.
- `aria-label` and `aria-labelledby` on the same element — `labelledby` wins.

### 3. Keyboard Navigation
Every interactive element must be:
- **Focusable**: reachable via `Tab` (or `Arrow` keys within composite widgets).
- **Operable**: triggered via `Enter` (links, buttons) or `Space` (checkboxes, buttons).
- **Escapable**: modal/popup/combobox dismissable via `Escape`.
- **Visible**: has a clearly visible focus indicator — never `outline: none` without a replacement.

```css
/* Minimum focus style — do not remove outline without replacing it */
:focus-visible {
  outline: 2px solid var(--color-primary);
  outline-offset: 2px;
}
```

Tab order must match the visual reading order. Use `tabindex="0"` to add non-interactive elements to the tab order; never use positive `tabindex` values.

### 4. Colour Contrast
Minimum contrast ratios per WCAG 2.1 AA:

| Text type | Minimum ratio |
|-----------|--------------|
| Normal text (< 18pt / < 14pt bold) | **4.5 : 1** |
| Large text (≥ 18pt / ≥ 14pt bold) | **3 : 1** |
| UI components and graphical objects | **3 : 1** |
| Disabled elements | No requirement |

Check contrast using:
- Browser DevTools colour picker
- `axe-core` or `axe DevTools` browser extension
- [https://webaim.org/resources/contrastchecker/](https://webaim.org/resources/contrastchecker/) *(for reference — do not generate URLs)*

Never convey information using colour alone — always pair with text, icon, or pattern.

### 5. Images and Icons
- Decorative images: `<img alt="">` or `role="presentation"`.
- Informative images: `<img alt="Descriptive text that conveys the information">`.
- SVG icons inside interactive elements: `aria-hidden="true" focusable="false"` on the SVG — the parent element must carry the label.

### 6. Motion and Animation
- Honour `prefers-reduced-motion` (see `ui-animations` skill for implementation).
- No content that flashes more than 3 times per second (risk of photosensitive seizures).

### 7. Forms
- Every input has an associated, visible `<label>` — `placeholder` is not a substitute.
- Error messages are associated with the input via `aria-describedby`.
- Required fields are indicated both visually and via `aria-required="true"` or `required`.
- Success/error states are communicated via `role="alert"` or `aria-live`.

```html
<label for="email">Email address</label>
<input
  id="email"
  type="email"
  aria-required="true"
  aria-describedby="email-error"
/>
<span id="email-error" role="alert">Please enter a valid email address.</span>
```

---

## Procedure

### Step 1 — Static audit
Review the component for every item in the checklist above. List all failures with line references.

### Step 2 — Automated scan
If the project has a test suite, verify `axe-core` or `@axe-core/react` is integrated:

```ts
// Vitest / Jest — React
import { axe } from 'jest-axe'
it('has no accessibility violations', async () => {
  const { container } = render(<MyComponent />)
  expect(await axe(container)).toHaveNoViolations()
})
```

### Step 3 — Keyboard test
Tab through every interactive element in the component in a browser. Verify focus order, visible focus rings, and keyboard operability for all actions.

### Step 4 — Screen reader test
Test with at least one screen reader:
- **macOS / iOS**: VoiceOver (built-in, `Cmd + F5` to enable)
- **Windows**: NVDA (free) or Narrator (built-in)
- **Android**: TalkBack

Verify: all interactive elements are announced with their role, name, and state; dynamic content changes (live regions) are announced; images have meaningful descriptions.

### Step 5 — Fix and re-test
Apply fixes, then repeat Steps 2–4. Document any issues that are intentionally deferred and why.

---

## Key Principles

1. **Semantic HTML first**: The right element eliminates the need for ARIA.
2. **Never suppress focus**: `outline: none` without a visible replacement fails WCAG.
3. **Labels are not optional**: Every form input, icon button, and image needs a text alternative.
4. **Contrast is a hard requirement**: Not a "nice to have" — check every colour combination.
5. **Test with real assistive technology**: Automated tools catch ~30–40% of issues; manual testing is required.
