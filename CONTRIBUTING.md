# Contributing to DreamKeeper

Thanks for your interest in contributing to **DreamKeeper**. This document outlines the project layout, architecture direction, local development workflow, testing expectations, and pull request guidelines.

---

## Project Structure

DreamKeeper is an offline-first Vue 3 / TypeScript / Vite PWA structured with modular folders and progressive separation between UI, state, validation, and storage:

```text
DreamKeeper/
├── .github/workflows/       # GitHub Actions (CI checks & GitHub Pages deployment)
├── cypress/                 # End-to-end tests (Cypress)
├── docs/                    # README banner and application screenshots
├── public/                  # Static assets and PWA icons
├── src/
│   ├── assets/              # Local fonts, theme SVGs, and Tailwind v4 styles
│   ├── components/
│   │   ├── cards/           # Domain display cards (dreams, stats, interpretations)
│   │   ├── sections/        # Page sections, modals, header, filter bars
│   │   ├── skeletons/       # Loading skeleton placeholders
│   │   ├── themes/          # Animated background components for all 13 themes
│   │   └── ui/              # Accessible base UI controls (inputs, buttons, tooltips, toasts)
│   ├── composables/         # Reusable composition logic (CRUD, routing, DB import/export)
│   ├── constants/           # Dream and theme constants
│   ├── directives/          # Custom Vue directives (v-scroll-reveal)
│   ├── plugins/             # IndexedDB initialization and setup
│   ├── router/              # Vue Router configuration
│   ├── services/
│   │   ├── data/            # Low-level IndexedDB data service (idb)
│   │   ├── factories/       # Service and repository factories
│   │   ├── repositories/    # Data repositories (dreams, states, symbols, aspects, interpretations)
│   │   ├── schemas/         # Valibot validation schemas
│   │   └── seeders/         # Initial seed data for dreams, symbols, aspects, and sources
│   ├── stores/              # Pinia state modules
│   ├── types/               # TypeScript interfaces and domain types
│   ├── utils/               # Pure helpers (dates, formatting, math, routes)
│   └── views/               # Route views (Home, Day, Dream Detail/Form/Search, Settings, About)
└── tests/integration/       # Integration test suites (Vitest)

```

## Architecture & Placement Guidelines

DreamKeeper currently operates as an offline-first PWA with full local data loading via `IndexedDB` (`idb`), evolving progressively toward a layered Clean Architecture rather than enforcing rigid boundaries everywhere overnight. Follow these placement rules when adding or refactoring code:

- **UI Components (`src/components/`):**
    - `ui/` — Reusable, accessible form controls and UI primitives (`<script setup lang="ts">`, semantic tags, ARIA attributes, explicit emits, loading/disabled/error/hint states, and unique Vue IDs).
    - `cards/` — Display cards for domain entities and summaries.
    - `sections/` — Composite UI blocks, modals, filter bars, and navigation headers.
    - `themes/` — Theme background layers paired with theme tokens in [STYLING.md](./STYLING.md).
    - `skeletons/` — Loading placeholders matching card layouts.
- **State & Composables (`src/stores/`, `src/composables/`):** Keep Pinia modules focused on state and reactive orchestration; extract reusable CRUD, routing, or import/export workflows into composables.
- **Data Access, Factories & Validation (`src/services/`):**
    - Route storage access through repositories (`src/services/repositories/`) and factories (`src/services/factories/`) backed by data sources (`src/services/data/`) rather than calling `idb` directly inside views or components.
    - Keep domain/data shapes and validation rules aligned with `src/types/` and Valibot schemas (`src/services/schemas/`).
    - Keep pure domain and utility logic (`src/utils/`, `src/constants/`, and future `core/domain` modules) free of Vue/router/DOM/storage dependencies whenever possible.

---

## Getting Started

### Prerequisites

- **Node.js:** `^22.18.0` or `>=24.12.0`
- **npm:** bundled with Node.js

### Setup

1. **Clone the repository**:

    ```bash
    git clone [https://github.com/Alexey96may/DreamKeeper.git](https://github.com/Alexey96may/DreamKeeper.git)
    cd DreamKeeper
    ```

2. **Install dependencies:**

    ```bash
    npm install
    ```

3. **Start the development server:**

    ```bash
    npm run dev
    ```

## Testing, Linting & Formatting

The project uses Vitest (`*.spec.ts` colocated in `__tests__` / next to modules and integration suites under `tests/integration/`), Cypress (`cypress/e2e/`), `vue-tsc`, Oxlint, ESLint, and Prettier.

| Command                 | Purpose                                                   |
| :---------------------- | :-------------------------------------------------------- |
| `npm run type-check`    | Run TypeScript & Vue type checking (`vue-tsc --build`)    |
| `npm run test:unit:run` | Run Vitest unit and integration tests once                |
| `npm run test:unit`     | Run Vitest in watch mode                                  |
| `npm run test:e2e:run`  | Run Cypress end-to-end tests                              |
| `npm run test:e2e:open` | Open the interactive Cypress test runner                  |
| `npm run lint`          | Run Oxlint and ESLint checks/fixes                        |
| `npm run format`        | Format files in `src/` with Prettier                      |
| `npm run build`         | Run `type-check`, `vitest run`, and production Vite build |

## Pull Request Checklist

Before opening a pull request:

1. Create a focused branch from `main` with clear, descriptive commits.
2. Add or update unit/integration tests (`*.spec.ts`) and E2E tests when changing behavior or user flows.
3. Verify styling and theme tokens against [STYLING.md](./STYLING.md) and check responsiveness across mobile and desktop viewports.
4. Run formatting and checks locally:

    ```bash
    npm run format
    npm run type-check
    npm run lint
    npm run test:unit:run
    ```

5. Reference the relevant roadmap item or issue in [ROADMAP.md](./ROADMAP.md) if applicable, and describe what changed and why in the PR description.
