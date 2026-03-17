# Code Examples

Full, runnable templates for every architecture layer.

---

## `main.js` — App Bootstrap

```js
import { createApp } from 'vue'
import { createPinia } from 'pinia'
import axios from 'axios'
import App from './App.vue'
import router from './router'
import { registerPlugins } from '@/plugins'

const app = createApp(App)

// 1. Register plugins (Vuetify, i18n, Pinia, Router)
registerPlugins(app)
app.use(createPinia())
app.use(router)

// 2. Build window.* URL registry from env vars
window.base_url = `
  ${import.meta.env.VITE_APP_CRON_BASE_URL}
  ${import.meta.env.VITE_APP_CRON_URL}
`.replace(/\s*/g, '')

window.admin_url = `
  ${import.meta.env.VITE_APP_ADMIN_BASE_URL}
  ${import.meta.env.VITE_APP_ADMIN_SUFFIX_URL}
`.replace(/\s*/g, '')

window.employee_url = `
  ${import.meta.env.VITE_APP_EMPLOYEE_BASE_URL}
  ${import.meta.env.VITE_APP_EMPLOYEE_SUFFIX_URL}
`.replace(/\s*/g, '')

window.tasks_scheduling = `
  ${import.meta.env.VITE_APP_TASKS_BASE_URL}
  ${import.meta.env.VITE_APP_TASKS_SUFFIX_URL}
`.replace(/\s*/g, '')

// 3. Provide axios globally for components and store call-sites
app.provide('axios', axios)

app.mount('#app')
```

---

## `config/env.js` — Named URL Map

```js
// Importable path object for composables and router (parallel to window.*)
export const path = {
  payment_cron:   `${import.meta.env.VITE_APP_CRON_BASE_URL}${import.meta.env.VITE_APP_CRON_URL}`.replace(/\s*/g, ''),
  admin:          `${import.meta.env.VITE_APP_ADMIN_BASE_URL}${import.meta.env.VITE_APP_ADMIN_SUFFIX_URL}`.replace(/\s*/g, ''),
  employee:       `${import.meta.env.VITE_APP_EMPLOYEE_BASE_URL}${import.meta.env.VITE_APP_EMPLOYEE_SUFFIX_URL}`.replace(/\s*/g, ''),
  tasks:          `${import.meta.env.VITE_APP_TASKS_BASE_URL}${import.meta.env.VITE_APP_TASKS_SUFFIX_URL}`.replace(/\s*/g, ''),
  authentication: `${import.meta.env.VITE_APP_AUTH_BASE_URL}${import.meta.env.VITE_APP_AUTH_SUFFIX_URL}`.replace(/\s*/g, ''),
}
```

---

## `plugins/vuetify.js` — Theme + Component Defaults

```js
import { createVuetify } from 'vuetify'
import * as components from 'vuetify/components'
import * as directives from 'vuetify/directives'
import { aliases, mdi } from 'vuetify/iconsets/mdi'
import 'vuetify/styles'
import '@mdi/font/css/materialdesignicons.css'

export default createVuetify({
  components,
  directives,
  icons: {
    defaultSet: 'mdi',
    aliases,
    sets: { mdi },
  },
  defaults: {
    VSelect:       { variant: 'outlined', density: 'compact' },
    VTextField:    { variant: 'outlined', density: 'compact' },
    VAutocomplete: { variant: 'outlined', density: 'compact' },
    VCombobox:     { variant: 'outlined', density: 'compact' },
    VTextarea:     { variant: 'outlined', density: 'compact' },
  },
  theme: {
    defaultTheme: 'light',
    themes: {
      light: {
        colors: {
          primary:              '#00205B',
          accent:               '#003cb3',
          // Task-type semantic colors — use as color="filter_task" etc.
          filter_task:          '#16a34a',
          repair_task:          '#7e22ce',
          installation_task:    '#eab308',
          replacement_task:     '#1d4ed8',
          shifting_task:        '#ea580c',
          uninstallation_task:  '#dc2626',
          general_task:         '#6b7280',
          // UI state colors
          cancel:               '#ef4444',
          btn:                  '#1d4ed8',
          filter_btn:           '#374151',
          blue_card:            '#1e40af',
        },
      },
      dark: {
        colors: {
          primary: '#1e40af',
        },
      },
    },
  },
})
```

---

## `plugins/i18n.js` — Internationalization

```js
import { createI18n } from 'vue-i18n'
import en from '../locale/en.json'
import sw from '../locale/sw.json'
import jp from '../locale/jp.json'

const savedLocale = window.localStorage.getItem('selected_lang') || 'en'

export const i18n = createI18n({
  legacy: false,
  locale: savedLocale,
  fallbackLocale: 'en',
  messages: { en, sw, jp },
})
```

---

## `composable/api-auth.js` — Named Axios Instance

```js
import axios from 'axios'

const apiAuth = axios.create({
  baseURL: import.meta.env.VITE_APP_BASE_URL,
})

apiAuth.interceptors.request.use((config) => {
  // CRM/legacy service uses Basic Auth
  if (config.url.includes('/crm/api/')) {
    config.headers.Authorization = `Basic ${sessionStorage.getItem('old-token')}`
  } else {
    config.headers.Authorization = `Bearer ${sessionStorage.getItem('access-token')}`
  }
  return config
})

export { apiAuth }
```

---

## `composable/server-request-wrapper.js` — Generic Request Composable

```js
import { ref } from 'vue'
import { apiAuth } from './api-auth'

export const useServerRequest = () => {
  const isLoading = ref(false)
  const response = ref(null)
  const error = ref(null)

  const getData = async (url) => {
    isLoading.value = true
    error.value = null
    await apiAuth.get(url)
      .then(res => { response.value = res.data })
      .catch(err => { error.value = err })
      .finally(() => { isLoading.value = false })
  }

  const postData = async (url, payload) => {
    isLoading.value = true
    error.value = null
    await apiAuth.post(url, payload)
      .then(res => { response.value = res.data })
      .catch(err => { error.value = err })
      .finally(() => { isLoading.value = false })
  }

  return { isLoading, response, error, getData, postData }
}
```

---

## `composable/util.js` — Shared Utilities

```js
import { ref } from 'vue'
import { apiAuth } from './api-auth'
import { path } from '@/config/env'

export const useUtilities = () => {
  const users = ref([])
  const customers = ref([])
  const loading = ref(false)

  const getUsers = async () => {
    loading.value = true
    await apiAuth.get(`${path.payment_cron}user/get-users`)
      .then(res => { users.value = res.data.payload })
      .finally(() => { loading.value = false })
  }

  const getCustomers = async () => {
    loading.value = true
    await apiAuth.get(`${path.payment_cron}customers`)
      .then(res => { customers.value = res.data.payload })
      .finally(() => { loading.value = false })
  }

  // Pure formatting utilities — no side effects
  const formatCurrency = (number) =>
    new Intl.NumberFormat('en-TZ', { style: 'currency', currency: 'TZS' }).format(number)

  const formatDate = (date) =>
    new Date(date).toLocaleDateString('en-US', {
      year: 'numeric', month: 'long', day: 'numeric',
    })

  const goTo = async ({ navigateTo, newpage }, router) => {
    if (newpage) {
      window.open(navigateTo, '_blank')
    } else {
      await router.push(navigateTo)
    }
  }

  return { users, customers, loading, getUsers, getCustomers, formatCurrency, formatDate, goTo }
}
```

---

## `composable/export-files.js` — CSV Export

```js
export const useExportFile = () => {
  const downloadFiles = (data, filename) => {
    if (!data || data.length === 0) return

    const headers = Object.keys(data[0]).join(',')
    const rows = data.map(row =>
      Object.values(row).map(val => `"${String(val ?? '').replace(/"/g, '""')}"`).join(',')
    )
    const csv = [headers, ...rows].join('\n')
    const blob = new Blob([csv], { type: 'text/csv;charset=utf-8;' })
    const url = URL.createObjectURL(blob)

    const link = document.createElement('a')
    link.href = url
    link.setAttribute('download', `${filename}.csv`)
    document.body.appendChild(link)
    link.click()
    document.body.removeChild(link)
    URL.revokeObjectURL(url)
  }

  return { downloadFiles }
}
```

---

## `stores/GlobalStores.js` — Pinia Composition Stores

```js
import { defineStore } from 'pinia'
import { ref, reactive } from 'vue'

// --- User Info Store ---
export const useUserInfoStore = defineStore('userInfos', () => {
  const userInfo = reactive({})

  const getUserInformation = async (axios) => {
    const url = `${window.employee_url}me`
    await axios.get(url)
      .then(res => {
        if (res.data.status) Object.assign(userInfo, res.data.payload)
      })
      .catch(err => console.error('getUserInformation error', err))
  }

  return { userInfo, getUserInformation }
})

// --- Task Category Store ---
export const useTaskCategoryStore = defineStore('taskCategoryStore', () => {
  const task_categories = ref([])

  const getTaskCategories = (axios) => {
    axios.get(`${window.tasks_scheduling}task-categories`)
      .then(res => {
        task_categories.value = res.data.payload.filter(i => i.id > 2)
      })
  }

  return { task_categories, getTaskCategories }
})

// --- Technician Info Store ---
export const useTechnicianInfoStore = defineStore('technicianInfoStore', () => {
  const technicians = ref([])
  const loading = ref(false)

  const getTechnicians = async (axios) => {
    loading.value = true
    await axios.get(`${window.employee_url}technicians`)
      .then(res => { technicians.value = res.data.payload })
      .finally(() => { loading.value = false })
  }

  return { technicians, loading, getTechnicians }
})
```

---

## `layouts/DefaultLayout.vue` — App Shell

```vue
<template>
  <v-app :class="$vuetify.theme.name == 'light' ? 'main-view' : ''">
    <nav>
      <app-bar />
    </nav>
    <main>
      <main-view />
    </main>
  </v-app>
</template>

<script setup>
import AppBar from './AppBar.vue'
import MainView from './MainView.vue'
</script>

<style scoped>
.main-view {
  background: #f5f5f5;
}
</style>
```

---

## `layouts/MainView.vue` — Router Outlet with Keep-Alive

```vue
<template>
  <v-main>
    <v-container fluid class="pa-6">
      <router-view v-slot="{ Component, route }">
        <keep-alive>
          <component :is="Component" v-if="route.meta.keepAlive" :key="route.name" />
        </keep-alive>
        <component :is="Component" v-if="!route.meta.keepAlive" :key="route.name" />
      </router-view>
    </v-container>
  </v-main>
</template>
```

---

## `layouts/AppBar.vue` — Navigation Drawer + Top Bar (Skeleton)

```vue
<template>
  <!-- Sidebar navigation drawer -->
  <v-navigation-drawer
    app
    :color="theme.global.name.value == 'light' ? 'primary' : ''"
    theme="dark"
    width="250"
    v-model:rail="rail_controller"
    style="border: none"
  >
    <v-img
      v-if="!rail_controller"
      src="/logos/white-logo.svg"
      width="160"
      style="margin: 20px 0 18px 16px"
    />

    <v-list style="background-color: transparent">
      <template v-for="section in menu_items" :key="section.heading">
        <v-list-subheader
          v-if="section.heading && !rail_controller && checkPermission(section.permission)"
          class="mt-4 mb-n1"
          style="font-size: 0.7rem; font-weight: bold; color: #60a5fa"
        >
          {{ section.heading }}
        </v-list-subheader>

        <v-list-item
          v-for="item in section.content"
          :key="item.value"
          :value="item.value"
          density="compact"
          v-show="checkPermission(item.permission)"
          :color="theme.global.name.value == 'light' ? '#60a5fa' : ''"
          @click="goTo(item.path)"
        >
          <template v-slot:prepend>
            <v-icon size="20" class="mr-n5">{{ item.icon }}</v-icon>
          </template>
          <v-list-item-subtitle>{{ item.title }}</v-list-item-subtitle>
        </v-list-item>
      </template>
    </v-list>
  </v-navigation-drawer>

  <!-- Top app bar -->
  <v-app-bar elevation="0">
    <template v-slot:prepend>
      <v-btn
        @click.stop="rail_controller = !rail_controller"
        icon="mdi-menu-open"
        :color="theme.global.name.value == 'light' ? 'accent' : ''"
      />
    </template>
    <template v-slot:append>
      <v-btn icon="mdi-brightness-4" @click="changeTheme()" />
      <v-btn icon>
        <v-icon>mdi-web-box</v-icon>
        <v-menu activator="parent">
          <v-list rounded="lg">
            <v-list-item
              v-for="lang in languages"
              :key="lang.value"
              :title="lang.title"
              @click="changeLanguage(lang.value)"
            />
          </v-list>
        </v-menu>
      </v-btn>
    </template>
  </v-app-bar>
</template>

<script setup>
import { ref, onMounted, watch } from 'vue'
import { useTheme } from 'vuetify'
import { useRouter } from 'vue-router'

const theme = useTheme()
const router = useRouter()
const rail_controller = ref(false)
const isTheme = ref(false)

const languages = [
  { title: 'EN', value: 'en' },
  { title: 'SW', value: 'sw' },
  { title: 'JP', value: 'jp' },
]

const checkPermission = (permission_type) => {
  if (!permission_type) return true
  const modules = JSON.parse(localStorage.getItem('user-permission') || '[]')
  return modules.some(item => item.permission.toLowerCase().includes(permission_type))
}

const changeTheme = () => {
  isTheme.value = !isTheme.value
  localStorage.setItem('THEME', isTheme.value.toString())
}

const changeLanguage = (lang) => {
  if (lang !== localStorage.getItem('selected_lang')) {
    localStorage.setItem('selected_lang', lang)
    window.location.reload()
  }
}

const goTo = (path) => router.push(path)

watch(isTheme, (val) => {
  theme.global.name.value = val ? 'dark' : 'light'
})

onMounted(() => {
  const saved = localStorage.getItem('THEME')
  if (saved !== null) isTheme.value = saved === 'true'
})

// menu_items: array of { heading, permission, content: [{ title, icon, path, value, permission }] }
const menu_items = ref([
  {
    content: [{
      title: 'Summary Board',
      icon: 'mdi-monitor-dashboard',
      path: '/summary-board',
      value: 'dashboard',
      permission: '',
    }],
  },
  {
    heading: 'CUSTOMER MANAGEMENT',
    permission: 'customermanagement',
    content: [
      { title: 'Subscription', icon: 'mdi-account-group', path: '/', value: 'subscription', permission: 'customermanagement' },
      { title: 'Instalment', icon: 'mdi-cash-fast', path: '/instalment-customer-list', value: 'instalment', permission: 'customermanagement' },
    ],
  },
])
</script>
```

---

## `router/index.js` — Routes + Auth Guard

```js
import { createRouter, createWebHistory } from 'vue-router'
import DefaultLayout from '@/layouts/DefaultLayout.vue'
import { apiAuth } from '@/composable/api-auth'
import { path } from '@/config/env'
import { jwtDecode } from 'jwt-decode'

// checkAuth: validates stored token; exchanges URL refresh token on first login
export const checkAuth = async (to, from, next) => {
  try {
    const queryString = window.location.search
    const hasRedirectToken = queryString && queryString.split('&')[0].replace('?redId=', '')

    if (hasRedirectToken) {
      const refreshToken = queryString.split('&')[0].replace('?redId=', '')
      await getToken({ refreshToken }).then((expiresAt) => {
        if (expiresAt * 1000 >= Date.now()) {
          next()
        } else {
          redirectToAuth(to)
        }
      })
    } else {
      const expiresAt = window.sessionStorage.getItem('expires_at')
      if (!expiresAt) { redirectToAuth(to); return }
      if (new Date(expiresAt * 1000) >= Date.now()) {
        next()
      } else {
        redirectToAuth(to)
      }
    }
  } catch {
    redirectToAuth(to)
  }
}

const redirectToAuth = (to) => {
  window.location.href = `${import.meta.env.VITE_APP_AUTH_PAGE_URL}?redirect=${window.location.host}${to.path}`
}

const getToken = async ({ refreshToken }) => {
  let expiresAt = 0
  await apiAuth.post(`${path.authentication}refresh-token`, { refresh_token: refreshToken })
    .then(res => {
      const { access_token, refresh_token, expires_at } = res.data.payload
      const decoded = jwtDecode(access_token)

      sessionStorage.setItem('access-token', access_token)
      sessionStorage.setItem('refresh-token', refresh_token)
      sessionStorage.setItem('expires_at', expires_at)
      sessionStorage.setItem('user-name', decoded.preferred_username)
      sessionStorage.setItem('user-id', decoded.employee_id)

      expiresAt = Number(expires_at)
      getUserPermissions(decoded.employee_id)
      getUserGroup(decoded.employee_id)
    })
    .catch(() => {
      sessionStorage.setItem('access-token', '')
      sessionStorage.setItem('refresh-token', '')
      sessionStorage.setItem('expires_at', '')
    })
  return expiresAt
}

const getUserPermissions = async (user_id) => {
  await apiAuth.post(`${path.payment_cron}general-info/get-user-permission`, { user_id })
    .then(res => localStorage.setItem('user-permission', JSON.stringify(res.data.payload)))
}

const getUserGroup = async (user_id) => {
  await apiAuth.post(`${path.payment_cron}general-info/get-user-groups`, { user_id })
    .then(res => sessionStorage.setItem('group', res.data.payload[0].name))
}

const router = createRouter({
  history: createWebHistory(import.meta.env.BASE_URL),
  routes: [
    {
      path: '/',
      component: DefaultLayout,
      beforeEnter: checkAuth,
      children: [
        {
          path: '/summary-board',
          name: 'SummaryBoard',
          component: () => import('@/views/SummaryBoard.vue'),
          meta: { keepAlive: true },
        },
        {
          path: '/subscription-customers',
          name: 'SubscriptionCustomers',
          component: () => import('@/views/CustomerManagement/SubscriptionCustomers.vue'),
        },
        {
          path: '/task-scheduling',
          name: 'TaskScheduling',
          component: () => import('@/views/TaskScheduling/ScheduledTasks.vue'),
        },
      ],
    },
  ],
})

export default router
```

---

## `data/CustomerManagement/Subscription.js` — Table Headers

```js
// Column definitions are static data — no functions, no reactive state
export const subscriptionHeaders = [
  { title: '#', key: 'index', sortable: false, width: '60px' },
  { title: 'Customer Name', key: 'full_name', sortable: true },
  { title: 'Phone', key: 'primary_phone', sortable: false },
  { title: 'Account Status', key: 'account_status', sortable: false, align: 'center' },
  { title: 'App Status', key: 'app_status', sortable: false, align: 'center' },
  { title: 'Payment Date', key: 'next_payment_date', sortable: false },
  { title: 'Created', key: 'created_at', sortable: false },
  { title: '', key: 'more', sortable: false, align: 'center' },
]
```

---

## `views/CustomerManagement/SubscriptionCustomers.vue` — Thin View

```vue
<template>
  <v-container>
    <page-header title="Subscription Customers" />

    <!-- Summary widgets -->
    <v-row class="mb-6">
      <v-col cols="12" md="3" v-for="card in summary_cards" :key="card.label">
        <widget-card :label="card.label" :value="card.value" :icon="card.icon" :color="card.color" />
      </v-col>
    </v-row>

    <!-- Table -->
    <v-card flat rounded="xl" class="border">
      <v-card-title class="d-flex justify-end pe-6 pt-4">
        <v-text-field
          v-model="search"
          label="Search"
          prepend-inner-icon="mdi-magnify"
          clearable
          single-line
          width="280"
        />
      </v-card-title>
      <v-divider />
      <v-data-table
        v-model:search="search"
        :headers="tableHeaders"
        :items="customers"
        :loading="loading"
        height="60vh"
        fixed-header
        items-per-page="25"
        hover
      >
        <template #loading>
          <v-skeleton-loader type="table-row@10" />
        </template>

        <template #[`item.account_status`]="{ item }">
          <v-chip
            size="small"
            :color="item.account_status === 'ACTIVE' ? 'green' : 'cancel'"
          >
            {{ item.account_status }}
          </v-chip>
        </template>

        <template #[`item.next_payment_date`]="{ item }">
          {{ item.next_payment_date ? formatDate(item.next_payment_date) : '-' }}
        </template>

        <template #[`item.more`]="{ item }">
          <v-menu>
            <template v-slot:activator="{ props }">
              <v-icon v-bind="props" color="accent">mdi-dots-horizontal-circle-outline</v-icon>
            </template>
            <v-list rounded="lg">
              <v-list-item title="View" prepend-icon="mdi-eye" @click="viewCustomer(item)" />
            </v-list>
          </v-menu>
        </template>
      </v-data-table>
    </v-card>
  </v-container>
</template>

<script setup>
import { ref, onMounted } from 'vue'
import { useRouter } from 'vue-router'
import { useUtilities } from '@/composable/util'
import { subscriptionHeaders } from '@/data/CustomerManagement/Subscription'

const router = useRouter()
const { customers, loading, getCustomers, formatDate } = useUtilities()

const tableHeaders = subscriptionHeaders
const search = ref('')

const summary_cards = ref([
  { label: 'Total', value: 0, icon: 'mdi-account-group', color: 'primary' },
  { label: 'Active', value: 0, icon: 'mdi-check-circle', color: 'green' },
])

const viewCustomer = (item) => router.push(`/customer/${item.customer_id}`)

onMounted(() => getCustomers())
</script>
```

---

## `components/Shared/SnackBar.vue` — Toast Notification

```vue
<template>
  <v-snackbar
    v-model="model"
    :color="responseType === 'success' ? 'green' : 'cancel'"
    :timeout="4000"
    location="bottom right"
    rounded="lg"
  >
    <v-icon class="mr-2">
      {{ responseType === 'success' ? 'mdi-check-circle' : 'mdi-alert-circle' }}
    </v-icon>
    {{ message }}

    <template #actions>
      <slot name="closeButton" />
    </template>
  </v-snackbar>
</template>

<script setup>
defineProps({
  responseType: { type: String, default: 'success' }, // 'success' | 'error'
  message: { type: String, default: '' },
})

const model = defineModel()
</script>
```

**Usage in a view or component:**

```vue
<snack-bar
  v-model="server_response.show"
  :response-type="server_response.response_type"
  :message="server_response.message"
>
  <template #closeButton>
    <v-btn variant="text" icon="mdi-close" size="small" @click="server_response.show = false" />
  </template>
</snack-bar>

<script setup>
const server_response = ref({ show: false, response_type: null, message: null })

// On success:
server_response.value = { show: true, response_type: 'success', message: 'Task deleted.' }

// On error:
server_response.value = { show: true, response_type: 'error', message: 'Something went wrong.' }
</script>
```

---

## `components/Shared/WidgetCard.vue` — Summary Card

```vue
<template>
  <v-card flat rounded="xl" class="border pa-4">
    <div class="d-flex align-center justify-space-between">
      <div>
        <p class="text-caption text-medium-emphasis mb-1">{{ label }}</p>
        <p class="text-h5 font-weight-bold">{{ value }}</p>
      </div>
      <v-avatar :color="color" size="48" rounded="lg">
        <v-icon :icon="icon" color="white" size="24" />
      </v-avatar>
    </div>
  </v-card>
</template>

<script setup>
defineProps({
  label: String,
  value: [String, Number],
  icon: { type: String, default: 'mdi-chart-bar' },
  color: { type: String, default: 'primary' },
})
</script>
```

---

## Module Layout — `layouts/TaskSchedulingLayout.vue`

```vue
<template>
  <v-app>
    <!-- Module-specific app bar -->
    <task-scheduling-app-bar />
    <v-main>
      <v-container fluid class="pa-6">
        <router-view />
      </v-container>
    </v-main>
  </v-app>
</template>

<script setup>
import TaskSchedulingAppBar from '@/pages/task-scheduling/TaskSchedulingAppBar.vue'
</script>
```

**Router registration:**

```js
{
  path: '/view-schedules',
  component: () => import('@/layouts/TaskSchedulingLayout.vue'),
  beforeEnter: checkAuth,
  children: [
    { path: '', component: () => import('@/pages/task-scheduling/ScheduledTasks.vue') },
    { path: 'create-task', component: () => import('@/pages/task-scheduling/CreateTask.vue') },
    { path: 'edit-task/:id', component: () => import('@/pages/task-scheduling/EditTask.vue') },
  ],
}
```

---

## Logout Pattern

```js
// In any component
const logout = () => {
  sessionStorage.clear()
  localStorage.removeItem('user-permission')
  window.location.href = import.meta.env.VITE_APP_AUTH_PAGE_URL
}
```

---

## Permission-Gated UI

```vue
<template>
  <!-- Show button only if user has 'create_customer' permission -->
  <v-btn
    v-if="permissions.create_customer"
    prepend-icon="mdi-account-plus"
    color="accent"
    @click="createCustomer"
  >
    Create Customer
  </v-btn>
</template>

<script setup>
import { computed } from 'vue'

const permissions = computed(() => {
  const modules = JSON.parse(localStorage.getItem('user-permission') || '[]')
  return {
    create_customer: modules.some(m => m.permission.toLowerCase().includes('createcustomer')),
    assign_pic: modules.some(m => m.permission.toLowerCase().includes('assignpic')),
  }
})
</script>
```

---

## `vite.config.js` — Path Alias

```js
import { defineConfig } from 'vite'
import vue from '@vitejs/plugin-vue'
import { fileURLToPath, URL } from 'node:url'

export default defineConfig({
  plugins: [vue()],
  resolve: {
    alias: {
      '@': fileURLToPath(new URL('./src', import.meta.url)),
    },
  },
})
```
