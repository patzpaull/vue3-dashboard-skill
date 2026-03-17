# Authentication & Token Management

Both dashboards use JWT-based authentication managed by a central auth application. This app never handles login — it redirects to `VITE_APP_AUTH_PAGE_URL` and receives tokens back via URL query string or sessionStorage.

---

## Token Flow

```
1. User visits /any-route
2. checkAuth runs (beforeEnter guard)
3a. Token in sessionStorage + not expired → proceed
3b. Refresh token in URL (?redId=...) → exchange for new tokens → proceed
3c. No token / expired → redirect to VITE_APP_AUTH_PAGE_URL?redirect=<this-host><path>
4. Auth app authenticates the user
5. Auth app redirects back to this app with ?redId=<refresh_token>
6. checkAuth exchanges refresh token → stores access_token, refresh_token, expires_at
```

---

## checkAuth Navigation Guard

```js
// router/index.js
export const checkAuth = async (to, from, next) => {
  try {
    const queryString = window.location.search
    const hasRedirectToken =
      queryString && queryString.split('&')[0].replace('?redId=', '')

    if (hasRedirectToken) {
      // New login: exchange refresh token from URL
      const refreshToken = queryString.split('&')[0].replace('?redId=', '')
      await getToken({ refreshToken }).then((expiresAt) => {
        if (expiresAt * 1000 >= Date.now()) {
          next()
        } else {
          redirectToAuth(to)
        }
      })
    } else {
      // Returning user: check stored expiry
      const expiresAt = window.sessionStorage.getItem('expires_at')
      if (!expiresAt) {
        redirectToAuth(to)
        return
      }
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
```

---

## Token Exchange (`getToken`)

```js
const getToken = async ({ refreshToken }) => {
  const url = `${authentication_url}refresh-token`
  let expiresAt = 0

  await apiAuth.post(url, { refresh_token: refreshToken })
    .then((response) => {
      const { access_token, refresh_token, expires_at } = response.data.payload
      const decoded = jwtDecode(access_token)

      sessionStorage.setItem('access-token', access_token)
      sessionStorage.setItem('refresh-token', refresh_token)
      sessionStorage.setItem('expires_at', expires_at)
      sessionStorage.setItem('user-name', decoded.preferred_username)
      sessionStorage.setItem('user-id', decoded.employee_id)

      expiresAt = Number(expires_at)

      // Load permissions alongside the token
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
```

---

## Axios Request Interceptor (`composable/api-auth.js`)

The interceptor attaches auth headers on every request:

```js
import axios from 'axios'

const apiAuth = axios.create({
  baseURL: import.meta.env.VITE_APP_BASE_URL,
})

apiAuth.interceptors.request.use((config) => {
  // CRM API uses Basic Auth (legacy service)
  if (config.url.includes('/crm/api/')) {
    config.headers.Authorization = `Basic ${sessionStorage.getItem('old-token')}`
  } else {
    config.headers.Authorization = `Bearer ${sessionStorage.getItem('access-token')}`
  }
  return config
})

export { apiAuth }
```

**In the filter-dashboard**, the token is decrypted before use:

```js
import { storageEncryption } from '@/utils/SecureStorage'

const { decryptData } = storageEncryption()

axios.interceptors.request.use((config) => {
  if (config.url.includes('/crm/api/')) {
    config.headers.Authorization = `Basic U2hlZHJhY2s6bWlrdW5qb3lhbXdpbGkwNA==`
  } else {
    const token = decryptData(sessionStorage.getItem('access-token'))
    config.headers.Authorization = `Bearer ${token}`
  }
  return config
})
```

---

## Encrypted Token Storage (Filter Dashboard Only)

The filter dashboard AES-encrypts tokens before writing to `sessionStorage`:

```js
// utils/SecureStorage.js
import CryptoJS from 'crypto-js'

const SECRET_KEY = 'baridibaridi_secret'

export const storageEncryption = () => {
  const encryptData = (data) =>
    CryptoJS.AES.encrypt(JSON.stringify(data), SECRET_KEY).toString()

  const decryptData = (data) => {
    const bytes = CryptoJS.AES.decrypt(data, SECRET_KEY)
    return JSON.parse(bytes.toString(CryptoJS.enc.Utf8))
  }

  return { encryptData, decryptData }
}
```

Usage:

```js
const { encryptData, decryptData } = storageEncryption()

// On token receive:
sessionStorage.setItem('access-token', encryptData(access_token))

// On token read:
const token = decryptData(sessionStorage.getItem('access-token'))
```

---

## SessionStorage Keys

| Key | Value | Notes |
|-----|-------|-------|
| `access-token` | JWT access token | Plain (dashboard-app) or AES encrypted (filter-dashboard) |
| `refresh-token` | JWT refresh token | Plain or AES encrypted |
| `expires_at` | Unix timestamp (seconds) | Always plain |
| `user-name` | Username from JWT `preferred_username` | Plain |
| `user-id` | Employee ID from JWT | Plain |
| `group` | User's permission group name | Plain |
| `old-token` | Base64 Basic Auth credential | Plain, used for CRM API |

---

## User Permissions

After token exchange, two additional calls load permissions:

```js
const getUserPermissions = async (user_id) => {
  await apiAuth.post(`${path.payment_cron}general-info/get-user-permission`, { user_id })
    .then(res => localStorage.setItem('user-permission', JSON.stringify(res.data.payload)))
}

const getUserGroup = async (user_id) => {
  await apiAuth.post(`${path.payment_cron}general-info/get-user-groups`, { user_id })
    .then(res => sessionStorage.setItem('group', res.data.payload[0].name))
}
```

Permissions stored in `localStorage` (persist across tabs); group in `sessionStorage`.

---

## Logout Pattern

Clear all auth state and redirect to the auth app:

```js
const logout = () => {
  sessionStorage.clear()
  localStorage.removeItem('user-permission')
  window.location.href = import.meta.env.VITE_APP_AUTH_PAGE_URL
}
```

---

## Auto Token Refresh (NavigationBar)

The navigation bar component polls token validity every second and refreshes proactively:

```js
// NavigationBar.vue
onMounted(() => {
  setInterval(async () => {
    const expiresAt = sessionStorage.getItem('expires_at')
    if (expiresAt && new Date(expiresAt * 1000) < Date.now()) {
      const refreshToken = sessionStorage.getItem('refresh-token')
      await getToken({ refreshToken })
    }
  }, 1000)
})
```

This ensures the token is refreshed before the user hits an API endpoint with an expired token.
