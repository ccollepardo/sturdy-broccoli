# AI-ready UI kit: starter spec

Give this file to your AI agent before your first prompt. It shows the smallest useful chain in a tokenized UI kit:
**token → button → form field → small form on a page.**
Replace the example values with your own. Keep the structure.

## Rules for the agent

1. Use only the tokens in this file. Never write a raw hex color, pixel value or font size.
2. Use semantic tokens in components (`--button-primary-bg`). Never use primitives (`--blue-500`) directly.
3. Build from the lowest level up. A page uses templates, a template uses organisms, an organism uses molecules, a molecule uses atoms.
4. If something is missing, say so and propose a new token. Do not invent a value.
5. Deliver in small pieces and stop for human review. Always flag anything touching security or data.

## Level 0: tokens

Three tiers. Each tier only refers to the tier above it.

```css
/* 1. Primitives: raw values, named by what they are */
:root {
  --blue-500: #4f46e5;
  --blue-600: #4338ca;
  --gray-100: #f3f4f6;
  --gray-900: #111827;
  --space-1: 8px;   /* 8px base increment */
  --space-2: 16px;
  --space-3: 24px;
  --radius-md: 8px;
  --radius-pill: 9999px;
  --font-body: "Inter", sans-serif;
  --font-size-md: 16px;
}

/* 2. Semantic: named by what they are for */
:root {
  --color-action: var(--blue-500);
  --color-action-hover: var(--blue-600);
  --color-surface: var(--gray-100);
  --color-text: var(--gray-900);
  --space-gap: var(--space-2);
  --space-inset: var(--space-3);
}

/* 3. Component: named by the component that uses them */
:root {
  --button-primary-bg: var(--color-action);
  --button-primary-bg-hover: var(--color-action-hover);
  --button-primary-text: #ffffff;
  --button-radius: var(--radius-pill);
  --button-padding: var(--space-1) var(--space-3);
}
```

## Level 1: atom, the button

```css
.button-primary {
  background: var(--button-primary-bg);
  color: var(--button-primary-text);
  border-radius: var(--button-radius);
  padding: var(--button-padding);
  font: var(--font-size-md) var(--font-body);
}
.button-primary:hover    { background: var(--button-primary-bg-hover); }
.button-primary:focus    { outline: 2px solid var(--color-text); }
.button-primary:disabled { opacity: 0.5; }
```

States every atom needs: default, hover, focus, disabled, error.

## Level 2: molecule, the form field

A label, an input and helper text. Spacing comes from tokens.

```html
<div class="form-field">
  <label for="email">Email</label>
  <input id="email" type="email" />
  <small>We only use this to send your receipt.</small>
</div>
```

```css
.form-field { display: grid; gap: var(--space-1); }
.form-field input {
  background: var(--color-surface);
  border-radius: var(--radius-md);
  padding: var(--space-1) var(--space-2);
}
```

## Levels 3 to 5: a small form on a page

```html
<main class="page">
  <form class="form-card">
    <h1>Sign in</h1>
    <div class="form-field">…email…</div>
    <div class="form-field">…password…</div>
    <button class="button-primary">Continue</button>
  </form>
</main>
```

```css
.page      { background: var(--color-surface); padding: var(--space-inset); }
.form-card { display: grid; gap: var(--space-gap); }
```

## Check before you ship

- [ ] No raw hex, pixel or font values outside the token block
- [ ] Components use component or semantic tokens, never primitives
- [ ] Every atom has all its states
- [ ] Spacing uses the 8px scale
- [ ] A human reviewed anything touching security or data

## Make it yours

- Rename tokens to match your domain. Keep one meaning per name.
- Add domain-specific tokens per team on top of the shared core. That is how a central kit becomes a federated one.
- Version this file with your code, and have every team pull the latest version.
