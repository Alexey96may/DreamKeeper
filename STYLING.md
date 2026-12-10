# Styling Guide for DreamKeeper

## Architecture & Load Order (Tailwind CSS v4)

Global stylesheets follow a strict cascade order so Tailwind utilities, resets, themes, and base rules do not conflict:

```css
@import 'tailwindcss';
@import './reset.css';

@import './fonts.css';
@import './themes.css';
@import './base.css';
```

- **Tailwind v4 `@theme`:** Semantic tokens (`--color-bg-*`, `--color-text-*`, `--color-accent*`, `--color-border-*`, status tokens, fonts, and radii) map directly to theme CSS variables.
- **Custom Utilities (`@utility`):** Reusable visual primitives (`dream-gradient`, `dream-card`, `dream-input`, `dream-btn`) use `color-mix()` and semantic tokens rather than hardcoded theme colors.

## Theme System (`[data-theme]`)

DreamKeeper supports multiple atmospheric themes driven by the `data-theme` attribute on the root element:

- `default` / `light`
- `astronomy`
- `hifi`
- `alchemy`
- `pagan`
- `nature`
- `astrology`
- `cinema`
- `cthulhu`
- `archive`
- `noir`
- `clinic`
- `temple`

### Semantic Token Contract

Every theme must define the full set of semantic tokens so components adapt automatically without theme-specific overrides:

- **Surfaces:** `--bg-primary`, `--bg-secondary`, `--bg-tertiary`, `--bg-elevated`
- **Typography:** `--text-primary`, `--text-secondary`, `--text-muted`, `--text-inverse`
- **Brand & Actions:** `--accent`, `--accent-hover`, `--accent-active`, `--accent-subtle`
- **Borders & Focus:** `--border-color`, `--border-subtle`, `--border-strong`, `--ring-color`
- **Semantic Statuses:** `--danger-*`, `--warning-*`, `--success-*`, `--info-*`, `--mystical-*`, `--muted-status-*`

### Third-Party Library Mapping

External libraries such as `v-calendar-3` inherit theme colors via `--vc-*` variables mapped to semantic tokens (`--vc-accent-*`, `--vc-gray-*`, `--vc-success-bg`, `--vc-info-bg`, `--vc-warning-bg`, `--vc-danger-bg`).

## Typography & Responsive Scale

- **Primary Font (`--font-sans`):** `'Inter'` with system sans-serif fallbacks.
- **Monospace Font (`--font-mono`):** `'JetBrains Mono'`, `'Fira Code'`, monospace.
- **Fluid Breakpoint Scale:** Base typography (`h1`–`h4`, `p`, `a`, `span`, `button`, `textarea`, `small`) scales across `640px` (`sm`), `768px` (`md`), `1024px` (`lg`), `1280px` (`xl`), and `1440px` (`2xl`).

## Component & Layout Conventions

- **Layout Container:** `.container` constrains max-width to `1280px` with `20px` horizontal padding.
- **UI Primitives:** Standard base classes (`.card`, `.btn-primary`, `.btn-secondary`, `.input`, `.text-gradient`, `.fade-in`, `.pulse`) rely on CSS custom properties and `0.3s ease` transitions.
- **Scrollbars:** Styled slim scrollbars (`3px` on mobile, `6px` from `1024px`) use `--color-bg-secondary` for tracks and `--color-accent` / `--color-accent-hover` for thumbs.

## Rules for Contributors

1. **Never hardcode theme colors** inside components — always use Tailwind semantic utilities (`bg-bg-secondary`, `text-text-primary`, `border-border-subtle`, `bg-accent`, etc.) or `var(--...)` tokens.
2. **Preserve `@layer base` boundaries** when adding global element styles so Tailwind utility classes maintain proper specificity.
3. **Verify across dark and light themes** (for example `astronomy`, `default`, `alchemy`, and `archive`) when creating or updating UI components.
4. **Keep component styles scoped** unless introducing a shared `@utility` or theme-level token.