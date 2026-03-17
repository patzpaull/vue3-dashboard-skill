# Vue 3 Dashboard Architecture Skill

An opinionated architecture skill for Claude Code that guides Vue 3 + Vite + Vuetify 3 internal dashboard development. Covers project structure, named axios instances, `window.*` URL registries, Pinia composition stores, `beforeEnter` auth guards, module-based layouts, data-table patterns, JWT token management, and AES-encrypted storage.

Derived from two production codebases (Baridi Baridi Tanzania):
- `bbtz-dashboard-app-vue3` — customer management dashboard (GraphQL, Vuelidate)
- `bbtz-filter-cleaning-dashboard` — operations dashboard (FullCalendar, Zod, encrypted token storage)

## Compatibility

- Vue 3 (Composition API / `<script setup>`)
- Vite 5+
- Vuetify 3 (`v-data-table-server`, `v-date-picker`, MDI icons)
- Pinia 2 (composition-style stores)
- Axios 1+
- vue-router 4 (`createWebHistory`)
- vue-i18n 9+
- `crypto-js` (filter dashboard — AES token encryption)
- `jwt-decode` (token parsing on login)
- `moment` (date formatting in tables)

## Installation

### Option 1 — Claude Code skills directory (recommended)

```bash
cp -r vue3-dashboard-skill ~/.claude/skills/vue3-dashboard

# Or clone directly
git clone <repo-url> ~/.claude/skills/vue3-dashboard
```

### Option 2 — Project-local skill

```bash
mkdir -p .claude/skills
cp -r vue3-dashboard-skill .claude/skills/vue3-dashboard
```

## What It Covers

| File | Contents |
|------|----------|
| `SKILL.md` | Core architecture rules, project structure, layer responsibilities (main.js, router, composables, Pinia, views, data/, Vuetify config), key conventions |
| `references/decisions.md` | 10 architectural decisions with rationale, trade-offs, and rejected alternatives |
| `references/auth.md` | JWT token flow, `checkAuth` navigation guard, `getToken` exchange, axios request interceptors, sessionStorage key reference, user permissions, logout pattern, auto token refresh |
| `references/code-examples.md` | Full templates for every layer: main.js bootstrap, Vuetify config, i18n, api-auth composable, server-request-wrapper, utilities composable, CSV export, Pinia stores, DefaultLayout, AppBar with drawer, module layout, router with auth guard, data header files, thin view component, SnackBar, WidgetCard, permission-gated UI |
| `references/data-tables.md` | `v-data-table` (client-side) and `v-data-table-server` (server-side pagination) patterns, column visibility toggle, date range filters with `v-date-picker`, semantic color chips, delete dialog, CSV export |

## When the Skill Activates

Claude will use this skill automatically when you're working on a Vue 3 + Vuetify dashboard and:

- Asking about project structure, file organisation, or layer responsibilities
- Creating composables, Pinia stores, views, layouts, or router configuration
- Setting up axios interceptors or managing auth tokens
- Building Vuetify data tables (client-side or server-side pagination)
- Adding authentication guards, token exchange, or logout
- Using `window.*` URL registry or `config/env.js` path objects
- Working with `v-data-table-server`, `v-date-picker`, or `v-autocomplete`
- Adding CSV export, SnackBar notifications, or permission-gated UI
- Creating module-specific layouts or AppBar components

## Key Principles

1. **Views are thin** — page components coordinate data fetching via composables/stores and render child components
2. **Composables own shared logic** — data fetching, formatting utilities, and reusable reactive state live in `composable/`
3. **`apiAuth` for all HTTP** — named axios instance with interceptor; never raw axios per-composable
4. **`window.*` is the URL registry** — every microservice URL assembled once in `main.js`, readable globally
5. **Stores for global state only** — user info, task categories, technicians; view-local data stays in composables
6. **Table headers are data** — column definitions live in `data/` as exported constants, never inline in templates
7. **Modules have their own layout** — task scheduling, payment follow-up, and sitecheck each get a dedicated layout + AppBar

## License

MIT — see [LICENSE](./LICENSE)
