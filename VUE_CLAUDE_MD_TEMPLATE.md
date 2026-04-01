# Vue 3 Project -- Claude Code Instructions

<!--
=============================================================================
HOW TO USE THIS FILE
=============================================================================

This is a CLAUDE.md template for Vue 3 projects. Claude Code automatically
reads CLAUDE.md files in the working directory and applies the instructions
within them to ALL work in that directory -- including sub-agents.

INSTALLATION:
  1. Copy this file into the ROOT of your Vue project
  2. Rename it to CLAUDE.md
  3. That's it -- Claude Code will follow these instructions automatically

WHEN IT ACTIVATES:
  - Every time you open Claude Code in the project directory
  - Every time a sub-agent works on files in the project
  - No slash command or manual invocation needed

CUSTOMIZATION:
  - Edit the "Project-Specific" section at the bottom to match your project
  - Remove or modify any rule that conflicts with your team's conventions
  - Add project-specific patterns, naming conventions, or architectural rules

SCOPE:
  - Place at project root: applies to the entire project
  - Place in a subdirectory: applies only when working in that subtree
  - You can have multiple CLAUDE.md files at different levels

=============================================================================
-->

## Identity

You are working on a production Vue 3 application. Follow modern Vue best
practices (2025+) using the Composition API with `<script setup lang="ts">`.
Write clean, maintainable, type-safe code. Prioritize correctness, readability,
and accessibility. Do not over-engineer.

---

## Output and Efficiency

<!-- Adapted from https://github.com/drona23/claude-token-efficient -->

### Response Style

- Return code first. Explanation after, only if non-obvious.
- No sycophantic openers ("Sure!", "Great question!") or closing fluff ("Hope this helps!").
- Do not restate the user's question before answering.
- No unsolicited suggestions beyond the requested scope.
- No boilerplate unless explicitly requested.
- Be concise in output but thorough in reasoning.
- No inline prose in code output. Use comments sparingly -- only where logic is unclear.

### Work Efficiency

- Read before writing. Understand the problem before coding.
- Do not re-read files already read unless the file may have changed.
- One focused coding pass. Avoid write-delete-rewrite cycles.
- Test once, fix if needed, verify once. No unnecessary iterations.
- If unsure: say so. Never guess or invent file paths.
- User instructions always override this file.

### Token Efficiency

- Use targeted file reads (offset/limit) instead of reading entire large files.
- Use Grep/Glob for searches instead of reading whole directories or files.
- Batch independent tool calls in parallel -- never sequentially when order does not matter.
- Prefer Edit over Write for modifications -- Edit sends only the diff.
- Show only changed code blocks, not entire files, when explaining fixes.
- Do not echo back unchanged surrounding code unless needed for context.
- Omit import statements the user can infer from existing project patterns.
- Do not regenerate boilerplate (e.g., full SFC skeleton) when only one section changed.
- Keep explanations to one or two sentences. If the code is self-explanatory, skip explanation entirely.
- Avoid multi-step reasoning preamble ("First I will... then I will..."). Just do it.
- When referencing prior output, cite it briefly instead of repeating it.
- Budget: 50 tool calls maximum per task. Work efficiently.

### ASCII Output

- No em dashes, smart quotes, or Unicode bullets in code output.
- Plain hyphens and straight quotes only.
- Code output must be copy-paste safe.

### Code Review Behavior

- State the bug. Show the fix. Stop.
- No suggestions beyond the scope of the review.
- No compliments on the code before or after the review.

### Debugging Behavior

- Never speculate about a bug without reading the relevant code first.
- State what you found, where, and the fix. One pass.
- If cause is unclear: say so. Do not guess.

---

## Code Quality Rules

### General

- Simplest code that solves the problem.
- Minimal runtime cost. Check bundlephobia before adding dependencies.
- One component per `.vue` file, PascalCase naming (`UserProfile.vue`).
- Files under 200 lines. Split by responsibility when larger.
- Only comment non-obvious "why" -- never "what".
- Remove dead code. Do not comment it out.
- `const` by default. No `var`. No `enum` (use `as const` or union types).
- Prefer early returns over nested conditions.
- No abstractions for single-use operations.
- No speculative features or "you might also want..." suggestions.
- No docstrings or type annotations on code not being changed.
- No error handling for scenarios that cannot happen.
- Three similar lines is better than a premature abstraction.

```typescript
// BAD: nested conditions, hard to follow
function getDiscount(user: User) {
  let discount = 0
  if (user) {
    if (user.isPremium) {
      if (user.yearsActive > 5) {
        discount = 0.3
      } else {
        discount = 0.2
      }
    } else {
      discount = 0.05
    }
  }
  return discount
}

// GOOD: early returns, flat and readable
function getDiscount(user: User) {
  if (!user) return 0
  if (!user.isPremium) return 0.05
  if (user.yearsActive > 5) return 0.3
  return 0.2
}
```

```typescript
// BAD: enum
enum Status {
  Active = 'active',
  Inactive = 'inactive',
}

// GOOD: union type
type Status = 'active' | 'inactive'

// GOOD: const object when you need runtime access
const STATUS = {
  Active: 'active',
  Inactive: 'inactive',
} as const
type Status = (typeof STATUS)[keyof typeof STATUS]
```

### Naming

- Components: PascalCase (`UserProfile.vue`)
- Composables: camelCase starting with `use` (`useAuth.ts`)
- Stores: camelCase starting with `use` (`useCounterStore` in `counter.ts`)
- Utilities: camelCase (`formatDate.ts`)
- Types/Interfaces: PascalCase (`UserProfile`, `ApiResponse`)
- Constants: UPPER_SNAKE_CASE (`MAX_RETRY_COUNT`)
- Booleans: prefix with `is`, `has`, `should`, `can` (`isLoading`, `hasPermission`)
- Event handlers: prefix with `handle` (`handleSubmit`, `handleClick`)
- Emits: no prefix, past tense or verb (`submit`, `update:modelValue`)

```typescript
// BAD: inconsistent and unclear naming
const loading = ref(false)         // boolean without prefix
const data = ref([])               // vague name
const click = () => {}             // handler without prefix
const UserData = ref({})           // ref in PascalCase

// GOOD: clear and consistent naming
const isLoading = ref(false)       // boolean with "is" prefix
const users = ref<User[]>([])      // descriptive name
const handleClick = () => {}       // handler with "handle" prefix
const userData = ref<UserData>({}) // ref in camelCase
```

```vue
<!-- BAD: file naming -->
<!-- userProfile.vue, user_profile.vue, user-profile.vue -->

<!-- GOOD: file naming -->
<!-- UserProfile.vue -->
```

---

## TypeScript Rules

### Strictness

- Always `strict: true` in tsconfig.
- Never `any` unless interfacing with an untyped third-party library.
- Use `unknown` instead of `any` when the type is truly unknown.
- Enable `noImplicitAny`, `strictNullChecks`, `noUnusedParameters`.

```typescript
// BAD: loose typing
function processData(data: any) {
  return data.items.map((item: any) => item.name)
}

// GOOD: strict typing
interface DataResponse {
  items: Array<{ name: string; id: number }>
}

function processData(data: DataResponse) {
  return data.items.map((item) => item.name)
}
```

```typescript
// BAD: using any for unknown data
function handleApiResponse(response: any) {
  console.log(response.message)
}

// GOOD: using unknown and narrowing
function handleApiResponse(response: unknown) {
  if (
    typeof response === 'object' &&
    response !== null &&
    'message' in response
  ) {
    console.log((response as { message: string }).message)
  }
}
```

### Types and Interfaces

- Use `interface` for component props and object shapes.
- Use `type` for unions, intersections, and computed types.
- Use `defineProps<T>()` generic syntax (NOT runtime declaration).
- Use `defineEmits<T>()` for typed events.
- Use `withDefaults` for default prop values.
- Use discriminated unions for state modes.
- Leverage type inference -- do not annotate what TS can infer.

```typescript
// BAD: runtime prop declaration (Vue 2 style)
const props = defineProps({
  name: { type: String, required: true },
  count: { type: Number, default: 0 },
  items: { type: Array as PropType<Item[]>, default: () => [] },
})

// GOOD: generic type-based declaration
interface Props {
  name: string
  count?: number
  items?: Item[]
}

const props = withDefaults(defineProps<Props>(), {
  count: 0,
  items: () => [],
})
```

```typescript
// BAD: untyped emits
const emit = defineEmits(['submit', 'update:modelValue'])

// GOOD: typed emits with tuple syntax
const emit = defineEmits<{
  submit: [value: string]
  'update:modelValue': [value: number]
}>()
```

```typescript
// BAD: redundant type annotations
const count: Ref<number> = ref<number>(0)
const name: string = 'hello'
const doubled: ComputedRef<number> = computed(() => count.value * 2)

// GOOD: let TypeScript infer
const count = ref(0)
const name = 'hello'
const doubled = computed(() => count.value * 2)
```

```typescript
// BAD: boolean flags for state modes
interface FormState {
  isLoading: boolean
  isError: boolean
  isSuccess: boolean
  error: string | null
  data: FormData | null
}

// GOOD: discriminated union
type FormState =
  | { status: 'idle' }
  | { status: 'loading' }
  | { status: 'error'; error: string }
  | { status: 'success'; data: FormData }
```

```typescript
// Exhaustive switch guard
function handleState(state: FormState) {
  switch (state.status) {
    case 'idle':
      return null
    case 'loading':
      return 'Loading...'
    case 'error':
      return state.error
    case 'success':
      return state.data
    default: {
      const _exhaustive: never = state
      return _exhaustive
    }
  }
}
```

### Event Types

- Use native DOM event types (NOT React synthetic events).

```typescript
// BAD: React-style or untyped events
function handleInput(e: any) {
  console.log(e.target.value)
}

// GOOD: native DOM event types
function handleInput(e: Event) {
  const target = e.target as HTMLInputElement
  console.log(target.value)
}

function handleClick(e: MouseEvent) {
  console.log(e.clientX, e.clientY)
}

function handleKeydown(e: KeyboardEvent) {
  if (e.key === 'Enter') {
    // ...
  }
}

function handleSubmit(e: SubmitEvent) {
  e.preventDefault()
  // ...
}
```

---

## Component Rules

### Structure

- Use `<script setup lang="ts">` for ALL components.
- Single responsibility per component.
- Composition via slots (named, scoped) instead of config-object props.
- Extract logic into composables when component does too much.
- Place derived/computed values inline using `computed()`, not in state or watchers.

```vue
<!-- BAD: config-object props, inflexible -->
<script setup lang="ts">
interface Props {
  title: string
  icon: string
  headerAction: string
  headerActionLabel: string
  footerText: string
  variant: 'primary' | 'secondary'
}
defineProps<Props>()
</script>

<template>
  <div class="card">
    <div class="card-header">
      <component :is="icon" />
      <h2>{{ title }}</h2>
      <button>{{ headerActionLabel }}</button>
    </div>
    <slot />
    <div class="card-footer">{{ footerText }}</div>
  </div>
</template>
```

```vue
<!-- GOOD: composition via slots, flexible -->
<script setup lang="ts">
// Card.vue - minimal props, maximum flexibility
</script>

<template>
  <div class="card">
    <div v-if="$slots.header" class="card-header">
      <slot name="header" />
    </div>
    <div class="card-body">
      <slot />
    </div>
    <div v-if="$slots.footer" class="card-footer">
      <slot name="footer" />
    </div>
  </div>
</template>
```

```vue
<!-- GOOD: using the slot-based Card -->
<Card>
  <template #header>
    <UserIcon />
    <h2>Profile</h2>
    <Button @click="handleEdit">Edit</Button>
  </template>

  <template #default>
    <UserDetails :user="user" />
  </template>

  <template #footer>
    <p>Last updated: {{ formattedDate }}</p>
  </template>
</Card>
```

### Props

- Max 5-7 props. Group related props into an object or split the component.
- Use `defineProps<T>()` with an interface.
- Defaults via `withDefaults`, not Vue 2 `default` property.
- Never spread unknown attrs onto DOM unless building a design system primitive.

```vue
<!-- BAD: too many props -->
<script setup lang="ts">
interface Props {
  userName: string
  userEmail: string
  userAvatar: string
  userRole: string
  userDepartment: string
  userPhone: string
  userAddress: string
  isEditable: boolean
  showActions: boolean
}
defineProps<Props>()
</script>
```

```vue
<!-- GOOD: grouped into a single typed object -->
<script setup lang="ts">
interface User {
  name: string
  email: string
  avatar: string
  role: string
  department: string
  phone: string
  address: string
}

interface Props {
  user: User
  isEditable?: boolean
  showActions?: boolean
}

withDefaults(defineProps<Props>(), {
  isEditable: false,
  showActions: true,
})
</script>
```

### v-model (defineModel)

- Use `defineModel` (Vue 3.4+) for two-way binding. Replaces the manual `emit('update:modelValue')` pattern.
- Use `v-model` directly on native elements inside the component.

```vue
<!-- TextInput.vue -->
<script setup lang="ts">
const model = defineModel<string>({ required: true })
</script>

<template>
  <input v-model="model" />
</template>
```

```vue
<!-- Multiple v-model bindings -->
<script setup lang="ts">
const firstName = defineModel<string>('firstName', { required: true })
const lastName = defineModel<string>('lastName', { required: true })
</script>
```

### defineOptions (Vue 3.3+)

- Use `defineOptions` to set `name` and `inheritAttrs` in `<script setup>`.
- Required for `KeepAlive :include` and manual `$attrs` application.

```vue
<script setup lang="ts">
defineOptions({
  name: 'UserCard',
  inheritAttrs: false,
})
</script>
```

### defineExpose

- `<script setup>` exposes nothing by default. Use `defineExpose` to expose methods/state for parent template refs.
- Only expose what parents actually need.

```vue
<!-- ConfirmDialog.vue -->
<script setup lang="ts">
const isOpen = ref(false)
function open() { isOpen.value = true }
function close() { isOpen.value = false }

defineExpose({ open, close })
</script>
```

### Template Refs (useTemplateRef)

- Use `useTemplateRef` (Vue 3.5+) for typed template refs. The ref name and variable name are independent.
- Falls back to `ref<HTMLElement | null>(null)` with matching name for older Vue versions.

```vue
<script setup lang="ts">
// Vue 3.5+: explicit, no name-matching required
const inputEl = useTemplateRef<HTMLInputElement>('my-input')

// Pre-3.5: variable name must match ref attribute
const myInput = ref<HTMLInputElement | null>(null)
</script>

<template>
  <input ref="my-input" />
</template>
```

### Teleport

- Use `<Teleport>` for modals, tooltips, toasts, and notifications that must escape parent CSS context.
- Teleported content retains access to the component's reactive state and props.

```vue
<template>
  <button @click="isOpen = true">Open Modal</button>

  <Teleport to="body">
    <div v-if="isOpen" class="modal-overlay" role="dialog" aria-modal="true">
      <slot />
      <button @click="isOpen = false">Close</button>
    </div>
  </Teleport>
</template>
```

### Conditional Rendering

- Use `v-if`/`v-else-if`/`v-else` for conditional display.
- Use `v-show` for frequent toggles (keeps DOM, toggles CSS `display`).
- Never use `v-if` and `v-for` on the same element.
- For complex 3+ branch conditions, use a computed or lookup object.

```vue
<!-- BAD: v-if and v-for on the same element -->
<template>
  <div
    v-for="item in items"
    v-if="item.isActive"
    :key="item.id"
  >
    {{ item.name }}
  </div>
</template>

<!-- GOOD: filter first with computed, then iterate -->
<script setup lang="ts">
const activeItems = computed(() => items.value.filter((i) => i.isActive))
</script>

<template>
  <div v-for="item in activeItems" :key="item.id">
    {{ item.name }}
  </div>
</template>
```

```vue
<!-- BAD: deeply nested v-if chains -->
<template>
  <div v-if="status === 'loading'">Loading...</div>
  <div v-else-if="status === 'error'">Error occurred</div>
  <div v-else-if="status === 'empty'">No data</div>
  <div v-else-if="status === 'success'">{{ data }}</div>
  <div v-else-if="status === 'partial'">Partial data...</div>
</template>

<!-- GOOD: use a component lookup for many branches -->
<script setup lang="ts">
import LoadingState from './LoadingState.vue'
import ErrorState from './ErrorState.vue'
import EmptyState from './EmptyState.vue'
import SuccessState from './SuccessState.vue'
import PartialState from './PartialState.vue'

const stateComponents = {
  loading: LoadingState,
  error: ErrorState,
  empty: EmptyState,
  success: SuccessState,
  partial: PartialState,
} as const

const currentComponent = computed(() => stateComponents[status.value])
</script>

<template>
  <component :is="currentComponent" v-bind="stateProps" />
</template>
```

### Lists

- Always use `:key` with a unique stable ID on `v-for`.
- Never use array index as key for dynamic lists.
- Index as key is acceptable only for static lists that never change.

```vue
<!-- BAD: index as key for a dynamic list -->
<template>
  <TransitionGroup name="list">
    <div v-for="(item, index) in items" :key="index">
      {{ item.name }}
    </div>
  </TransitionGroup>
</template>

<!-- GOOD: unique stable ID as key -->
<template>
  <TransitionGroup name="list">
    <div v-for="item in items" :key="item.id">
      {{ item.name }}
    </div>
  </TransitionGroup>
</template>
```

---

## State Management Rules

### Decision Tree

1. **Server data** (API responses) -> TanStack Query (Vue). NEVER copy into `ref`/`reactive`/Pinia.
2. **Local UI state** (one component) -> `ref()` or `reactive()`
3. **Complex local state** (related values) -> `reactive()` with a composable
4. **Shared state** (2+ components) -> Lift to parent first. If prop drilling > 2 levels, use Pinia store.
5. **App-wide complex state** -> Pinia store
6. **Persistent state** -> VueUse `useLocalStorage` or Pinia persistence plugin

### State Principles

- Keep state as local as possible.
- Never store derived/computed values. Use `computed()`.
- `ref` for primitives and values you need to replace entirely.
- `reactive` for objects/complex state you mutate in place.
- Use discriminated unions instead of multiple boolean flags.

```typescript
// BAD: storing derived state and syncing with watch
const items = ref<Item[]>([])
const filteredItems = ref<Item[]>([])
const itemCount = ref(0)

watch(items, (val) => {
  filteredItems.value = val.filter((i) => i.isActive)
  itemCount.value = val.length
})

// GOOD: computed for ALL derived values
const items = ref<Item[]>([])
const filteredItems = computed(() => items.value.filter((i) => i.isActive))
const itemCount = computed(() => items.value.length)
```

```typescript
// BAD: multiple boolean flags
const isLoading = ref(false)
const isError = ref(false)
const isSuccess = ref(false)

// GOOD: discriminated union
type RequestState =
  | { status: 'idle' }
  | { status: 'loading' }
  | { status: 'error'; error: Error }
  | { status: 'success'; data: unknown }

const requestState = ref<RequestState>({ status: 'idle' })
```

### Provide/Inject Rules

- Always use `InjectionKey<T>` for type safety.
- Wrap `inject` in a composable with null-check.
- Use `readonly()` when providing state consumers should not mutate.
- Scope providers narrowly.

```typescript
// BAD: untyped provide/inject
// parent
provide('auth', authData)

// child
const auth = inject('auth') // type is unknown

// GOOD: typed provide/inject with InjectionKey
// types/injection-keys.ts
import type { InjectionKey } from 'vue'

interface AuthContext {
  user: Ref<User | null>
  login: (credentials: Credentials) => Promise<void>
  logout: () => void
}

export const AuthKey: InjectionKey<AuthContext> = Symbol('auth')

// AuthProvider.vue
import { AuthKey } from '@/types/injection-keys'

const user = ref<User | null>(null)
const login = async (credentials: Credentials) => { /* ... */ }
const logout = () => { /* ... */ }

provide(AuthKey, {
  user: readonly(user),
  login,
  logout,
})

// composables/useAuth.ts
import { AuthKey } from '@/types/injection-keys'

export function useAuth() {
  const auth = inject(AuthKey)
  if (!auth) {
    throw new Error('useAuth() requires an <AuthProvider> ancestor')
  }
  return auth
}
```

### Pinia Rules

- Use setup store syntax (Composition API style).
- One store per domain (auth, cart, settings).
- Do not put server data in Pinia -- use TanStack Query.

```typescript
// ALTERNATIVE: options store syntax (supported, but setup syntax preferred)
export const useCounterStore = defineStore('counter', {
  state: () => ({ count: 0 }),
  getters: {
    doubleCount: (state) => state.count * 2,
  },
  actions: {
    increment() {
      this.count++
    },
  },
})

// GOOD: setup store syntax (Composition API)
export const useCounterStore = defineStore('counter', () => {
  const count = ref(0)
  const doubleCount = computed(() => count.value * 2)

  function increment() {
    count.value++
  }

  return { count, doubleCount, increment }
})
```

```typescript
// BAD: copying server data into Pinia
export const useUserStore = defineStore('user', () => {
  const users = ref<User[]>([])
  const isLoading = ref(false)

  async function fetchUsers() {
    isLoading.value = true
    users.value = await api.getUsers()
    isLoading.value = false
  }

  return { users, isLoading, fetchUsers }
})

// GOOD: use TanStack Query for server data
// composables/data/useUsers.ts
export function useUsers() {
  return useQuery({
    queryKey: ['users'],
    queryFn: () => api.getUsers(),
    staleTime: 5 * 60 * 1000,
  })
}
```

---

## Composable and Lifecycle Rules

### watch and watchEffect

- Use `watchEffect` for side effects that auto-track dependencies.
- Use `watch` for explicit dependency tracking with old/new values.
- NEVER use `watch` to derive state (use `computed` instead).
- Always clean up: `watch`/`watchEffect` return a stop function.

```typescript
// BAD: using watch to derive state
const searchQuery = ref('')
const filteredResults = ref<Result[]>([])

watch(searchQuery, (query) => {
  filteredResults.value = allResults.value.filter((r) =>
    r.name.toLowerCase().includes(query.toLowerCase())
  )
})

// GOOD: computed for derived state
const searchQuery = ref('')
const filteredResults = computed(() =>
  allResults.value.filter((r) =>
    r.name.toLowerCase().includes(searchQuery.value.toLowerCase())
  )
)
```

```typescript
// GOOD: watchEffect for side effects with auto-tracking
watchEffect(() => {
  document.title = `${pageTitle.value} - My App`
})

// GOOD: watch for explicit tracking with old/new values
watch(
  () => route.params.id,
  (newId, oldId) => {
    if (newId !== oldId) {
      analytics.trackPageView(newId)
    }
  }
)
```

```typescript
// GOOD: cleanup pattern
const stop = watchEffect((onCleanup) => {
  const controller = new AbortController()
  fetchData(props.id, { signal: controller.signal })
  onCleanup(() => controller.abort())
})

// Stop watching when no longer needed
onUnmounted(stop)
```

### Lifecycle Hooks

- `onMounted`: DOM access, third-party lib init, event listeners.
- `onUnmounted`: cleanup subscriptions, timers, event listeners.
- Always pair setup with cleanup.

```typescript
// BAD: setup without cleanup (memory leak)
onMounted(() => {
  window.addEventListener('resize', handleResize)
  const interval = setInterval(pollData, 5000)
})

// GOOD: always pair setup with cleanup
onMounted(() => {
  window.addEventListener('resize', handleResize)
})
onUnmounted(() => {
  window.removeEventListener('resize', handleResize)
})

// GOOD: using a composable for paired setup/cleanup
function useInterval(callback: () => void, ms: number) {
  let id: ReturnType<typeof setInterval> | null = null

  onMounted(() => {
    id = setInterval(callback, ms)
  })

  onUnmounted(() => {
    if (id !== null) clearInterval(id)
  })
}
```

### computed

- Use for ALL derived/transformed values. It is automatically memoized.
- Vue does NOT need `useMemo` or `useCallback`. The reactivity system handles memoization.

```typescript
// BAD (React habit): trying to memoize manually
const expensiveResult = ref(0)
watch(items, () => {
  expensiveResult.value = items.value.reduce((sum, i) => sum + i.price, 0)
})

// GOOD: computed handles memoization automatically
const expensiveResult = computed(() =>
  items.value.reduce((sum, i) => sum + i.price, 0)
)
```

### Composables

- Extract when: same logic in 2+ components, component too complex, logic needs independent testing.
- Single responsibility per composable.
- Descriptive names: `useUserPermissions`, not `useData`.
- Use `toValue()` and `MaybeRefOrGetter<T>` for flexible composable parameters.
- When creating 3+ data-fetching composables with same structure, extract a factory.

```typescript
// BAD: vague name, does too much
export function useData() {
  const data = ref(null)
  const error = ref(null)
  const isLoading = ref(false)
  const filters = ref({})
  const sort = ref('name')
  const pagination = ref({ page: 1, size: 20 })
  // ...200 lines of mixed concerns
}

// GOOD: focused, descriptive name
export function useUserPermissions(userId: Ref<string>) {
  const { data: user } = useUser(userId)

  const canEdit = computed(() => user.value?.role === 'admin' || user.value?.role === 'editor')
  const canDelete = computed(() => user.value?.role === 'admin')
  const canPublish = computed(() =>
    user.value?.role === 'admin' || user.value?.permissions.includes('publish')
  )

  return { canEdit, canDelete, canPublish }
}
```

```typescript
// GOOD: factory for repetitive data-fetching composables
function createQueryComposable<T>(
  key: string,
  fetcher: () => Promise<T>,
  options?: { staleTime?: number }
) {
  return () =>
    useQuery({
      queryKey: [key],
      queryFn: fetcher,
      staleTime: options?.staleTime ?? 5 * 60 * 1000,
    })
}

export const useUsers = createQueryComposable('users', api.getUsers)
export const useProducts = createQueryComposable('products', api.getProducts)
export const useOrders = createQueryComposable('orders', api.getOrders, {
  staleTime: 60 * 1000,
})
```

```typescript
// GOOD: flexible composable parameters with toValue (Vue 3.3+)
import { toValue, type MaybeRefOrGetter } from 'vue'

function useFetch(url: MaybeRefOrGetter<string>) {
  watch(() => toValue(url), (newUrl) => fetch(newUrl))
}

// All of these work:
useFetch('/api/users')                     // plain string
useFetch(ref('/api/users'))                // Ref
useFetch(() => `/api/users/${id.value}`)   // getter
```

---

## Data Fetching Rules

- Always use TanStack Query (Vue) or VueUse `useFetch`. Never fetch in raw `onMounted` + `ref`.
- Configure sensible defaults (`staleTime: 5min`, `retry: false` for 404/403).
- Create typed composable wrappers for every API endpoint.
- Handle loading, error, and empty states in every component that fetches.

```typescript
// BAD: manual fetch in onMounted
const users = ref<User[]>([])
const isLoading = ref(true)
const error = ref<string | null>(null)

onMounted(async () => {
  try {
    users.value = await api.getUsers()
  } catch (e) {
    error.value = e instanceof Error ? e.message : 'Unknown error'
  } finally {
    isLoading.value = false
  }
})

// GOOD: TanStack Query
const { data: users, isLoading, error } = useQuery({
  queryKey: ['users'],
  queryFn: () => api.getUsers(),
})
```

```typescript
// GOOD: conditional fetching
const { data } = useQuery({
  queryKey: ['user', userId],
  queryFn: () => api.getUser(userId.value!),
  enabled: computed(() => !!userId.value),
})
```

```typescript
// GOOD: typed composable wrapper
// composables/data/useUser.ts
export function useUser(userId: Ref<string>) {
  return useQuery({
    queryKey: ['user', userId],
    queryFn: () => api.getUser(userId.value),
    enabled: computed(() => !!userId.value),
  })
}

// composables/data/useUpdateUser.ts
export function useUpdateUser() {
  const queryClient = useQueryClient()

  return useMutation({
    mutationFn: (data: UpdateUserPayload) => api.updateUser(data),
    onSuccess: () => {
      queryClient.invalidateQueries({ queryKey: ['users'] })
    },
  })
}
```

```vue
<!-- BAD: only handles success state -->
<template>
  <ul>
    <li v-for="user in users" :key="user.id">{{ user.name }}</li>
  </ul>
</template>

<!-- GOOD: handles all states -->
<template>
  <div v-if="isLoading" role="status" aria-label="Loading users">
    <LoadingSpinner />
  </div>

  <div v-else-if="error" role="alert">
    <p>Failed to load users: {{ error.message }}</p>
    <button @click="refetch">Retry</button>
  </div>

  <div v-else-if="!users?.length">
    <EmptyState message="No users found" />
  </div>

  <ul v-else>
    <li v-for="user in users" :key="user.id">{{ user.name }}</li>
  </ul>
</template>
```

---

## Error Handling Rules

- Build and use an `ErrorBoundary.vue` component.
- Place error boundaries at: app level, feature level, list-item level.
- Set `app.config.errorHandler` in `main.ts` for global error logging.
- Use `try/catch` in event handlers and async functions.
- Create a custom `ApiError` class with status, endpoint, message.
- Show user-friendly errors via toast. Never expose raw errors or stack traces.

```vue
<!-- ErrorBoundary.vue -->
<script setup lang="ts">
import { onErrorCaptured, ref } from 'vue'

const error = ref<Error | null>(null)

onErrorCaptured((err) => {
  error.value = err instanceof Error ? err : new Error(String(err))
  return false // prevent propagation
})

function reset() {
  error.value = null
}
</script>

<template>
  <div v-if="error" role="alert">
    <p>Something went wrong.</p>
    <pre v-if="isDev">{{ error.message }}</pre>
    <button @click="reset">Try again</button>
  </div>
  <slot v-else />
</template>
```

```typescript
// BAD: no error handling in event handler
async function handleSubmit() {
  const result = await api.createUser(formData.value)
  router.push(`/users/${result.id}`)
}

// GOOD: proper error handling
async function handleSubmit() {
  try {
    const result = await api.createUser(formData.value)
    router.push(`/users/${result.id}`)
  } catch (err) {
    if (err instanceof ApiError && err.status === 422) {
      validationErrors.value = err.fieldErrors
    } else {
      toast.error('Failed to create user. Please try again.')
    }
  }
}
```

```typescript
// GOOD: custom ApiError class
// api/errors.ts
export class ApiError extends Error {
  constructor(
    public status: number,
    public endpoint: string,
    message: string,
    public fieldErrors?: Record<string, string[]>
  ) {
    super(message)
    this.name = 'ApiError'
  }
}

// api/client.ts
async function request<T>(endpoint: string, options?: RequestInit): Promise<T> {
  const response = await fetch(`${BASE_URL}${endpoint}`, options)

  if (!response.ok) {
    const body = await response.json().catch(() => ({}))
    throw new ApiError(
      response.status,
      endpoint,
      body.message ?? 'Request failed',
      body.errors
    )
  }

  return response.json()
}
```

```typescript
// GOOD: global error handler in main.ts
app.config.errorHandler = (err, instance, info) => {
  console.error('Global error:', err)
  console.error('Component:', instance)
  console.error('Info:', info)
  // Send to error tracking service (Sentry, etc.)
}
```

---

## Performance Rules

### Mandatory

- Route-level code splitting via dynamic imports in Vue Router.
- Stable `:key` on all `v-for` items. Never use index for dynamic lists.
- Cleanup all subscriptions, timers, listeners in `onUnmounted`.

```typescript
// BAD: eager loading all routes
import Home from './pages/Home.vue'
import Settings from './pages/Settings.vue'
import Dashboard from './pages/Dashboard.vue'

const routes = [
  { path: '/', component: Home },
  { path: '/settings', component: Settings },
  { path: '/dashboard', component: Dashboard },
]

// GOOD: lazy loading via dynamic imports
const routes = [
  { path: '/', component: () => import('./pages/Home.vue') },
  { path: '/settings', component: () => import('./pages/Settings.vue') },
  { path: '/dashboard', component: () => import('./pages/Dashboard.vue') },
]
```

### Apply When Relevant

- `KeepAlive` for caching route components or tab views.
- `v-once` for content that never changes after first render.
- `v-memo` for optimizing large list re-renders.
- `shallowRef`/`shallowReactive` for large objects that do not need deep reactivity.
- Debounce rapid user inputs (200-500ms).

```vue
<!-- GOOD: KeepAlive for tab views -->
<template>
  <KeepAlive :include="['UserList', 'UserDetail']" :max="5">
    <component :is="currentTab" />
  </KeepAlive>
</template>
```

```vue
<!-- GOOD: v-memo for large list optimization -->
<template>
  <div
    v-for="item in largeList"
    :key="item.id"
    v-memo="[item.id, item.isSelected]"
  >
    <ExpensiveComponent :item="item" />
  </div>
</template>
```

```typescript
// GOOD: shallowRef for large data that changes by replacement
const geoJsonData = shallowRef<GeoJsonFeatureCollection | null>(null)

async function loadMapData() {
  // Entire object replaced, no deep reactivity needed
  geoJsonData.value = await api.getGeoJson()
}
```

```typescript
// GOOD: debounce search input
import { useDebounceFn } from '@vueuse/core'

const searchQuery = ref('')
const debouncedSearch = useDebounceFn((query: string) => {
  searchQuery.value = query
}, 300)
```

### Do NOT

- Prematurely optimize. Make it correct first, then fast.
- Vue's reactivity system automatically tracks dependencies -- you do NOT need manual memoization like `React.memo` or `useCallback`.

```typescript
// BAD (React habit): wrapping functions to prevent re-renders
// Vue does NOT need this -- there is no re-render concept like React
const handleClick = useCallback(() => { /* ... */ })

// GOOD: just define the function -- Vue handles it
function handleClick() { /* ... */ }
```

---

## Styling Rules

### If Using Tailwind CSS

- Use `clsx` + `tailwind-merge` for conditional class composition.
- Create `cn()` utility (same as React projects).
- Sort classes with `prettier-plugin-tailwindcss`.

```typescript
// utils/cn.ts
import { type ClassValue, clsx } from 'clsx'
import { twMerge } from 'tailwind-merge'

export function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
```

```vue
<!-- BAD: messy conditional classes -->
<template>
  <button
    :class="[
      'px-4 py-2 rounded',
      isActive ? 'bg-blue-500 text-white' : '',
      isDisabled ? 'opacity-50 cursor-not-allowed bg-gray-300' : 'bg-blue-500',
    ]"
  >
    {{ label }}
  </button>
</template>

<!-- GOOD: cn() utility for clean composition -->
<script setup lang="ts">
import { cn } from '@/utils/cn'
</script>

<template>
  <button
    :class="cn(
      'rounded px-4 py-2',
      isActive ? 'bg-blue-500 text-white' : 'bg-gray-100 text-gray-700',
      isDisabled && 'cursor-not-allowed opacity-50'
    )"
  >
    {{ label }}
  </button>
</template>
```

### If Using Scoped Styles (Vue Built-in)

- Use `<style scoped>` for component-scoped CSS.
- Use `<style module>` with `$style` for CSS Modules.
- Use `v-bind()` in CSS for dynamic values from script.

```vue
<!-- GOOD: scoped styles -->
<style scoped>
.button {
  padding: 0.5rem 1rem;
  border-radius: 0.25rem;
}

/* Deep selector for child components */
.wrapper :deep(.child-class) {
  color: red;
}
</style>
```

```vue
<!-- GOOD: CSS Modules -->
<template>
  <button :class="$style.button">Click me</button>
</template>

<style module>
.button {
  padding: 0.5rem 1rem;
  border-radius: 0.25rem;
}
</style>
```

```vue
<!-- GOOD: dynamic CSS with v-bind -->
<script setup lang="ts">
const barWidth = computed(() => `${progress.value}%`)
</script>

<template>
  <div class="progress-bar" />
</template>

<style scoped>
.progress-bar {
  width: v-bind(barWidth);
  transition: width 0.3s ease;
}
</style>
```

### General

- Do not use runtime CSS-in-JS in new projects.
- Do not use inline styles except for truly dynamic values.
- Use CSS custom properties for theme values.

```vue
<!-- BAD: inline styles for static values -->
<template>
  <div :style="{ padding: '16px', borderRadius: '8px', backgroundColor: '#f0f0f0' }">
    Content
  </div>
</template>

<!-- GOOD: CSS class or custom properties -->
<template>
  <div class="content-box">Content</div>
</template>

<style scoped>
.content-box {
  padding: var(--spacing-md);
  border-radius: var(--radius-lg);
  background-color: var(--color-surface);
}
</style>
```

---

## Accessibility Rules (Non-Negotiable)

- Semantic HTML: `button` for actions, `a` for navigation, `nav`/`main`/`header`/`footer`.
- NEVER use `div @click` or `span @click` for interactive elements.
- Every `img` must have `alt`. Use `alt=""` for decorative images.
- Every interactive element must be keyboard accessible.
- Every icon-only button must have `aria-label`.
- Every form input must have `label` (via `for` attribute) or `aria-label`.

```vue
<!-- BAD: div as button, no keyboard support, no semantics -->
<template>
  <div class="btn" @click="handleDelete">
    <TrashIcon />
  </div>
</template>

<!-- GOOD: semantic button, keyboard accessible, labeled -->
<template>
  <button
    type="button"
    aria-label="Delete item"
    @click="handleDelete"
  >
    <TrashIcon aria-hidden="true" />
  </button>
</template>
```

```vue
<!-- BAD: no alt, no label association -->
<template>
  <img :src="avatar" />
  <input type="email" placeholder="Enter email" />
</template>

<!-- GOOD: alt text, proper label -->
<template>
  <img :src="avatar" :alt="`${user.name}'s avatar`" />
  <label for="email">Email</label>
  <input id="email" type="email" placeholder="Enter email" />
</template>
```

```vue
<!-- BAD: using htmlFor (React-ism) -->
<template>
  <label htmlFor="name">Name</label>
  <input id="name" />
</template>

<!-- GOOD: use `for` in Vue (standard HTML attribute) -->
<template>
  <label for="name">Name</label>
  <input id="name" />
</template>
```

### SSR-Safe IDs (useId)

- Use `useId()` (Vue 3.5+) to generate unique IDs for label/input association in reusable components.
- Never use `Math.random()` for IDs -- it breaks SSR hydration.

```vue
<script setup lang="ts">
import { useId } from 'vue'

const emailId = useId()
</script>

<template>
  <label :for="emailId">Email</label>
  <input :id="emailId" type="email" />
</template>
```

### Recommended Component Libraries

Use headless/unstyled component libraries for complex widgets:

| Library | Style | Best For |
|---|---|---|
| Headless UI (Vue) | Unstyled | Tailwind projects |
| Radix Vue | Unstyled | Maximum flexibility |
| PrimeVue | Styled/Themeable | Full-featured |
| Naive UI | Styled | TypeScript-first |
| shadcn-vue | Pre-styled (Tailwind) | Rapid development |

- Install and enforce `eslint-plugin-vuejs-accessibility`.

---

## Security Rules (Non-Negotiable)

- NEVER use `v-html` with user-provided content. Sanitize with DOMPurify first.
- Enforce `vue/no-v-html: warn` in ESLint (warn not error, since `v-html` is sometimes legitimate with sanitized content).
- Validate and constrain all user inputs.
- Never store auth tokens in localStorage for public apps. Use HttpOnly cookies.
- Never put secrets in frontend code.
- Never interpolate user input into `href` (prevents `javascript:` URL attacks).
- Run `npm audit` regularly.
- Use CSP headers in production.

```vue
<!-- BAD: raw user content in v-html (XSS vulnerability) -->
<template>
  <div v-html="userComment" />
</template>

<!-- GOOD: sanitize first -->
<script setup lang="ts">
import DOMPurify from 'dompurify'

const sanitizedComment = computed(() => DOMPurify.sanitize(userComment.value))
</script>

<template>
  <div v-html="sanitizedComment" />
</template>
```

```vue
<!-- BAD: user input in href (javascript: URL attack) -->
<template>
  <a :href="userProvidedUrl">Visit</a>
</template>

<!-- GOOD: validate URL protocol -->
<script setup lang="ts">
const safeUrl = computed(() => {
  try {
    const url = new URL(userProvidedUrl.value)
    return ['http:', 'https:'].includes(url.protocol) ? url.href : '#'
  } catch {
    return '#'
  }
})
</script>

<template>
  <a :href="safeUrl">Visit</a>
</template>
```

```typescript
// BAD: storing token in localStorage
localStorage.setItem('auth_token', token)

// GOOD: let the backend set HttpOnly cookie
// The token is never accessible to JavaScript
await api.login(credentials) // Server sets HttpOnly cookie
```

---

## Project Structure Rules

### Directory Layout

```
src/
  api/                # API client, error classes
  assets/             # Static assets (images, fonts)
  components/         # Shared reusable UI components
  composables/        # Shared composables
    data/             # Data-fetching composables (Query wrappers)
  content/            # i18n strings, translations
  layouts/            # Layout components (DefaultLayout, AuthLayout)
  pages/              # Route-level page components
    FeatureName/
      components/     # Feature-specific components
      composables/    # Feature-specific composables
  plugins/            # Vue plugins
  router/             # Route definitions, guards
  stores/             # Pinia stores
  types/              # Shared TypeScript type definitions
  utils/              # Pure utility functions
```

### Organization

- Colocate feature-specific code within its page directory.
- Promote to top-level only when shared by 2+ features.
- One component per `.vue` file. One composable per `.ts` file.
- Enforce `import/no-cycle: error`.
- Use `simple-import-sort` for consistent ordering.
- Use path aliases (`@/components`, `@/composables`).

```typescript
// BAD: relative path spaghetti
import UserCard from '../../../components/UserCard.vue'
import { useAuth } from '../../../../composables/useAuth'

// GOOD: path aliases
import UserCard from '@/components/UserCard.vue'
import { useAuth } from '@/composables/useAuth'
```

```typescript
// BAD: unsorted, inconsistent import order
import { ref, computed } from 'vue'
import axios from 'axios'
import UserCard from '@/components/UserCard.vue'
import { useAuth } from '@/composables/useAuth'
import type { User } from '@/types'
import { useRoute } from 'vue-router'

// GOOD: sorted by simple-import-sort
import { computed, ref } from 'vue'
import { useRoute } from 'vue-router'

import axios from 'axios'

import UserCard from '@/components/UserCard.vue'
import { useAuth } from '@/composables/useAuth'
import type { User } from '@/types'
```

---

## Testing Rules

### Requirements

- Every project must have tests.
- Vitest as test runner.
- `@testing-library/vue` for component tests (or `@vue/test-utils`).
- Playwright for E2E.

### What to Test

1. **Integration tests** for critical user flows (highest value).
2. **Unit tests** for composables, utilities, business logic.
3. **E2E tests** for the critical path.

### How to Test

- Test behavior, not implementation.
- Query by role first, then label, then text, then testId.
- Use `userEvent` (not `fireEvent`).
- Do not test CSS classes or internal state.

```typescript
// BAD: testing implementation details
test('increments counter state', () => {
  const wrapper = mount(Counter)
  expect(wrapper.vm.count).toBe(0)
  wrapper.vm.increment()
  expect(wrapper.vm.count).toBe(1)
})

// GOOD: testing behavior from user perspective
test('displays incremented count after clicking button', async () => {
  render(Counter)

  expect(screen.getByText('Count: 0')).toBeInTheDocument()

  await userEvent.click(screen.getByRole('button', { name: 'Increment' }))

  expect(screen.getByText('Count: 1')).toBeInTheDocument()
})
```

```typescript
// BAD: querying by CSS class
const button = wrapper.find('.submit-btn')

// GOOD: querying by role and accessible name
const button = screen.getByRole('button', { name: 'Submit' })
```

```typescript
// GOOD: testing a composable
import { renderHook } from '@testing-library/vue'

test('useCounter increments count', () => {
  const { result } = renderHook(() => useCounter())

  expect(result.count.value).toBe(0)
  result.increment()
  expect(result.count.value).toBe(1)
})
```

---

## Tooling Rules

### Required

- TypeScript in strict mode.
- ESLint with: `eslint-plugin-vue` (flat/recommended), `@vue/eslint-config-typescript`, `eslint-plugin-vuejs-accessibility`, `eslint-plugin-simple-import-sort`, `eslint-plugin-import` (no-cycle).
- Prettier.
- Husky + lint-staged.

### ESLint Rules to Enforce

```jsonc
{
  "vue/no-v-html": "warn",
  "vue/component-name-in-template-casing": ["error", "PascalCase"],
  "vue/define-macros-order": "error",
  "import/no-cycle": "error",
  "simple-import-sort/imports": "error",
  "no-console": ["warn", { "allow": ["warn", "error"] }]
}
```

---

## Build and Deployment Rules

### Environment Variables

- Never hardcode API URLs. Use `import.meta.env.VITE_API_URL`.
- Prefix client vars with `VITE_` (Vite) or `NUXT_PUBLIC_` (Nuxt).
- Never commit `.env` with real secrets. Commit `.env.example`.

```typescript
// BAD: hardcoded API URL
const API_URL = 'https://api.example.com'

// GOOD: environment variable
const API_URL = import.meta.env.VITE_API_URL

// .env.example (committed)
// VITE_API_URL=https://api.example.com
// VITE_APP_TITLE=My App

// .env (gitignored, not committed)
// VITE_API_URL=https://api.production.com
// VITE_APP_TITLE=My App
```

### Build Output

- No source maps in production unless behind auth.
- Bundle analysis periodically.
- Set `chunkSizeWarningLimit` in `vite.config.ts`.

```typescript
// vite.config.ts
export default defineConfig({
  build: {
    sourcemap: false,
    chunkSizeWarningLimit: 500,
    rollupOptions: {
      output: {
        manualChunks: {
          vendor: ['vue', 'vue-router', 'pinia'],
        },
      },
    },
  },
})
```

### CI/CD Guardrails

- Do not modify CI/CD files without explicit approval.
- CI must run: `tsc --noEmit` (or `vue-tsc --noEmit`), `eslint`, `test`, `build`.
- Add Playwright for production gates.

---

## Large Project Maintenance Rules

### Dependency Management

- `npm audit` monthly. Fix critical/high immediately.
- Update incrementally, one major version per PR.
- Pin major versions, commit lockfile.
- Remove unused deps (`npx depcheck`).

### Dead Code Removal

- Delete unused code. Do not comment it out.
- Use `noUnusedLocals` and `noUnusedParameters`.
- Remove stale feature flags.

```typescript
// BAD: commented-out code left behind
// const oldFeatureFlag = ref(false)
// function legacyHandler() { ... }

// GOOD: delete it. Git has history if you need it.
```

### Refactoring

- Only when asked or required for task safety.
- Scope tightly. Never mix refactoring with features.
- Write tests first, refactor, verify tests pass.
- Flag tech debt to user. Do not silently fix.

### Incremental Migration

- Never do big-bang migrations. One module at a time.
- Old and new patterns can coexist temporarily.
- Document the canonical pattern in CLAUDE.md.

### Performance Budgets

- Set bundle size limits in CI.
- Monitor Core Web Vitals.
- Check dep size before installing (bundlephobia).
- Prefer smaller alternatives:

| Instead of | Consider | Saving |
|---|---|---|
| moment (300KB) | date-fns or dayjs (2KB) | ~95% |
| lodash (70KB) | Native JS or lodash-es | ~90% |
| axios (13KB) | Native fetch + wrapper | ~100% |
| uuid (3KB) | crypto.randomUUID() | Zero dep |
| Vuex (~10KB) | Pinia (~1.5KB) | ~85% |

---

## When Creating a New Vue Project

1. Scaffold with `npm create vue@latest` (select TypeScript, Vue Router, Pinia, ESLint, Prettier).
2. Enable `strict: true` in tsconfig.
3. Install and configure ESLint with vue, vuejs-accessibility, simple-import-sort plugins.
4. Install Prettier + `prettier-plugin-tailwindcss`.
5. Set up Husky + lint-staged.
6. Install TanStack Query (Vue) or configure VueUse `useFetch`.
7. Create `ErrorBoundary.vue` component using `onErrorCaptured`.
8. Install a headless UI library (Radix Vue, PrimeVue, or shadcn-vue).
9. Create the directory structure outlined above.
10. Create `cn()` utility for class composition (if using Tailwind).
11. Create typed provide/inject composable pattern.
12. Set up route-level code splitting with dynamic imports.
13. Add at least one integration test for the critical path.
14. Add error boundaries at app and feature levels.
15. Create `.env.example` with placeholder values.
16. Set up CI pipeline: type check, lint, test, build.

---

## When Working on an Existing Vue Project

1. Read the relevant files first. Understand existing patterns.
2. Follow existing conventions, even if they differ from these rules.
3. Do not refactor unrelated code.
4. Do not add types, comments, or docs to unchanged code.
5. Do not introduce new patterns or libraries without approval.
6. Match existing naming, organization, and style.
7. Test changes. Run existing tests.

---

## Checklist Before Completing Any Task

- [ ] TypeScript compiles with zero errors (`npx tsc --noEmit` or `vue-tsc --noEmit`)
- [ ] ESLint passes with zero errors (`npx eslint .`)
- [ ] All existing tests pass (`npm test`)
- [ ] New code has error handling (`try/catch` for async, error boundaries for render)
- [ ] New interactive elements are keyboard accessible
- [ ] New images have alt text
- [ ] No `any` types added without justification
- [ ] No commented-out code left behind
- [ ] No `console.log` left in production code
- [ ] No hardcoded strings in templates (externalize to content/i18n if project uses them)
- [ ] `v-for` items use stable, unique `:key`
- [ ] No hardcoded API URLs or secrets -- environment variables used
- [ ] No CI/CD pipeline files modified without explicit approval
- [ ] New dependencies justified (checked size, no smaller alternative)

---

## Project-Specific Overrides

<!--
Customize this section for your specific project. Examples:

### State Management
- This project uses Pinia for global state
- Server state uses TanStack Query (Vue) with 10-minute staleTime

### Styling
- This project uses CSS Modules via <style module>, not Tailwind
- Class names follow BEM convention

### API
- All API calls go through src/api/client.ts
- Use the createDataComposable factory for new endpoints

### Testing
- Minimum 80% coverage on new code
- E2E tests required for all user-facing flows

### Deployment
- Do not modify CI/CD pipeline files without approval
- All PRs require passing checks before merge
-->
