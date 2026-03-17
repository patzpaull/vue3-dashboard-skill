# Architecture Decisions

Opinionated decisions for Vue 3 + Vite + Vuetify 3 internal dashboard projects.

---

## Decision 1: Vue 3 + Vite — Not Nuxt

**Decision:** Dashboards use plain Vue 3 with Vite. No Nuxt.

**Rationale:**
- Dashboards are authenticated single-page apps. SSR adds complexity with no benefit — the data is user-specific and rendered after login.
- Vite's HMR is significantly faster than Nuxt's dev server for large component trees.
- No need for file-based routing, server-side data fetching, or SEO modules — all Nuxt's primary value-adds.
- Simpler deployment: a static `dist/` folder behind an nginx or CDN.

**Rejected Alternative:** Nuxt 4 in SPA mode. Possible, but adds module overhead, `nuxt.config.ts` maintenance, and auto-import magic that is harder to debug in a team.

---

## Decision 2: Vuetify 3 as the UI Framework

**Decision:** Use Vuetify 3 for all UI components. No Tailwind, no shadcn.

**Rationale:**
- Data-dense dashboards require a comprehensive set of data-oriented components: `v-data-table-server`, `v-autocomplete`, `v-date-picker`, `v-data-iterator`, `v-expansion-panels` — all production-ready in Vuetify 3.
- Vuetify's theming system (`createVuetify` with `themes`) provides a single place to define semantic colors (task types, status indicators) accessible everywhere via `color="filter_task"`.
- Component defaults (`VTextField: { variant: 'outlined', density: 'compact' }`) enforce consistent form styling across the entire app without per-component props.
- MDI icon set is deep-linked throughout the codebase; switching frameworks would require an icon audit.

**Rejected Alternative:** Tailwind CSS + shadcn-nuxt. Excellent for marketing sites; requires more assembly work for data-table-heavy dashboards.

---

## Decision 3: Named Axios Instance with Request Interceptor (`api-auth.js`)

**Decision:** All HTTP calls go through `apiAuth` — a named `axios.create()` instance with a request interceptor that attaches auth headers automatically.

**Rationale:**
- A single interceptor handles the `/crm/api/` Basic Auth exception and Bearer token for all other endpoints — without duplicating header logic in every composable.
- Named instance (`apiAuth`) is importable directly in composables without needing Vue's `inject()`.
- Error handling in the interceptor (rejected promise) is consistent across all requests.

```js
// composable/api-auth.js
const apiAuth = axios.create({ baseURL: import.meta.env.VITE_APP_BASE_URL })

apiAuth.interceptors.request.use((config) => {
  if (config.url.includes('/crm/api/')) {
    config.headers.Authorization = `Basic ${sessionStorage.getItem('old-token')}`
  } else {
    config.headers.Authorization = `Bearer ${sessionStorage.getItem('access-token')}`
  }
  return config
})
```

**Rejected Alternative:** Raw `axios` import per composable with manual header setting. Leads to header logic scattered across every file.

**Rejected Alternative:** `app.provide('axios', axios)` for everything. `provide/inject` works in Vue components and Pinia stores (via parameter), but is unavailable outside the component tree. `apiAuth` is usable anywhere including the router.

---

## Decision 4: `window.*` URL Registry Built in `main.js`

**Decision:** All microservice base URLs are assembled from `import.meta.env.VITE_*` in `main.js` and stored on `window.*`. A parallel `config/env.js` module exports a `path` object for composables that prefer imports.

**Rationale:**
- The app talks to 8–12 microservices. Passing base URLs via props or config imports everywhere creates coupling.
- `window.*` is universally accessible — composables, stores, router guards, and templates can all read without import boilerplate.
- `.replace(/\s*/g, '')` strips whitespace from multi-line template literals — this is the team's convention for readable URL concatenation.
- `config/env.js` provides the same URLs as an importable named object, used by the router and composables that prefer explicit imports.

**Rejected Alternative:** A dedicated config module imported everywhere. Adds an import to every file that needs a URL; `window.*` reads more clearly at the call site.

**Rejected Alternative:** Vite's `import.meta.env.*` called directly in composables. Leaks build-time env variable concerns into runtime logic; harder to change URL composition.

---

## Decision 5: `app.provide('axios')` → `inject('axios')` for Components

**Decision:** The root axios instance is provided globally via `app.provide('axios', axios)`. Components that can't use `apiAuth` (e.g., legacy components) inject it.

**Rationale:**
- Pinia store actions receive `axios` as a parameter (stores are not Vue components and can't `inject()`).
- Components that were written before `apiAuth` existed use `inject('axios')` — preserving their pattern without refactoring.
- Providing axios once at app level means the interceptor-equipped `apiAuth` is the preferred path; raw axios via `inject` is legacy/fallback.

**Pattern:**
```js
// Preferred: use apiAuth directly
import { apiAuth } from '@/composable/api-auth'

// Legacy / store action parameter pattern
export const useMyStore = defineStore('my', () => {
  const load = async (axios) => { /* axios passed from call site */ }
  return { load }
})

// In component:
const axios = inject('axios')
store.load(axios)
```

---

## Decision 6: Pinia Composition-Style Stores for Global State Only

**Decision:** Use `defineStore` with the setup function style. Stores only hold state that is genuinely shared across multiple views — user info, task categories, technician lists. View-local state stays in composables or the view component itself.

**Rationale:**
- Setup-function stores are more flexible than options stores: you can use `watch`, `computed`, and lifecycle hooks naturally.
- Keeping stores lean avoids them becoming god objects. If only one view uses a piece of state, it belongs in a composable, not a store.
- Passing `axios` as a parameter to store actions keeps stores testable without mocking the Vue DI system.

```js
export const useTaskCategoryStore = defineStore('taskCategoryStore', () => {
  const task_categories = ref([])

  const getTaskCategories = (axios) => {
    axios.get(`${window.tasks_scheduling_shared}task-categories`)
      .then(res => { task_categories.value = res.data.payload.filter(i => i.id > 2) })
  }

  return { task_categories, getTaskCategories }
})
```

**Rejected Alternative:** Options-style Pinia stores. More verbose; harder to compose with `watch`/`computed`.

**Rejected Alternative:** Vuex. Replaced by Pinia in Vue 3 projects; more boilerplate, no TypeScript inference.

---

## Decision 7: `data/` Directory for Table Column Definitions

**Decision:** Vuetify data-table `headers` arrays are defined as exported constants in `src/data/[Domain]/[Feature].js` and imported by the view.

**Rationale:**
- Column definitions are static configuration, not component logic. Moving them out of the `<script>` block keeps views readable.
- Reuse: multiple views showing the same data type share the same headers file.
- Searchability: "where is the customers table defined?" → `data/CustomerManagement/`.
- The `data/` directory is a clear signal to teammates: "this is configuration, not business logic."

```js
// data/CustomerManagement/Subscription.js
export const subscriptionHeaders = [
  { title: '#', key: 'index' },
  { title: 'Customer', key: 'customer_name' },
  { title: 'Contract', key: 'contract_type' },
  { title: 'Status', key: 'status' },
  { title: 'Actions', key: 'actions', sortable: false },
]
```

**Rejected Alternative:** Inline `const headers = [...]` in the view `<script>`. Works; clutters views; headers not reusable.

---

## Decision 8: Module-Based Layout Architecture

**Decision:** Large feature modules (task scheduling, payment follow-up, sitecheck) each have their own layout component and AppBar. They are routed with their module layout as the parent component.

**Rationale:**
- The main dashboard AppBar is not appropriate for task scheduling (different navigation, different breadcrumbs).
- Module layouts let each section have its own navigation chrome without modifying the shared AppBar.
- Separate AppBars per module keep the navigation components small and focused.

```js
// router/index.js
{
  path: '/view-schedules',
  component: TaskSchedulingLayout,   // <-- module's own layout
  beforeEnter: checkAuth,
  children: [
    { path: '', component: () => import('@/pages/task-scheduling/ScheduledTasks.vue') },
    { path: 'create-task', component: () => import('@/pages/task-scheduling/CreateTask.vue') },
  ]
}
```

**Rejected Alternative:** One global layout with conditional AppBar logic. Creates a large, branchy AppBar component that becomes hard to maintain.

---

## Decision 9: `beforeEnter` Navigation Guard for Auth

**Decision:** A single `checkAuth` function is applied as `beforeEnter` on the root route (which all app routes are children of). It validates the token expiry timestamp in `sessionStorage`.

**Rationale:**
- One guard covers all protected routes — no per-route guard duplication.
- The guard handles the redirect-token flow: when the user is redirected back from the central auth app, the refresh token is in the URL query string (`?redId=...`). The guard exchanges it immediately before letting the user proceed.
- Redirects to `VITE_APP_AUTH_PAGE_URL` (the central auth app) — keeps login outside this app's scope.

**Token storage:**
- `access-token` in `sessionStorage` (plain in dashboard-app-vue3; AES-encrypted in filter-dashboard)
- `expires_at` timestamp in `sessionStorage`
- `refresh-token` in `sessionStorage`

**Rejected Alternative:** Per-route navigation guards. Duplicated logic, easy to forget on new routes.

**Rejected Alternative:** Route meta + global `beforeEach`. Equally valid; `beforeEnter` on the root parent is simpler given the single-layout structure.

---

## Decision 10: Encrypted Token Storage (Filter Dashboard)

**Decision:** In `bbtz-filter-cleaning-dashboard`, tokens in `sessionStorage` are AES-encrypted using `crypto-js` before storage and decrypted on read.

**Rationale:**
- Reduces risk from XSS attacks reading token values directly from `sessionStorage`.
- `SecureStorage.js` wraps encrypt/decrypt behind a simple `encryptData(value)` / `decryptData(value)` interface — call sites don't need to know the encryption details.
- The encryption key is application-level (`'baridibaridi_secret'`) — not a perfect defense, but meaningfully raises the bar above plaintext.

```js
// utils/SecureStorage.js
import CryptoJS from 'crypto-js'
const SECRET_KEY = 'baridibaridi_secret'

export const storageEncryption = () => {
  const encryptData = (data) => CryptoJS.AES.encrypt(JSON.stringify(data), SECRET_KEY).toString()
  const decryptData = (data) => {
    const bytes = CryptoJS.AES.decrypt(data, SECRET_KEY)
    return JSON.parse(bytes.toString(CryptoJS.enc.Utf8))
  }
  return { encryptData, decryptData }
}
```

**Rejected Alternative:** Plain sessionStorage. Simpler but tokens are readable by any script on the page.
