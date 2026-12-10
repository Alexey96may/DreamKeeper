# DreamKeeper

Offline-first Progressive Web App (PWA) for dream journaling, daily state tracking, and symbol exploration with local storage and multi-theme visual customization.

**[Live Demo](https://alexey96may.github.io/DreamKeeper/)** · **[Contributing](./CONTRIBUTING.md)** · **[Roadmap](./ROADMAP.md)** · **[Styling Guide](./STYLING.md)**

![Vue.js](https://img.shields.io/badge/Vue.js-3.5-4FC08D?style=flat-square&logo=vue.js&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-6.0-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-4.3-38BDF8?style=flat-square&logo=tailwindcss&logoColor=white)
![PWA](https://img.shields.io/badge/PWA-Offline--First-5A0FC8?style=flat-square&logo=pwa&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-blue?style=flat-square)
[![Deploy](https://github.com/Alexey96may/DreamKeeper/actions/workflows/deploy.yml/badge.svg)](https://github.com/Alexey96may/DreamKeeper/actions/workflows/deploy.yml)
[![CI](https://github.com/Alexey96may/DreamKeeper/actions/workflows/ci.yml/badge.svg)](https://github.com/Alexey96may/DreamKeeper/actions/workflows/ci.yml)

![DreamKeeper Banner](./docs/banner.png)

---

## Overview

**DreamKeeper** is a local-first web application designed to record dreams, track daily emotional and physical metrics, and organize personal symbol dictionaries and interpretations. All user data is stored directly on the device in **IndexedDB** without external backend dependencies.

The project is built with strict TypeScript typing, schema validation, unit/integration/E2E test coverage, and a modular codebase structured toward Clean Architecture principles.

---

## Key Features

- **Dreams & Daily States:** Log structured dream entries (categories, tags, rating, clarity, emotions, related dreams, interpretations) alongside daily mood, energy, and sleep quality records.
- **13 Visual Themes:** Custom CSS variable palettes and GPU-composited SVG/gradient backgrounds (`Default/Light`, `Astronomy`, `Hi-Fi`, `Alchemy`, `Pagan`, `Nature`, `Astrology`, `Cinema`, `Cthulhu`, `Archive`, `Noir`, `Clinic`, and `Temple`).
- **Multi-Level Filtering:** Combined draft and active filters with live active filter tags and cached filter state.
- **Interactive Calendar:** Monthly and weekly calendar views powered by `v-calendar-3` with dream quality indicators, mood highlights, and day summary popovers.
- **Local Hash Sharing:** Stateless dream sharing via URL hash serialization (`ShareDreamModal`) and QR code generation without server storage.
- **Versioned Backup & Restore:** Full database export and import with schema version checks.
- **Offline-First PWA:** Installable web application with service worker caching (`vite-plugin-pwa`) and planned Capacitor Android packaging.

---

## Screenshots

|            Calendar & Daily Overview             |               Dream Entry & Details               |
| :----------------------------------------------: | :-----------------------------------------------: |
| ![Calendar View](./docs/screenshot-calendar.png) | ![Dream Detail View](./docs/screenshot-dream.png) |

---

## Architecture & Project Structure

The codebase separates UI presentation, state management, validation schemas, and IndexedDB data access, evolving progressively toward a layered Clean Architecture (`Services -> Factory -> Repository -> Source`):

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

---

## Tech Stack

- **Core:** Vue 3 (`<script setup>`), TypeScript 6, Vite 8, Vue Router 5, Pinia 4
- **Styling:** Tailwind CSS v4 (`@theme`, `@utility`), CSS Custom Properties — see [STYLING.md](./STYLING.md)
- **Storage & Validation:** IndexedDB (`idb`), Valibot, `@vee-validate/valibot`
- **UI & Utilities:** `lucide-vue-next`, `v-calendar-3`, `date-fns`, `qrcode`, `@popperjs/core`
- **PWA:** `vite-plugin-pwa`
- **Testing & QA:** Vitest, Vue Test Utils, `fake-indexeddb`, Cypress, ESLint, Oxlint, Prettier, `vue-tsc`

---

# Getting Started

### Prerequisites

- **Node.js:** `^22.18.0` or `>=24.12.0`
- **npm:** bundled with Node.js

### Installation & Local Development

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

4. **Open http://localhost:5173 in your browser.**

### Available Scripts

| Command                 | Description                                                  |
| :---------------------- | :----------------------------------------------------------- |
| `npm run dev`           | Start Vite development server                                |
| `npm run build`         | Run type-check, unit/integration tests, and production build |
| `npm run preview`       | Preview the production build locally                         |
| `npm run type-check`    | Run `vue-tsc --build` type checking                          |
| `npm run test:unit:run` | Run Vitest unit and integration tests once                   |
| `npm run test:e2e:run`  | Run Cypress end-to-end tests in headless mode                |
| `npm run lint`          | Run Oxlint and ESLint                                        |
| `npm run format`        | Format `src/` with Prettier                                  |

## Documentation & Project Planning

- **[ROADMAP.md](./ROADMAP.md)** — Current milestone progress, architectural refactoring vector, and planned features.
- **[CONTRIBUTING.md](./CONTRIBUTING.md)** — Development workflow, architecture guidelines, and pull request checklist.
- **[STYLING.md](./STYLING.md)** — Tailwind CSS v4 architecture, theme token system, and responsive typography rules.
- **[LICENSE](./LICENSE)** — MIT License.

```

```
