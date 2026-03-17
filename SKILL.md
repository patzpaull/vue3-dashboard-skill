---
name: vue3-dashboard-architecture
description: >
  Opinionated architecture decisions, patterns, and project structure for Vue 3 + Vite + Vuetify 3
  internal dashboard applications. Use when the user asks about project structure, component organisation,
  state management, API integration, authentication, routing, data tables, charts, or any structural
  decisions in a Vue 3 dashboard codebase. Also trigger when the user is creating Pinia stores, composables,
  views, layouts, Vuetify components, axios interceptors, navigation guards, or module-based features.
  Covers both the bbtz-dashboard-app-vue3 (customer management, GraphQL/Vuelidate) and
  bbtz-filter-cleaning-dashboard (operations, Keycloak/Zod/FullCalendar) production codebases.
---

# Vue 3 Dashboard Architecture

Opinionated architecture for data-dense internal dashboards. Vue 3 + Vite, Vuetify 3 for UI, Pinia for state, a named Axios instance for all HTTP, and a `window.*` URL registry for multi-service environments.

## Core Philosophy

1. **Views are thin** — page-level components fetch data via composables or stores, render via child components.
2. **Composables own shared logic** — data fetching, formatting utilities, and reusable reactive state live in `composable/`.
3. **Axios is provided, not imported** — `app.provide('axios', axios)` at bootstrap; `inject('axios')` in stores and composables.
4. **`window.*` is the URL registry** — every microservice base URL is assembled once in `main.js` and read globally.
5. **Stores hold global cross-view state** — user info, task categories, technicians. View-local data stays in composables.
6. **Table headers are data, not templates** — column definitions live in `data/` as exported JS objects.
7. **Modules have their own layout** — large feature areas (task scheduling, payment follow-up, sitecheck) get a dedicated layout wrapper and AppBar.

## When to Read Reference Files

**Instruction:** When this skill activates, immediately read the relevant reference file(s) for the task at hand using the Read tool *before* generating any output.

- **Architecture decisions & rationale** → Read `references/decisions.md`
- **Code examples for all layers** → Read `references/code-examples.md`
- **Authentication & token management** → Read `references/auth.md`
- **Data tables & Vuetify patterns** → Read `references/data-tables.md`

## Project Structure

```
vite.config.js               # Vite config — path alias @=./src, plugin-vue
config/
└── env.js                   # Named API path map (imported in composables/router)
src/
├── main.js                  # App bootstrap: plugins, window.* URL registry, provide(axios)
├── App.vue                  # Root: <router-view> only
│
├── plugins/
│   ├── index.js             # Registers vuetify + webfontloader on the app instance
│   ├── vuetify.js           # Theme, component defaults (outlined/compact), icon set
│   ├── i18n.js              # vue-i18n: locale from localStorage, message files
│   └── webfontloader.js     # Async font loading
│
├── router/
│   └── index.js             # Routes + checkAuth guard + getToken/getUserPermissions helpers
│
├── stores/                  # Pinia — global shared state only
│   ├── GlobalStores.js      # useUserInfoStore, useTaskCategoryStore, useTechnicianInfoStore
│   ├── Areas.js             # useAreasStore
│   └── Customers.js         # useCustomerStore
│
├── composable/              # Shared data-fetching and utility logic
│   ├── api-auth.js          # Named axios instance with request interceptor
│   ├── server-request-wrapper.js  # useServerRequest: isLoading/response/error + getData/postData
│   ├── util.js              # useUtilities: formatCurrency, formatDate, getCustomers, getUsers…
│   ├── util2.js             # Additional utility composable
│   ├── export-files.js      # useExportFile: CSV download helper
│   └── scheduling/          # Module-scoped composables
│       ├── task-resources.js
│       └── utils.js
│
├── utils/
│   └── SecureStorage.js     # AES encrypt/decrypt for token storage (filter dashboard)
│
├── data/                    # Table column header definitions (imported by views)
│   ├── CustomerManagement/
│   │   ├── Subscription.js
│   │   ├── Instalment.js
│   │   └── CustomerInformation.js
│   ├── Assets/
│   ├── Transactions/
│   ├── Tracking/
│   └── SecurityDeposit/
│
├── layouts/
│   ├── DefaultLayout.vue    # <v-app> + AppBar + MainView
│   ├── AppBar.vue           # Top navigation bar, user menu, theme toggle, lang switcher
│   ├── MainView.vue         # <v-main> + <router-view> with keep-alive
│   ├── SampleLayout.vue
│   └── [ModuleName]Layout.vue  # Per-module layout (TaskSchedulingLayout, PaymentFollowupLayout)
│
├── components/              # Reusable components NOT tied to a single view
│   ├── Shared/
│   │   ├── DataTable.vue    # Generic table wrapper
│   │   ├── WidgetCard.vue   # Summary card
│   │   ├── SnackBar.vue     # Toast notifications
│   │   ├── CardLoader.vue   # Skeleton/loading state
│   │   └── PageHeader.vue   # Section heading
│   ├── Charts/              # Chart.js / ApexCharts / Highcharts wrappers
│   ├── UIComponents/        # Small Vuetify-based primitives (Button, DialogCard, AvatarIcon)
│   ├── [Domain]/            # Domain-scoped components (CustomerManagement/, TaskSchedulig/, etc.)
│   └── Navigation/
│       └── NavigationBar.vue  # Sidebar nav drawer, module switcher, logout
│
├── views/ (or pages/)       # Page-level components — one per route
│   ├── SummaryBoard/
│   ├── CustomerManagement/
│   │   ├── SubscriptionCustomers.vue
│   │   └── CustomerInformationV2/
│   ├── Transactions/
│   ├── Assets/
│   ├── TaskScheduling/
│   └── ...
│
├── locale/
│   ├── en.json              # English
│   ├── sw.json              # Swahili
│   └── jp.json              # Japanese (dashboard-app only)
│
├── iconsets/
│   └── custom.ts            # Custom Vuetify icon registrations
│
└── styles/
    └── main.css             # Global CSS overrides on top of Vuetify
```

### File Naming

- Vue components: `PascalCase.vue`
- Composables: `camelCase.js` — `useUtilities`, `useServerRequest`
- Pinia stores: `PascalCase.js` or thematic grouping (`GlobalStores.js`)
- Data files: `PascalCase.js` — match the domain they describe
- Views/pages: `PascalCase.vue` or a directory `ViewName/index.vue`

## Layer Rules

### main.js (Bootstrap)

The entry point does three critical things — in this order:

1. **Register plugins** (Vuetify, i18n, Pinia, Router)
2. **Build the `window.*` URL registry** from `import.meta.env.VITE_*`
3. **Provide axios globally** via `app.provide('axios', axios)`

```js
// Register URL registry BEFORE mounting
window.base_url = `${import.meta.env.VITE_APP_CRON_BASE_URL}${import.meta.env.VITE_APP_CRON_URL}`.replace(/\s*/g, '')
window.admin_url = `${import.meta.env.VITE_APP_ADMIN_BASE_URL}${import.meta.env.VITE_APP_ADMIN_SUFFIX_URL}`.replace(/\s*/g, '')
// ... other service URLs

app.provide('axios', axios)
app.mount('#app')
```

**Rule:** Never hardcode a base URL in a composable or component. All URLs compose from `window.*` or `path.*` (from `config/env.js`).

### Router (`router/index.js`)

All routes under the root path use a single `beforeEnter: checkAuth` guard:

```js
{
  path: '/',
  component: DefaultLayout,
  beforeEnter: checkAuth,
  children: [
    { path: '/summary-board', name: 'SummaryBoard', component: () => import('@/views/SummaryBoard') },
    // All other routes — always lazy-loaded
  ]
}
```

**Rules:**
- Every route uses `() => import(...)` for code splitting.
- `checkAuth` checks token expiry in `sessionStorage`, exchanges a refresh token if provided in the URL query string, then either calls `next()` or redirects to `VITE_APP_AUTH_PAGE_URL`.
- `meta: { KeepAlive: true }` on routes that benefit from being cached between navigations.

### Composables (`composable/`)

Composables are the primary data-fetching layer. They return reactive refs and async functions:

```js
// composable/util.js
export const useUtilities = () => {
  const users = ref([])
  const loading = ref(false)

  const getUsers = async () => {
    loading.value = true
    await apiAuth.get(`${path.payment_cron}user/get-users`)
      .then(res => { users.value = res.data })
      .finally(() => loading.value = false)
  }

  // Pure utility functions returned alongside data
  const formatCurrency = (number) => { /* ... */ }
  const formatDate = (date) => { /* ... */ }

  return { users, loading, getUsers, formatCurrency, formatDate }
}
```

**Rules:**
- Use `apiAuth` from `composable/api-auth.js` (not raw axios) inside composables.
- Always reset loading state in `.finally()`.
- Include pure formatting utilities in the same composable if they're used by the same set of views.
- Module-scoped composables go in `composable/[module]/`.

### Pinia Stores (`stores/`)

Stores hold state that is **shared across multiple views** or needs to persist across navigation. Use composition-API style:

```js
export const useUserInfoStore = defineStore('userInfos', () => {
  const userInfo = reactive({})

  const getUserInformation = async (axios) => {
    const url = `${window.employee_url}me`
    await axios.get(url)
      .then(res => { if (res.data.status) userInfo.value = res.data.payload })
      .catch(err => console.log('err', err))
  }

  return { userInfo, getUserInformation }
})
```

**Rules:**
- Accept `axios` as a parameter (injected at call site) — stores are not Vue components and can't `inject()`.
- Use `reactive({})` for objects, `ref([])` for lists.
- Keep stores focused: one store per domain (user, task categories, areas, customers).
- View-local state (filter values, pagination, loading for one table) belongs in the view, not a store.

### Views / Pages

Page-level components coordinate data fetching and render child components:

```vue
<template>
  <v-container>
    <page-header title="Subscription Customers" />
    <card-loader v-if="loading" />
    <data-table v-else :headers="tableHeaders" :items="customers" @row-click="navigate" />
  </v-container>
</template>

<script setup>
import { onMounted } from 'vue'
import { useUtilities } from '@/composable/util'
import { subscriptionHeaders } from '@/data/CustomerManagement/Subscription'

const { customers, loading, getCustomers } = useUtilities()
const tableHeaders = subscriptionHeaders

onMounted(() => getCustomers())
</script>
```

**Rules:**
- Import table headers from `data/` — never define column arrays inline in the template.
- Call `onMounted` for initial data loads.
- Use `<card-loader>` for loading states, never inline skeletons per-view.

### Data Files (`data/`)

Column header definitions for Vuetify tables, exported as named constants:

```js
// data/CustomerManagement/Subscription.js
export const subscriptionHeaders = [
  { title: 'Customer Name', key: 'customer_name' },
  { title: 'Phone', key: 'phone' },
  { title: 'Contract Type', key: 'contract_type' },
  { title: 'Status', key: 'status', align: 'center' },
  { title: 'Actions', key: 'actions', sortable: false, align: 'end' },
]
```

**Rules:**
- One file per domain/module. Group related tables in subdirectories.
- Column definitions are static data — no functions, no reactive state.
- The view imports the headers and passes them directly to `v-data-table`.

### Vuetify Configuration (`plugins/vuetify.js`)

```js
export default createVuetify({
  defaults: {
    VSelect:       { variant: 'outlined', density: 'compact' },
    VTextField:    { variant: 'outlined', density: 'compact' },
    VAutocomplete: { variant: 'outlined', density: 'compact' },
  },
  theme: {
    defaultTheme: 'light',
    themes: {
      light: {
        colors: {
          primary: '#00205B',
          // Task-type semantic colors:
          filter_task: '#16a34a',
          repair_task: '#7e22ce',
          installation_task: '#eab308',
          replacement_task: '#1d4ed8',
          shifting_task: '#ea580c',
          uninstallation_task: '#dc2626',
          general_task: '#6b7280',
        }
      }
    }
  }
})
```

**Rules:**
- All form inputs default to `outlined` + `compact` via `defaults` — never set these per-component.
- Task-type semantic colors registered in the Vuetify theme — reference with `color="filter_task"` etc.
- Theme preference stored in and restored from `localStorage`.

## Key Conventions

1. **Lazy-load every route.** No eager imports in the routes array.
2. **`path.*` from `config/env.js`** for composables and the router; `window.*` for components that don't import the config module.
3. **`inject('axios')`** in components; pass axios as a parameter to Pinia store actions.
4. **`.finally()` always resets `isLoading`** — never leave loading state stuck on error.
5. **`vue-i18n` keys** for all user-visible text — no hardcoded English strings in templates.
6. **Module AppBars** — each major module (task scheduling, payment follow-up, sitecheck) has its own AppBar component inside `pages/[module]/`.
7. **SnackBar for all user feedback** — success/error after mutations; never `alert()` or `console.log` for UX.
8. **CSV export via `downloadFiles(data, filename)`** from `composable/export-files.js` — not inline in components.
