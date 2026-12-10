# Roadmap for DreamKeeper

DreamKeeper currently runs as an offline-first PWA with full local data loading, `Valibot` validation, atmospheric themes, multi-level filtering, calendar integration, local hash-based sharing, and versioned backup/restore, moving gradually toward a layered architecture (`core/domain`, `Services -> Factory -> Repository -> Source` with `IndexedDB` via `idb`).

## In Progress / Near Term

- [ ] **Architectural Refactoring (Target Clean Architecture):** Gradually decouple domain logic (`core/domain`) from UI/stores and standardize data access via repositories and factories (`Services -> Factory -> Repository -> Source`).
- [ ] **Dream Palette & Dream Season:** Add dream palette and dream season attributes/fields to dream entries.
- [ ] **English Localization & Seeders:** Complete English interface translation and seeders.
- [ ] **Interpretations & Aspects:** Expand the interpretations database, add interpretation filters, and introduce the dream aspects system.
- [ ] **Feed & List Polish:** Add card filtering helper (excluding deleted/private/external items as needed), sorting component, and card styles based on flags (deleted, pinned, favorite, etc.).
- [ ] **UI & Mobile Gestures:** Refine calendar month dropdown design, theme customization, and swipe gestures (calendar month switching, card actions).
- [ ] **QR Code Sharing:** Add QR code generation alongside local hash-based dream sharing.

## Future Releases

- [ ] **Dream Reminders:** Notifications and surfacing for fulfilled prophetic dreams, drafts, and memories from a month or year ago.
- [ ] **Audio Voice Memos:** Record and attach voice notes directly to dream entries.
- [ ] **AI Dream Interpreter:** Optional local or cloud AI assistance for analyzing symbols, moods, and archetypes.
- [ ] **Native Android APK (Capacitor):** Migrate local storage to SQLite with native notifications, photos, and audio support.
- [ ] **Backend API & Community:** Optional server-side social layer for sharing dreams, commenting, and collaboratively developing symbol interpretations.
