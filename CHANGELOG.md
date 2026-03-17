# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.0.0] - 2026-03-17

### Added

- Core `SKILL.md` with opinionated architecture for Vue 3 + Vite + Vuetify 3 internal dashboard applications
- Full project structure definition covering `main.js` bootstrap, router, composables, Pinia stores, views/pages, layouts, data files, plugins, components, and locale
- Layer rules for `main.js` (URL registry, plugin registration, `app.provide`), router (`beforeEnter` auth guard, lazy routes), composables (named axios instance, loading state), Pinia stores (composition style, `axios` as parameter), views (thin page components), data files (static column headers), and Vuetify configuration (component defaults, semantic theme colors)
- `window.*` URL registry pattern: all microservice base URLs assembled once in `main.js` from `VITE_*` env vars, readable globally without import
- Parallel `config/env.js` named `path` export for composables and router that prefer explicit imports
- Module-based layout architecture: large feature modules (task scheduling, payment follow-up, sitecheck) each with their own layout component and AppBar
- `app.provide('axios', axios)` / `inject('axios')` pattern and `axios`-as-parameter convention for Pinia store actions
- Vuetify 3 component defaults (`outlined`/`compact`) and semantic task-type color theme (`filter_task`, `repair_task`, `installation_task`, `replacement_task`, `shifting_task`, `uninstallation_task`)
- `data/` directory convention: table column header arrays as named exported constants, organised by domain
- `references/decisions.md` — 10 architectural decisions with rationale, trade-offs, and rejected alternatives:
  1. Vue 3 + Vite (not Nuxt) for authenticated SPAs
  2. Vuetify 3 as the UI framework
  3. Named axios instance with request interceptor (`api-auth.js`)
  4. `window.*` URL registry built in `main.js`
  5. `app.provide('axios')` / `inject('axios')` pattern
  6. Pinia composition-style stores for global cross-view state only
  7. `data/` directory for table column definitions
  8. Module-based layout architecture
  9. `beforeEnter` navigation guard for auth (`checkAuth`)
  10. AES-encrypted token storage in the filter dashboard (`SecureStorage.js`)
- `references/auth.md` — full JWT auth documentation: token flow diagram, `checkAuth` navigation guard, `getToken` token exchange, named axios request interceptors (plain and encrypted variants), `sessionStorage` key reference table, user permissions loading (`getUserPermissions`, `getUserGroup`), logout pattern, auto token refresh via `setInterval` in `NavigationBar`
- `references/code-examples.md` — runnable templates for every architecture layer: `main.js`, `config/env.js`, `plugins/vuetify.js`, `plugins/i18n.js`, `composable/api-auth.js`, `composable/server-request-wrapper.js`, `composable/util.js`, `composable/export-files.js`, `stores/GlobalStores.js`, `layouts/DefaultLayout.vue`, `layouts/MainView.vue`, `layouts/AppBar.vue` (drawer + top bar), module layout, router with `checkAuth`, data header file, thin view component, `SnackBar.vue`, `WidgetCard.vue`, permission-gated UI, logout, `vite.config.js`
- `references/data-tables.md` — Vuetify data table patterns: column definitions from `data/`, `v-data-table` (client-side with skeleton loader, search, sort, status chips, row action menus), `v-data-table-server` (server-side pagination driven by `@update:options`, column visibility toggle, filter bar), date range filters with `v-date-picker`, semantic color chips for task categories, delete confirmation dialog, CSV export pattern, `v-data-table` vs `v-data-table-server` comparison table
- `README.md` with installation instructions, compatibility table, reference file index, activation triggers, and key principles
- MIT `LICENSE`

### Covers

Derived from two production codebases:
- `bbtz-dashboard-app-vue3` — customer management, GraphQL integration, Vuelidate forms
- `bbtz-filter-cleaning-dashboard` — operations dashboard, Keycloak/Zod auth, FullCalendar, AES token encryption
