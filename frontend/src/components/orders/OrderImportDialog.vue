<script setup lang="ts">
import { computed, onMounted, ref, watch } from 'vue'
import AppIcon from '@/components/AppIcon.vue'
import {
  manageOrders,
  money,
  ordersRequest,
  totalCents,
  type ListSummary,
  type OrderAction,
  type OrderList,
} from '@/lib/orders'

const props = defineProps<{ destination: OrderList; busy: boolean; error: string }>()
const emit = defineEmits<{
  save: [command: OrderAction]
  close: []
  resetError: []
  refresh: []
}>()
const dialog = ref<HTMLDialogElement>()
const lists = ref<ListSummary[]>([])
const sourceId = ref('')
const source = ref<OrderList>()
const scope = ref('all')
const loading = ref(true)
const loadError = ref('')

onMounted(async () => {
  dialog.value?.showModal()
  try {
    const data = await ordersRequest<{ lists: ListSummary[] }>('/lists')
    lists.value = data.lists.filter((l) => l.id !== props.destination.id)
  } catch (e) {
    loadError.value = e instanceof Error ? e.message : 'Could not load order lists.'
  } finally {
    loading.value = false
  }
})

watch(sourceId, async (id, _, onCleanup) => {
  const controller = new AbortController()
  onCleanup(() => controller.abort())
  emit('resetError')
  loadError.value = ''
  source.value = undefined
  scope.value = 'all'
  loading.value = true
  try {
    const data = await ordersRequest<{ list: OrderList }>(`/lists/${id}`, {
      signal: controller.signal,
    })
    if (!controller.signal.aborted) source.value = data.list
  } catch (e) {
    if (!controller.signal.aborted)
      loadError.value = e instanceof Error ? e.message : 'Could not load this list.'
  } finally {
    if (!controller.signal.aborted) loading.value = false
  }
})

const parts = computed(
  () =>
    source.value?.content.parts.filter(
      (p) => scope.value === 'all' || p.categoryId === scope.value,
    ) ?? [],
)
const newCategories = computed(
  () =>
    source.value?.content.categories.filter(
      (c) =>
        (scope.value === 'all' || c.id === scope.value) &&
        !props.destination.content.categories.some(
          (d) => d.name.toLowerCase() === c.name.toLowerCase(),
        ),
    ) ?? [],
)
const warning = computed(() => {
  const { categories, parts: current } = props.destination.content
  if (!parts.value.length && !newCategories.value.length)
    return 'No parts or new categories to import.'
  if (newCategories.value.length && !manageOrders.value)
    return 'An order admin must create the missing categories first.'
  if (categories.length + newCategories.value.length > 100)
    return 'This would exceed the limit of 100 categories.'
  if (current.length + parts.value.length > 1000)
    return 'This would exceed the limit of 1,000 part lines.'
  return ''
})

function save() {
  if (!source.value || props.busy || warning.value || props.error) return
  emit('save', {
    action: 'import_parts',
    sourceListId: source.value.id,
    sourceVersion: source.value.version,
    sourceCategoryId: scope.value === 'all' ? undefined : scope.value,
  })
}
</script>

<template>
  <dialog
    ref="dialog"
    class="image-dialog"
    aria-label="Import parts"
    @close="emit('close')"
    @cancel="busy && $event.preventDefault()"
  >
    <form @submit.prevent="save">
      <div class="dialog-heading">
        <h2>Import parts</h2>
        <button
          type="button"
          class="icon-button"
          aria-label="Close import"
          :disabled="busy"
          @click="dialog?.close()"
        >
          <AppIcon name="close" />
        </button>
      </div>
      <p class="muted">
        Add copies to <strong>{{ destination.name }}</strong>. The original list stays unchanged.
      </p>
      <fieldset class="editor-fields" :disabled="busy">
        <label v-if="lists.length" class="form-field"
          >Source list
          <select v-model="sourceId" required>
            <option disabled value="">Choose an order list</option>
            <option v-for="l in lists" :key="l.id" :value="l.id">
              {{ l.name }} · {{ l.status }} · {{ l.partCount }}
              {{ l.partCount === 1 ? 'line' : 'lines' }}
            </option>
          </select>
        </label>
        <p v-if="loading" role="status" class="hint">Loading…</p>
        <p v-else-if="loadError" role="alert" class="error">{{ loadError }}</p>
        <p v-else-if="!lists.length" class="info-panel">
          There are no other order lists to import from.
        </p>
        <template v-if="source">
          <label class="form-field"
            >What to import
            <select v-model="scope" @change="emit('resetError')">
              <option value="all">Whole list</option>
              <option v-for="c in source.content.categories" :key="c.id" :value="c.id">
                {{ c.name }}
              </option>
              <option v-if="source.content.parts.some((p) => !p.categoryId)" value="">
                Uncategorized
              </option>
            </select>
          </label>
          <div class="order-estimate" role="status">
            <span>{{ parts.length }} part {{ parts.length === 1 ? 'line' : 'lines' }}</span>
            <strong>{{ money(totalCents(parts)) }}</strong>
          </div>
          <p v-if="newCategories.length" class="field-help">
            {{ manageOrders ? 'New categories' : 'Missing categories' }} ·
            {{ newCategories.map((c) => c.name).join(', ') }}
          </p>
          <p v-if="warning" class="error" role="alert">{{ warning }}</p>
          <p v-else class="field-help">
            Parts go into matching categories as new lines, including duplicates. Requests and
            ordered checkmarks stay on the original list.
          </p>
        </template>
      </fieldset>
      <p v-if="error" class="error" role="alert">{{ error }}</p>
      <div class="dialog-actions">
        <button type="button" class="button secondary" :disabled="busy" @click="dialog?.close()">
          Cancel
        </button>
        <button v-if="error" type="button" class="button secondary" @click="emit('refresh')">
          Refresh list
        </button>
        <button v-else class="button primary" :disabled="busy || !source || !!warning">
          {{ busy ? 'Importing…' : 'Import parts' }}
        </button>
      </div>
    </form>
  </dialog>
</template>

<style scoped>
p {
  overflow-wrap: anywhere;
}
.field-help {
  font-size: 0.8rem;
  color: #53617a;
}
</style>
