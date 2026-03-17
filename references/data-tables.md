# Data Tables & Vuetify Patterns

Patterns for `v-data-table` (client-side) and `v-data-table-server` (server-side pagination) used across both dashboard projects.

---

## Column Definitions (`data/` Directory)

Column header arrays are **static configuration** — not component state. They live in `src/data/[Domain]/[Feature].js` and are imported by the view.

```js
// data/TaskScheduling/ScheduledTasks.js
export const scheduledTaskHeaders = [
  { title: 'ID',                  key: 'id',                          sortable: false },
  { title: 'Technician',          key: 'employee.name',               sortable: false },
  { title: 'Status',              key: 'status',                      sortable: false },
  { title: 'AC Quantity',         key: 'taskWorks',                   sortable: false },
  { title: 'Task Category',       key: 'taskCategoryId',              sortable: false },
  { title: 'Created At',          key: 'createdAt',                   sortable: false },
  { title: 'First Visiting Date', key: 'customerAvailability',        sortable: false },
  { title: 'Customer Name',       key: 'customer',                    sortable: false },
  { title: 'Location',            key: 'location',                    sortable: false },
  { title: '',                    key: 'edit',   align: 'center',     sortable: false },
]
```

**Rules:**
- One file per domain/module. Group related tables in subdirectories.
- No functions or reactive state in data files — only plain objects.
- View imports the headers and passes them directly to `v-data-table`.

---

## Client-Side Table (`v-data-table`)

For data that loads once and is filtered/sorted in the browser.

```vue
<template>
  <v-card flat rounded="xl" class="border">
    <!-- Search bar -->
    <v-card-title class="d-flex justify-end pe-6">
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
      v-model:sort-by="sortBy"
      :headers="tableHeaders"
      :items="customers"
      :loading="loading"
      height="60vh"
      fixed-header
      hover
      show-select
      items-per-page="25"
      item-value="customer_id"
    >
      <!-- Skeleton rows while loading -->
      <template #loading>
        <v-skeleton-loader type="table-row@10" />
      </template>

      <!-- Status chip -->
      <template #[`item.account_status`]="{ item }">
        <v-chip
          size="small"
          :color="item.account_status === 'ACTIVE' ? 'green' : 'cancel'"
        >
          {{ item.account_status }}
        </v-chip>
      </template>

      <!-- Formatted date -->
      <template #[`item.created_at`]="{ item }">
        {{ item.created_at ? formatDate(item.created_at) : '-' }}
      </template>

      <!-- Row actions menu -->
      <template #[`item.more`]="{ item }">
        <v-menu>
          <template v-slot:activator="{ props }">
            <v-icon v-bind="props" color="accent">mdi-dots-horizontal-circle-outline</v-icon>
          </template>
          <v-list rounded="lg">
            <v-list-item title="View" prepend-icon="mdi-eye" @click="viewCustomer(item)" />
            <v-list-item title="Edit" prepend-icon="mdi-pencil" @click="editCustomer(item)" />
          </v-list>
        </v-menu>
      </template>
    </v-data-table>
  </v-card>
</template>

<script setup>
import { ref, onMounted } from 'vue'
import { useUtilities } from '@/composable/util'
import { subscriptionHeaders } from '@/data/CustomerManagement/Subscription'

const { customers, loading, getCustomers, formatDate } = useUtilities()
const tableHeaders = subscriptionHeaders
const search = ref('')
const sortBy = ref([{ key: 'customer_id', order: 'desc' }])

onMounted(() => getCustomers())
</script>
```

---

## Server-Side Table (`v-data-table-server`)

For large datasets — the server handles pagination, filtering, and sorting.

### Key differences from `v-data-table`

| Prop | Purpose |
|------|---------|
| `v-data-table-server` | Tells Vuetify this table drives pagination externally |
| `:items-length="total"` | Total record count from the server (for page count display) |
| `@update:options` | Fires when page/per-page/sort changes; triggers a new server fetch |
| `disable-sort` | Optional — disables column-header sort clicks if API doesn't support it |

### Complete Example

```vue
<template>
  <v-card flat rounded="xl" class="border">
    <!-- Filter bar -->
    <div class="d-flex flex-wrap align-center justify-space-between px-6 py-4">
      <v-text-field
        v-model="filter_params.customer_name"
        clearable
        prepend-inner-icon="mdi-magnify"
        placeholder="Search customer..."
        single-line
        width="250"
        @keyup.enter="fetchData"
        @click:clear="fetchData"
      />

      <!-- Column visibility toggle -->
      <v-menu :close-on-content-click="false">
        <template v-slot:activator="{ props }">
          <v-btn v-bind="props" prepend-icon="mdi-view-column" color="filter_btn" rounded="lg">
            Columns
          </v-btn>
        </template>
        <v-card flat width="240" rounded="lg" class="px-4 pt-3 mt-1">
          <v-checkbox
            v-for="col in table_headers"
            :key="col.key"
            v-model="col.visible"
            :label="col.title"
            density="compact"
            color="filter_btn"
          />
        </v-card>
      </v-menu>
    </div>

    <v-divider />

    <v-data-table-server
      hover
      disable-sort
      :headers="visible_headers"
      :items="tasks"
      :items-length="total_tasks"
      :loading="loading"
      :items-per-page-options="[10, 25, 50]"
      loading-text="Loading..."
      @update:options="options = $event"
      style="border-radius: 0"
      height="55vh"
    >
      <!-- Status chip -->
      <template #[`item.status`]="{ item }">
        <v-chip
          label size="small" class="font-weight-medium"
          :color="statusColor(item.status)"
        >
          {{ statusLabel(item.status) }}
        </v-chip>
      </template>

      <!-- Task category chip (uses Vuetify theme semantic colors) -->
      <template #[`item.taskCategoryId`]="{ item }">
        <v-chip
          label size="small" class="font-weight-medium"
          :color="categoryColor(item.taskCategoryId)"
        >
          {{ categoryLabel(item.taskCategoryId) }}
        </v-chip>
      </template>

      <!-- Formatted date with time sub-line -->
      <template #[`item.customerAvailability`]="{ item }">
        {{ item.customerAvailableTimeFrom
            ? moment(item.customerAvailableTimeFrom).format('LL')
            : '-' }}
        <br />
        <small style="color: #1e40af">
          {{ moment(item.customerAvailableTimeFrom).format('HH:mm') }} –
          {{ moment(item.customerAvailableTimeTo).format('HH:mm') }}
        </small>
      </template>

      <!-- Edit / Delete actions -->
      <template #[`item.edit`]="{ item }">
        <div class="d-flex ga-1">
          <v-btn variant="text" color="accent" prepend-icon="mdi-pencil" @click="editTask(item.id)">
            Edit
          </v-btn>
          <v-btn variant="text" color="cancel" prepend-icon="mdi-trash-can" @click="confirmDelete(item)">
            Delete
          </v-btn>
        </div>
      </template>
    </v-data-table-server>
  </v-card>
</template>

<script setup>
import { ref, computed, watch, inject } from 'vue'
import moment from 'moment'
import { useRouter } from 'vue-router'

const axios = inject('axios')
const router = useRouter()

// Table headers with per-column visibility toggle
const table_headers = ref([
  { title: 'ID',                  key: 'id',                    visible: true },
  { title: 'Technician',          key: 'employee.name',         visible: true },
  { title: 'Status',              key: 'status',                visible: true },
  { title: 'Task Category',       key: 'taskCategoryId',        visible: true },
  { title: 'First Visiting Date', key: 'customerAvailability',  visible: true },
  { title: 'Customer',            key: 'customer',              visible: true },
  { title: '',                    key: 'edit', align: 'center', visible: true },
])

const visible_headers = computed(() =>
  table_headers.value.filter(h => h.visible !== false)
)

// Server-side state
const tasks = ref([])
const total_tasks = ref(0)
const loading = ref(false)
const options = ref({})  // { page, itemsPerPage } set by @update:options

const filter_params = ref({
  customer_name: '',
})

async function fetchData() {
  loading.value = true
  const { page = 1, itemsPerPage = 10 } = options.value

  const url = `${window.tasks_scheduling}tasks`
    + `?page=${page}&per_page=${itemsPerPage}`
    + `&customer_name=${filter_params.value.customer_name ?? ''}`

  await axios.get(url)
    .then(res => {
      tasks.value = res.data.payload.data
      total_tasks.value = res.data.payload.meta.total
    })
    .finally(() => { loading.value = false })
}

// Refetch whenever Vuetify pagination controls fire
watch(options, () => fetchData())

// Helpers
const statusColor = (s) => ({ 'NOT-STARTED': 'cancel', 'WIP': 'yellow', 'DONE': 'green', 'RESCHEDULED': 'btn' }[s] ?? '')
const statusLabel = (s) => ({ 'NOT-STARTED': 'Not started', 'WIP': 'In progress', 'DONE': 'Done', 'RESCHEDULED': 'Rescheduled' }[s] ?? s)

const categoryColor = (id) => ({
  3: 'uninstallation_task', 4: 'repair_task', 5: 'installation_task',
  6: 'shifting_task', 7: 'replacement_task',
}[id] ?? '')
const categoryLabel = (id) => ({
  3: 'Uninstallation', 4: 'Repair', 5: 'Installation',
  6: 'Shifting', 7: 'Replacement',
}[id] ?? 'Unknown')

const editTask = (id) => router.push(`/edit-task/${id}`)
const confirmDelete = (item) => { /* open delete dialog */ }
</script>
```

---

## Date Range Filters with `v-date-picker`

```vue
<template>
  <!-- Preset selector -->
  <v-select
    v-model="selected_date"
    placeholder="Date"
    prepend-inner-icon="mdi-calendar-blank"
    :items="date_options"
    item-title="title"
    item-value="value"
    width="200"
    @update:model-value="handleDatePreset"
  />

  <!-- Custom from/to date pickers -->
  <template v-if="selected_date === 'custom'">
    <v-menu v-model="from_dialog" :close-on-content-click="false">
      <template v-slot:activator="{ props }">
        <v-text-field
          v-bind="props"
          v-model="from_display"
          placeholder="From"
          prepend-inner-icon="mdi-calendar-month"
          width="200"
          readonly
        />
      </template>
      <v-date-picker
        v-model="from_date"
        height="360"
        color="btn"
        hide-header
        @update:model-value="from_dialog = false"
      />
    </v-menu>

    <v-menu v-model="to_dialog" :close-on-content-click="false">
      <template v-slot:activator="{ props }">
        <v-text-field
          v-bind="props"
          v-model="to_display"
          placeholder="To"
          prepend-inner-icon="mdi-calendar-month"
          width="200"
          readonly
        />
      </template>
      <v-date-picker
        v-model="to_date"
        height="360"
        color="btn"
        hide-header
        @update:model-value="to_dialog = false"
      />
    </v-menu>

    <v-btn color="btn" size="small" @click="applyCustomRange">Apply</v-btn>
  </template>
</template>

<script setup>
import { ref, computed } from 'vue'
import moment from 'moment'

const selected_date = ref(null)
const from_date = ref(null)
const to_date = ref(null)
const from_dialog = ref(false)
const to_dialog = ref(false)

const from_display = computed(() =>
  from_date.value ? moment(from_date.value).format('yyyy-MM-DD') : null
)
const to_display = computed(() =>
  to_date.value ? moment(to_date.value).add(1, 'day').format('yyyy-MM-DD') : null
)

const date_options = [
  { title: 'Today',       value: 'today' },
  { title: 'This Week',   value: 'this_week' },
  { title: 'This Month',  value: 'this_month' },
  { title: 'Custom',      value: 'custom' },
]

const handleDatePreset = (value) => {
  const fmt = 'yyyy-MM-DD'
  const ranges = {
    today:      [moment().format(fmt), moment().format(fmt)],
    this_week:  [moment().startOf('isoWeek').format(fmt), moment().endOf('isoWeek').format(fmt)],
    this_month: [moment().startOf('month').format(fmt), moment().endOf('month').format(fmt)],
  }
  if (ranges[value]) {
    const [start, end] = ranges[value]
    emit('date-change', { start, end })
  }
}

const applyCustomRange = () => {
  if (from_display.value && to_display.value) {
    emit('date-change', { start: from_display.value, end: to_display.value })
  }
}

const emit = defineEmits(['date-change'])
</script>
```

---

## Vuetify Semantic Color Chips (Task Categories)

Use the theme colors registered in `plugins/vuetify.js` directly:

```vue
<!-- In a v-data-table slot -->
<template #[`item.taskCategoryId`]="{ item }">
  <v-chip
    label
    size="small"
    class="font-weight-medium"
    :color="categoryColorMap[item.taskCategoryId]"
  >
    <v-icon class="mr-1">{{ categoryIconMap[item.taskCategoryId] }}</v-icon>
    {{ categoryLabelMap[item.taskCategoryId] }}
  </v-chip>
</template>

<script setup>
const categoryColorMap = {
  3: 'uninstallation_task',
  4: 'repair_task',
  5: 'installation_task',
  6: 'shifting_task',
  7: 'replacement_task',
}

const categoryIconMap = {
  3: 'mdi-fan-off',
  4: 'mdi-tools',
  5: 'mdi-fan',
  6: 'mdi-forklift',
  7: 'mdi-forklift',
}

const categoryLabelMap = {
  3: 'Uninstallation',
  4: 'Repair',
  5: 'Installation',
  6: 'Shifting (Same)',
  7: 'Shifting (Different)',
}
</script>
```

---

## Delete Confirmation Dialog Pattern

```vue
<template>
  <!-- Trigger button in table row -->
  <v-btn variant="text" color="cancel" prepend-icon="mdi-trash-can" @click="openDelete(item)">
    Delete
  </v-btn>

  <!-- Full-screen loading overlay during delete -->
  <v-dialog v-model="isDeleting">
    <v-progress-circular size="70" width="7" color="btn" class="mx-auto" indeterminate />
  </v-dialog>

  <!-- Confirmation dialog -->
  <v-dialog v-model="delete_dialog" max-width="420">
    <v-card rounded="xl" class="pa-6">
      <h4 class="mb-4">Delete task?</h4>
      <p class="text-medium-emphasis mb-6">This action cannot be undone.</p>
      <div class="d-flex ga-3 justify-end">
        <v-btn variant="text" rounded="lg" @click="delete_dialog = false">Cancel</v-btn>
        <v-btn color="cancel" rounded="lg" @click="deleteTask">Confirm</v-btn>
      </div>
    </v-card>
  </v-dialog>
</template>

<script setup>
import { ref } from 'vue'
import { inject } from 'vue'

const axios = inject('axios')
const isDeleting = ref(false)
const delete_dialog = ref(false)
const delete_target = ref(null)

const openDelete = (item) => {
  delete_target.value = item
  delete_dialog.value = true
}

const deleteTask = async () => {
  isDeleting.value = true
  await axios.delete(`${window.tasks_scheduling}tasks/${delete_target.value.id}`)
    .then(() => {
      delete_dialog.value = false
      // refresh table
    })
    .finally(() => { isDeleting.value = false })
}
</script>
```

---

## Export Button Pattern

```vue
<template>
  <v-btn
    prepend-icon="mdi-file-export"
    color="filter_btn"
    rounded="lg"
    @click="exportTable"
  >
    Export CSV
  </v-btn>
</template>

<script setup>
import { useExportFile } from '@/composable/export-files'

const { downloadFiles } = useExportFile()

const exportTable = () => {
  downloadFiles(tasks.value, 'scheduled-tasks')
}
</script>
```

---

## Quick Reference: `v-data-table` vs `v-data-table-server`

| Feature | `v-data-table` | `v-data-table-server` |
|---------|---------------|----------------------|
| Data loading | All at once (client) | Page by page (server) |
| Pagination | Built-in, client-side | Driven by `@update:options` |
| Sorting | Automatic on columns | Must re-fetch from server |
| Search | `v-model:search` built-in | Manual — pass as query param |
| Total count | Derived from items array | `:items-length` required |
| When to use | < ~1000 rows, simple filter | Large datasets, complex filtering |
