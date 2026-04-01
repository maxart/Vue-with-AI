# Vue 3 Production App Guide

> A practical guide for junior and mid-level Vue developers building production-quality applications. Covers architecture, state management, data fetching, TypeScript, testing, performance, accessibility, security, and tooling -- with explanations of *why*, not just *how*.

---

## Table of Contents

1. [Project Structure](#1-project-structure)
2. [TypeScript Fundamentals](#2-typescript-fundamentals)
3. [Component Design](#3-component-design)
4. [State Management](#4-state-management)
5. [Composables](#5-composables)
6. [Data Fetching](#6-data-fetching)
7. [Routing](#7-routing)
8. [Styling](#8-styling)
9. [Error Handling](#9-error-handling)
10. [Performance](#10-performance)
11. [Testing](#11-testing)
12. [Accessibility](#12-accessibility)
13. [Security](#13-security)
14. [Build Tooling and DX](#14-build-tooling-and-dx)
15. [Gotchas and Common Mistakes](#15-gotchas-and-common-mistakes)
16. [Recommended Stack](#16-recommended-stack)

---

## 1. Project Structure

### The Problem

When a Vue project grows, developers waste time *finding* code. A flat `src/components/` folder with 50 files becomes unnavigable. The goal of project structure is to make the codebase **predictable** -- when you need to add a feature or fix a bug, you should know exactly where to look.

### Recommended: Feature-Based Structure

Organize code by **what it does**, not by **what it is**:

```
src/
  api/                # API client, error handling, shared fetch logic
  assets/             # Static assets (images, fonts, SVGs)
  components/         # Shared, reusable UI components (Button, Modal, Input)
  composables/        # Shared composables (Vue's equivalent of React hooks)
  content/            # Strings, translations, i18n files
  layouts/            # Layout components (DefaultLayout, AuthLayout)
  pages/              # Route-level page components
    Dashboard/
      components/     # Components only used by Dashboard
      composables/    # Composables only used by Dashboard
      DashboardPage.vue
      DashboardStats.vue
    Settings/
      components/
      SettingsPage.vue
  plugins/            # Vue plugins (TanStack Query, i18n, etc.)
  router/             # Route definitions, navigation guards
  stores/             # Pinia stores
  types/              # Shared TypeScript type definitions
  utils/              # Pure utility functions (formatting, validation, etc.)
  App.vue
  main.ts
```

### Key Rules

| Rule | Why |
|---|---|
| **Colocate code** near where it is used | A component's composable, types, and styles should live near that component, not in a global folder far away. If a composable is only used in `Dashboard/`, put it in `Dashboard/composables/`. |
| **Shared code goes in top-level folders** | Only promote code to `src/composables/` or `src/components/` when it is used by 2+ features. |
| **One component per `.vue` file** | Makes it easy to find, rename, and delete components. |
| **Consistent naming** | Use `PascalCase` for components (`UserCard.vue`), `camelCase` for composables (`useAuth.ts`), `camelCase` for utilities (`formatDate.ts`). |

### Barrel Files (index.ts)

A **barrel file** re-exports from multiple files to create a single import point:

```typescript
// src/components/index.ts (barrel file)
export { default as Button } from './Button.vue';
export { default as Modal } from './Modal.vue';
export { default as Input } from './Input.vue';

// Now you can import like this:
import { Button, Modal } from '@/components';
```

**Pros:** Clean import paths.
**Cons:** Can slow builds and hurt tree-shaking in large projects. Vue SFCs require `default` exports, making barrel files slightly more verbose.

**Recommendation:** Use barrel files sparingly. For small projects (under ~50 components), they are fine. For larger projects, prefer direct imports:

```typescript
import Button from '@/components/Button.vue';
```

### Alternatives

- **Nuxt 3** -- if using Nuxt, the file-based routing system defines structure for you. Pages live in `pages/`, components in `components/` (auto-imported), composables in `composables/` (auto-imported).
- **Feature modules** -- a popular pattern where each feature has its own `api/`, `components/`, `composables/`, and `types/` folders. Good for large teams.

---

## 2. TypeScript Fundamentals

### What is TypeScript?

TypeScript is JavaScript with **type annotations**. It checks your code *before* it runs (at compile time) and catches bugs that would otherwise only appear when users trigger them.

```typescript
// JavaScript - this bug only appears at runtime
function greet(name) {
  return name.toUppercase(); // typo: should be toUpperCase
}

// TypeScript - caught immediately in your editor
function greet(name: string): string {
  return name.toUppercase(); // Error: Property 'toUppercase' does not exist
}
```

### Essential Config

Your `tsconfig.json` should enable strict mode. Use `@vue/tsconfig` as the base for Vue projects:

```json
{
  "extends": "@vue/tsconfig/tsconfig.dom.json",
  "compilerOptions": {
    "strict": true,
    "noImplicitAny": true,
    "strictNullChecks": true,
    "noUnusedParameters": true,
    "target": "es2022",
    "module": "esnext",
    "moduleResolution": "bundler",
    "paths": {
      "@/*": ["./src/*"]
    }
  },
  "include": ["src/**/*.ts", "src/**/*.vue"]
}
```

**What `strict: true` does:** It enables a collection of checks. The most important ones:
- **`noImplicitAny`** -- you cannot have a variable with an unknown type. You must declare what type everything is.
- **`strictNullChecks`** -- a variable typed as `string` cannot be `null` or `undefined`. You must handle those cases explicitly.

### Typing Component Props

Vue 3 uses `defineProps` with TypeScript generics for type-safe props:

```vue
<script setup lang="ts">
// Define props with an interface
interface UserCardProps {
  name: string
  email: string
  isAdmin?: boolean        // The ? means this prop is optional
  onEdit: () => void       // A function that takes no arguments and returns nothing
}

// Use withDefaults for default values
const props = withDefaults(defineProps<UserCardProps>(), {
  isAdmin: false,
})
</script>

<template>
  <div>
    <h2>{{ props.name }}</h2>
    <p>{{ props.email }}</p>
    <span v-if="props.isAdmin">Admin</span>
    <button @click="props.onEdit">Edit</button>
    <slot />
  </div>
</template>
```

### Typing Emits

```vue
<script setup lang="ts">
// Type-safe event emitting
const emit = defineEmits<{
  submit: [value: string]
  'update:modelValue': [value: number]
  delete: [id: string, confirmed: boolean]
}>()

function handleSubmit() {
  emit('submit', 'form data')
}
</script>
```

### Typing Refs and Reactive

```typescript
// ref - TypeScript infers the type from the initial value
const count = ref(0)           // type: Ref<number>
const name = ref('')           // type: Ref<string>

// When the type cannot be inferred, use a generic:
const user = ref<User | null>(null)

// For union types:
type Status = 'idle' | 'loading' | 'success' | 'error'
const status = ref<Status>('idle')

// Template refs - for DOM elements
const inputRef = ref<HTMLInputElement | null>(null)
// Use in template: <input ref="inputRef" />

// Template refs (Vue 3.5+) - explicit API, no name matching required
const inputEl = useTemplateRef<HTMLInputElement>('my-input')
// Use in template: <input ref="my-input" />
// The ref name ('my-input') and variable name (inputEl) are independent

// reactive - for objects
const state = reactive<{ count: number; name: string }>({
  count: 0,
  name: '',
})
```

### Typing Events

Vue uses **native DOM event types**, not synthetic events like React:

```typescript
// Form submit events
function handleSubmit(e: SubmitEvent) {
  e.preventDefault()
  const form = e.target as HTMLFormElement
}

// Input change events
function handleInput(e: Event) {
  const target = e.target as HTMLInputElement
  console.log(target.value)
}

// Click events
function handleClick(e: MouseEvent) {
  console.log('clicked at', e.clientX, e.clientY)
}

// Keyboard events
function handleKeydown(e: KeyboardEvent) {
  if (e.key === 'Enter') submit()
}
```

### Avoid `any`

The `any` type disables all type checking. It defeats the purpose of TypeScript:

```typescript
// BAD - no type safety at all
function processData(data: any) {
  return data.whatever.you.want; // no error, but will crash at runtime
}

// GOOD - use `unknown` when you genuinely do not know the type
function processData(data: unknown) {
  if (typeof data === 'string') {
    return data.toUpperCase(); // safe - TypeScript knows it is a string here
  }
  throw new Error('Expected string');
}
```

**When `any` is acceptable:** Interfacing with third-party libraries that have no types, or casting `window` to access non-standard browser APIs. Always add a comment explaining why.

### Discriminated Unions

A powerful pattern for modeling state that can be in different "modes":

```typescript
// Instead of separate booleans that can contradict each other:
// isLoading: true, isError: true  <-- impossible state!

// Use a discriminated union:
type RequestState =
  | { status: 'idle' }
  | { status: 'loading' }
  | { status: 'success'; data: User }
  | { status: 'error'; error: string }
```

```vue
<script setup lang="ts">
const props = defineProps<{ state: RequestState }>()
</script>

<template>
  <p v-if="props.state.status === 'idle'">Click to load</p>
  <Spinner v-else-if="props.state.status === 'loading'" />
  <p v-else-if="props.state.status === 'success'">{{ props.state.data.name }}</p>
  <p v-else-if="props.state.status === 'error'">Error: {{ props.state.error }}</p>
</template>
```

### Exhaustive Switch Guards

Ensure every case is handled at compile time:

```typescript
function exhaustiveSwitchGuard(value: never): never {
  throw new Error(`Unhandled case: ${value}`)
}

// If you add a new status like 'retrying' but forget to handle it,
// TypeScript will show a compile error on the exhaustiveSwitchGuard line.
function getStatusMessage(status: RequestState['status']): string {
  switch (status) {
    case 'idle': return 'Ready'
    case 'loading': return 'Loading...'
    case 'success': return 'Done'
    case 'error': return 'Failed'
    default: return exhaustiveSwitchGuard(status)
  }
}
```

---

## 3. Component Design

### Single Responsibility

Each component should do **one thing**. If a component fetches data, transforms it, and renders a complex UI, it is doing too much.

```vue
<!-- BAD - one component does everything -->
<script setup lang="ts">
import { ref, onMounted } from 'vue'

const users = ref<User[]>([])
const search = ref('')

onMounted(async () => {
  const res = await fetch('/api/users')
  users.value = await res.json()
})

const filtered = computed(() =>
  users.value.filter(u => u.name.includes(search.value))
)
</script>

<template>
  <div>
    <input v-model="search" />
    <table>
      <tr v-for="user in filtered" :key="user.id">
        <td>{{ user.name }}</td>
        <td>{{ user.email }}</td>
      </tr>
    </table>
  </div>
</template>
```

```vue
<!-- GOOD - split by responsibility -->
<script setup lang="ts">
import { ref, computed } from 'vue'
import { useUsers } from './composables/useUsers'
import SearchInput from './components/SearchInput.vue'
import UserTable from './components/UserTable.vue'
import Spinner from '@/components/Spinner.vue'

const { users, isLoading } = useUsers()
const search = ref('')
const filtered = computed(() =>
  users.value.filter(u => u.name.includes(search.value))
)
</script>

<template>
  <Spinner v-if="isLoading" />
  <div v-else>
    <SearchInput v-model="search" />
    <UserTable :users="filtered" />
  </div>
</template>
```

### Composition Over Configuration -- Use Slots

Pass content via **slots** instead of using complex configuration props:

```vue
<!-- BAD - configuration explosion, Card must anticipate every layout -->
<Card
  title="User Profile"
  subtitle="Active since 2024"
  icon="user"
  :show-border="true"
  header-action="edit"
  @header-action="handleEdit"
/>

<!-- GOOD - composition, consumer controls the layout -->
<Card>
  <template #header>
    <UserIcon />
    <div>
      <h2>User Profile</h2>
      <p>Active since 2024</p>
    </div>
    <Button @click="handleEdit">Edit</Button>
  </template>
  <template #default>
    <!-- content -->
  </template>
</Card>
```

**Why composition wins:** The configuration approach requires the `Card` to anticipate every possible layout. Slots let the consumer decide the layout.

### v-model and defineModel

**v-model** is Vue's pattern for two-way data binding -- the equivalent of React's controlled components:

```vue
<!-- Parent: two-way binding -->
<script setup lang="ts">
const name = ref('')
</script>
<template>
  <TextInput v-model="name" />
</template>
```

```vue
<!-- TextInput.vue using defineModel (Vue 3.4+) -->
<script setup lang="ts">
const model = defineModel<string>({ required: true })
</script>

<template>
  <input v-model="model" />
</template>
```

For multiple v-model bindings:

```vue
<!-- Parent -->
<UserForm v-model:first-name="first" v-model:last-name="last" />

<!-- UserForm.vue -->
<script setup lang="ts">
const firstName = defineModel<string>('firstName', { required: true })
const lastName = defineModel<string>('lastName', { required: true })
</script>
```

### defineOptions (Vue 3.3+)

`defineOptions` lets you set component options like `name` and `inheritAttrs` directly in `<script setup>`, without needing a second `<script>` block:

```vue
<script setup lang="ts">
// Before Vue 3.3, you needed a separate <script> block for this
defineOptions({
  name: 'UserCard',        // Required for KeepAlive :include
  inheritAttrs: false,     // Required when manually applying $attrs
})
</script>
```

**When you need it:**
- Setting `name` so `<KeepAlive :include="['UserCard']">` works
- Setting `inheritAttrs: false` to control where `$attrs` are applied (e.g., on an inner element instead of the root)

### defineExpose

By default, `<script setup>` components expose nothing to parent template refs. Use `defineExpose` to explicitly expose methods or state:

```vue
<!-- ConfirmDialog.vue -->
<script setup lang="ts">
const isOpen = ref(false)

function open() { isOpen.value = true }
function close() { isOpen.value = false }

// Only expose what the parent needs
defineExpose({ open, close })
</script>
```

```vue
<!-- Parent.vue -->
<script setup lang="ts">
const dialog = useTemplateRef<InstanceType<typeof ConfirmDialog>>('dialog')

function handleDelete() {
  dialog.value?.open()
}
</script>

<template>
  <ConfirmDialog ref="dialog" />
  <button @click="handleDelete">Delete</button>
</template>
```

**Rule:** Only expose what parents actually need. Keep internal state private.

### Teleport

`<Teleport>` renders content at a different place in the DOM tree, outside the component hierarchy. Essential for modals, tooltips, toasts, and notifications that need to escape parent `overflow: hidden` or `z-index` contexts:

```vue
<template>
  <button @click="isOpen = true">Open Modal</button>

  <!-- Renders inside <body>, not inside this component's DOM -->
  <Teleport to="body">
    <div v-if="isOpen" class="modal-overlay" role="dialog" aria-modal="true">
      <div class="modal-content">
        <slot />
        <button @click="isOpen = false">Close</button>
      </div>
    </div>
  </Teleport>
</template>
```

**Key rules:**
- Use `to="body"` for modals, or `to="#modals"` if you have a dedicated container
- The teleported content still has access to the component's reactive state and props
- Events still bubble through the Vue component tree (not the DOM tree)
- Combine with `<Transition>` for enter/leave animations

### Props

- Do not pass more than 5-7 props. If more are needed, group related props into an object or split the component.
- Always use `defineProps<T>()` with a TypeScript interface.
- Provide default values via `withDefaults`, not the runtime props declaration.
- Never spread unknown attrs (`v-bind="$attrs"`) onto DOM elements unless building a design system primitive.

### Conditional Rendering

```vue
<!-- BAD - deeply nested ternary (possible in JSX but hard to read) -->

<!-- GOOD - Vue's template directives make this clean -->
<script setup lang="ts">
interface Props {
  isLoading: boolean
  error: Error | null
  user: User | null
}
const props = defineProps<Props>()
</script>

<template>
  <Spinner v-if="props.isLoading" />
  <ErrorMessage v-else-if="props.error" :message="props.error.message" />
  <Profile v-else-if="props.user" :user="props.user" />
</template>
```

Use `v-show` instead of `v-if` when toggling frequently (keeps the DOM, toggles CSS `display`):

```vue
<!-- v-show: DOM stays, visibility toggles (good for tabs, tooltips) -->
<div v-show="isVisible">Content that toggles often</div>

<!-- v-if: DOM added/removed (good for conditional features) -->
<AdminPanel v-if="user.isAdmin" />
```

### Lists

- **Always** use a unique, stable `:key` (usually `item.id`).
- **Never** use array index as `:key` for dynamic lists:

```vue
<!-- BAD - index keys cause bugs when list is reordered/filtered -->
<li v-for="(item, index) in items" :key="index">
  {{ item.name }}
</li>

<!-- GOOD - stable unique ID preserves component state correctly -->
<li v-for="item in items" :key="item.id">
  {{ item.name }}
</li>
```

---

## 4. State Management

### The Decision Tree

The most common mistake is using the wrong tool for the job. Here is how to decide:

```
What kind of state is it?
|
|-- Server data (API responses, database records)?
|   --> Use TanStack Query (Vue) or VueUse useFetch
|   --> NEVER copy server data into ref, reactive, or Pinia
|
|-- Shared between many components?
|   |-- Simple (theme, auth user, locale)?
|   |   --> provide/inject or a small Pinia store
|   |-- Complex (many actions, many consumers)?
|       --> Pinia store
|
|-- Local to one component (form input, toggle, modal open)?
|   --> ref() or reactive()
|
|-- Complex local state (multiple related values, state machine)?
|   --> reactive() encapsulated in a composable
|
|-- Persisted to localStorage?
|   --> VueUse useLocalStorage or Pinia persistence plugin
```

### ref() and reactive() -- Local Component State

**`ref()`** -- for primitive values or values you need to replace entirely:

```typescript
const isOpen = ref(false)
const name = ref('')
const count = ref(0)
const selectedUser = ref<User | null>(null)
```

**`reactive()`** -- for objects where you mutate properties in place:

```typescript
const form = reactive({
  name: '',
  email: '',
  role: 'user' as 'user' | 'admin',
})

// Mutate directly - Vue tracks this
form.name = 'Alice'
```

**When to use which:**
- **`ref`** for primitives (string, number, boolean) and values you replace (arrays, objects you reassign)
- **`reactive`** for objects you mutate in place (form state, complex objects)
- **`ref`** is generally safer and more predictable -- when in doubt, use `ref`

**Key difference:** `ref` requires `.value` in `<script>` but auto-unwraps in `<template>`. `reactive` does not need `.value` anywhere but loses reactivity if you destructure it.

### provide/inject -- Shared State Without Prop Drilling

provide/inject lets you share data with any component in a subtree without passing props through every level.

**Step 1: Create the composable with InjectionKey**

```typescript
// composables/useAuth.ts
import { provide, inject, ref, readonly, type InjectionKey, type Ref } from 'vue'

interface AuthContext {
  user: Readonly<Ref<User | null>>
  login: (credentials: Credentials) => Promise<void>
  logout: () => void
}

export const AuthKey: InjectionKey<AuthContext> = Symbol('auth')

export function provideAuth() {
  const user = ref<User | null>(null)

  const login = async (credentials: Credentials) => {
    const result = await api.login(credentials)
    user.value = result
  }

  const logout = () => { user.value = null }

  const auth: AuthContext = {
    user: readonly(user),
    login,
    logout,
  }

  provide(AuthKey, auth)
  return auth
}

export function useAuth(): AuthContext {
  const auth = inject(AuthKey)
  if (!auth) {
    throw new Error('useAuth must be used within a component that calls provideAuth()')
  }
  return auth
}
```

**Step 2: Provide in a parent (typically App.vue or a layout)**

```vue
<!-- App.vue -->
<script setup lang="ts">
import { provideAuth } from '@/composables/useAuth'
provideAuth()
</script>
<template>
  <RouterView />
</template>
```

**Step 3: Consume anywhere in the subtree**

```vue
<script setup lang="ts">
import { useAuth } from '@/composables/useAuth'

const { user, logout } = useAuth()
</script>

<template>
  <button v-if="!user" @click="goToLogin">Log in</button>
  <button v-else @click="logout">{{ user.name }}</button>
</template>
```

**Key rules:**
- Always use `InjectionKey<T>` for type safety.
- Always wrap `inject` in a composable with a null-check.
- Use `readonly()` to prevent consumers from mutating provided state.

### Pinia -- App-Wide State

Pinia is the official state management library for Vue 3. It replaces Vuex.

Pinia officially supports both options and setup store syntax. **Setup stores (Composition API style) are preferred** because they offer better TypeScript inference and consistency with `<script setup>`:


```typescript
// stores/counter.ts
import { defineStore } from 'pinia'
import { ref, computed } from 'vue'

export const useCounterStore = defineStore('counter', () => {
  // State
  const count = ref(0)

  // Getters (computed)
  const doubleCount = computed(() => count.value * 2)

  // Actions
  function increment() {
    count.value++
  }

  function reset() {
    count.value = 0
  }

  return { count, doubleCount, increment, reset }
})
```

```vue
<!-- Use in any component - just call the store function -->
<script setup lang="ts">
import { useCounterStore } from '@/stores/counter'

const counter = useCounterStore()
</script>

<template>
  <button @click="counter.increment">{{ counter.count }}</button>
  <p>Double: {{ counter.doubleCount }}</p>
</template>
```

**When to use Pinia vs provide/inject:**
- **provide/inject** -- for scoped state shared within a subtree (auth context, theme)
- **Pinia** -- for global state accessed from anywhere (shopping cart, user preferences, feature flags)

### State Libraries Comparison

| Library | Philosophy | Best For | Learning Curve |
|---|---|---|---|
| **Pinia** | Official, Composition API | All Vue 3 projects (replaces Vuex) | Very low |
| **VueUse** | Composable utilities | Utility state (localStorage, mouse, network) | Very low |
| **Vuex** | Mutations + actions | Legacy Vue 2 projects only | Medium |

**For most projects, start with ref/reactive + Pinia.** Only add more when you hit a real pain point.

---

## 5. Composables

### What Are Composables?

A composable is a function that starts with `use` and encapsulates reactive state and logic. It is Vue's equivalent of React's custom hooks.

```typescript
// Without a composable - logic duplicated in every component
// ComponentA:
const isOnline = ref(true)
onMounted(() => {
  window.addEventListener('online', () => { isOnline.value = true })
  window.addEventListener('offline', () => { isOnline.value = false })
})
onUnmounted(() => {
  // ... remove listeners
})

// With a composable - write once, use everywhere
function useOnlineStatus(): Ref<boolean> {
  const isOnline = ref(navigator.onLine)

  function handleOnline() { isOnline.value = true }
  function handleOffline() { isOnline.value = false }

  onMounted(() => {
    window.addEventListener('online', handleOnline)
    window.addEventListener('offline', handleOffline)
  })

  onUnmounted(() => {
    window.removeEventListener('online', handleOnline)
    window.removeEventListener('offline', handleOffline)
  })

  return isOnline
}

// Now any component can use it:
const isOnline = useOnlineStatus()
```

### When to Extract a Composable

1. **The same logic appears in 2+ components** (DRY principle)
2. **A component is too complex** -- extracting a composable makes the component easier to read
3. **You need to test logic independently** from the UI

### Accepting Flexible Arguments with toValue() (Vue 3.3+)

When writing composables that accept reactive parameters, use `toValue()` to normalize arguments. This lets callers pass a `Ref`, a getter function, or a plain value:

```typescript
import { toValue, type MaybeRefOrGetter } from 'vue'

// BAD: only accepts Ref, forcing callers to wrap plain values
function useFetch(url: Ref<string>) {
  watch(url, (newUrl) => fetch(newUrl))
}

// GOOD: accepts Ref, getter, or plain string
function useFetch(url: MaybeRefOrGetter<string>) {
  watch(
    () => toValue(url),         // normalizes to a plain value
    (newUrl) => fetch(newUrl)
  )
}

// All of these work:
useFetch('/api/users')                     // plain string
useFetch(ref('/api/users'))                // Ref
useFetch(() => `/api/users/${id.value}`)   // getter
```

`MaybeRefOrGetter<T>` is the type alias for `T | Ref<T> | (() => T)`. Use it for all composable parameters that should accept reactive values.

### Watcher Cleanup with onWatcherCleanup (Vue 3.5+)

Vue 3.5 introduced `onWatcherCleanup` as a cleaner way to clean up side effects in watchers:

```typescript
import { onWatcherCleanup } from 'vue'

// Before 3.5: cleanup callback parameter
watch(searchQuery, (query, _old, onCleanup) => {
  const controller = new AbortController()
  fetchResults(query, { signal: controller.signal })
  onCleanup(() => controller.abort())
})

// Vue 3.5+: onWatcherCleanup (works anywhere in the callback)
watch(searchQuery, (query) => {
  const controller = new AbortController()
  fetchResults(query, { signal: controller.signal })
  onWatcherCleanup(() => controller.abort())
})
```

Both approaches work. `onWatcherCleanup` is preferred in new code because it works inside nested functions and does not require the third callback parameter.

### Common Composables to Build

**useLocalStorage** -- Persist state to localStorage:

```typescript
function useLocalStorage<T>(key: string, initialValue: T): Ref<T> {
  const stored = ref<T>((() => {
    const item = localStorage.getItem(key)
    return item ? JSON.parse(item) : initialValue
  })()) as Ref<T>

  watch(stored, (val) => {
    localStorage.setItem(key, JSON.stringify(val))
  }, { deep: true })

  return stored
}

// Usage
const theme = useLocalStorage('theme', 'dark')
theme.value = 'light' // automatically persisted
```

**useDebounce** -- Delay a value update (useful for search inputs):

```typescript
function useDebounce<T>(source: Ref<T>, delay: number): Ref<T> {
  const debounced = ref(source.value) as Ref<T>

  let timer: ReturnType<typeof setTimeout>

  watch(source, (val) => {
    clearTimeout(timer)
    timer = setTimeout(() => { debounced.value = val }, delay)
  })

  onUnmounted(() => clearTimeout(timer))

  return debounced
}

// Usage - only fires API call 300ms after user stops typing
const query = ref('')
const debouncedQuery = useDebounce(query, 300)

watch(debouncedQuery, (val) => {
  if (val) searchAPI(val)
})
```

### VueUse -- The Composable Library

**VueUse** is a collection of 130+ production-ready composables. Before building your own, check if VueUse already has it:

```typescript
import { useLocalStorage, useDark, useDebounce, useFetch, useOnline } from '@vueuse/core'

const isDark = useDark()           // dark mode toggle
const isOnline = useOnline()       // network status
const theme = useLocalStorage('theme', 'light')
```

### Data Composable Factory Pattern

When you have many data-fetching composables with the same structure, extract a factory:

```typescript
import { useQuery, type UseQueryReturnType } from '@tanstack/vue-query'
import type { Ref } from 'vue'

function createDataComposable<TParams, TResponse>(config: {
  key: string
  fetcher: (params: TParams) => Promise<TResponse>
}) {
  return function useData(params: Ref<TParams | null>): UseQueryReturnType<TResponse, Error> {
    return useQuery({
      queryKey: [config.key, params],
      queryFn: () => config.fetcher(params.value!),
      enabled: computed(() => params.value !== null),
    })
  }
}

// Now creating a new data composable is one line:
const useUser = createDataComposable({ key: 'user', fetcher: api.getUser })
const usePosts = createDataComposable({ key: 'posts', fetcher: api.getPosts })
```

### Custom Directives

Custom directives let you add reusable DOM-level behavior. Use them when you need direct DOM manipulation that is not tied to component state:

```typescript
// directives/vFocus.ts
import type { Directive } from 'vue'

export const vFocus: Directive = {
  mounted(el: HTMLElement) {
    el.focus()
  },
}
```

```vue
<script setup lang="ts">
import { vFocus } from '@/directives/vFocus'
</script>

<template>
  <input v-focus />
</template>
```

**When to use directives vs composables:**
- **Directives** -- for DOM-only behavior (focus, intersection observer, click-outside, tooltips). They receive the raw DOM element.
- **Composables** -- for reactive state and logic (data fetching, form validation, timers). They return reactive values.

**Rule of thumb:** If the behavior needs reactive state or returns a value, use a composable. If it only needs to manipulate the DOM element, use a directive.

---

## 6. Data Fetching

### The Golden Rule

**Server data is a cache, not state you own.** Never copy API responses into `ref`, `reactive`, or Pinia. Use a dedicated data-fetching library that handles caching, revalidation, and deduplication.

### Why?

```typescript
// BAD - you now own this data and must manually keep it fresh
const users = ref<User[]>([])
onMounted(async () => {
  users.value = await fetchUsers()
})

// Problems:
// - No caching (refetches on every mount)
// - No background refresh (data goes stale)
// - No deduplication (10 components = 10 requests)
// - No loading/error states built in
// - No retry logic
// - No race condition handling
```

### TanStack Query (Vue)

The most popular data-fetching library, with official Vue support:

```typescript
import { useQuery } from '@tanstack/vue-query'

// In a component's <script setup>
const { data: user, error, isLoading } = useQuery({
  queryKey: ['user', userId],
  queryFn: () => api.getUser(userId.value),
  staleTime: 5 * 60 * 1000, // data is "fresh" for 5 minutes
})
```

**What TanStack Query gives you for free:**
- Caching (same key = same data, no duplicate requests)
- Background revalidation (data stays fresh)
- Focus revalidation (refetches when user returns to the tab)
- Error retry
- Loading/error states
- Mutations with optimistic updates
- Pagination and infinite scroll helpers
- Devtools with visual cache inspector

### VueUse useFetch

A simpler, lighter alternative for basic fetching:

```typescript
import { useFetch } from '@vueuse/core'

const { data, error, isFetching } = useFetch(`/api/users/${userId}`)
  .get()
  .json<User>()
```

### TanStack Query vs VueUse useFetch

| Feature | VueUse useFetch | TanStack Query (Vue) |
|---|---|---|
| Bundle size | ~2 KB (part of VueUse) | ~13 KB |
| Caching | No | Yes |
| Background refresh | No | Yes |
| Mutations | No | Full (optimistic updates, rollback) |
| Pagination | Manual | Built-in `useInfiniteQuery` |
| Devtools | No | Official, visual |
| Learning curve | Very low | Medium |

**Recommendation:** Use VueUse `useFetch` for simple read-only data. Use TanStack Query (Vue) for apps with complex mutations, caching needs, pagination, or when you want devtools.

### Conditional Fetching

Sometimes you need to wait for a value before fetching:

```typescript
// TanStack Query - use the enabled option with a computed
const userId = ref<string | null>(null)

const { data } = useQuery({
  queryKey: ['user', userId],
  queryFn: () => api.getUser(userId.value!),
  enabled: computed(() => !!userId.value), // only fetch when userId exists
})
```

---

## 7. Routing

### Vue Router 4

The official routing library for Vue:

```typescript
// router/index.ts
import { createRouter, createWebHistory } from 'vue-router'

const router = createRouter({
  history: createWebHistory(),
  routes: [
    { path: '/', component: () => import('@/pages/Home.vue') },
    { path: '/users/:id', component: () => import('@/pages/UserProfile.vue') },
    { path: '/:pathMatch(.*)*', component: () => import('@/pages/NotFound.vue') },
  ],
})

export default router
```

**Reading URL parameters:**

```vue
<script setup lang="ts">
import { useRoute } from 'vue-router'

const route = useRoute()
// route.params.id comes from the :id in the route path
</script>

<template>
  <div>User {{ route.params.id }}</div>
</template>
```

**Programmatic navigation:**

```vue
<script setup lang="ts">
import { useRouter } from 'vue-router'

const router = useRouter()

function goToUser(id: string) {
  router.push({ path: `/users/${id}` })
}
</script>
```

**Navigation guards** -- protect routes or fetch data before navigation:

```typescript
// Global guard in router/index.ts
router.beforeEach(async (to, from) => {
  const auth = useAuthStore()
  if (to.meta.requiresAuth && !auth.isLoggedIn) {
    return { path: '/login', query: { redirect: to.fullPath } }
  }
})

// Per-route guard
{
  path: '/admin',
  component: () => import('@/pages/Admin.vue'),
  beforeEnter: (to, from) => {
    const auth = useAuthStore()
    if (!auth.isAdmin) return { path: '/' }
  },
}
```

**Typed routes with `unplugin-vue-router`:**

```typescript
// Automatically generates types from your file-based routes
// No more string-based route names that can go stale
router.push({ name: '/users/[id]', params: { id: '123' } })
```

### Alternatives

| Library | Use Case |
|---|---|
| **Vue Router 4** | SPAs, most common choice |
| **Nuxt 3** | Full-stack Vue with SSR/SSG, file-based routing |
| **VitePress** | Documentation sites |

---

## 8. Styling

### Tailwind CSS (Recommended for Most Projects)

Tailwind provides utility classes that you compose directly in templates. No separate CSS files, no naming conventions to learn.

```vue
<template>
  <div class="rounded-lg border border-gray-200 bg-white p-6 shadow-sm">
    <h2 class="mb-4 text-xl font-semibold text-gray-900">{{ title }}</h2>
    <div class="text-gray-600">
      <slot />
    </div>
  </div>
</template>
```

**Handling conditional classes** with `clsx`:

```vue
<script setup lang="ts">
import clsx from 'clsx'

interface Props {
  variant: 'primary' | 'secondary'
  disabled?: boolean
}
const props = defineProps<Props>()

const classes = computed(() =>
  clsx(
    'rounded px-4 py-2 font-medium',
    props.variant === 'primary' && 'bg-blue-600 text-white',
    props.variant === 'secondary' && 'bg-gray-100 text-gray-800',
    props.disabled && 'cursor-not-allowed opacity-50',
  )
)
</script>

<template>
  <button :class="classes" :disabled="disabled">
    <slot />
  </button>
</template>
```

**Pro tip:** Use `tailwind-merge` alongside `clsx` to resolve conflicting classes:

```typescript
// utils/cn.ts
import { twMerge } from 'tailwind-merge'
import clsx, { type ClassValue } from 'clsx'

export function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
```

### Vue Scoped Styles (Built-in)

Vue SFCs have built-in CSS scoping -- no extra library needed:

```vue
<template>
  <div class="card">
    <h2 class="title">{{ title }}</h2>
  </div>
</template>

<style scoped>
/* These styles only apply to THIS component */
.card {
  border: 1px solid #e5e7eb;
  padding: 1.5rem;
  border-radius: 0.5rem;
}
.title {
  font-size: 1.25rem;
  font-weight: 600;
}
</style>
```

### CSS Modules in Vue

```vue
<template>
  <div :class="$style.card">
    <h2 :class="$style.title">{{ title }}</h2>
  </div>
</template>

<style module>
.card {
  border: 1px solid #e5e7eb;
  padding: 1.5rem;
}
.title {
  font-size: 1.25rem;
}
</style>
```

### Dynamic Styles with v-bind in CSS

Vue allows you to use reactive values directly in `<style>`:

```vue
<script setup lang="ts">
const barWidth = ref('50%')
const themeColor = ref('#3b82f6')
</script>

<template>
  <div class="bar" />
</template>

<style scoped>
.bar {
  width: v-bind(barWidth);
  background-color: v-bind(themeColor);
  height: 20px;
  transition: width 0.3s;
}
</style>
```

### Alternatives

| Approach | Pros | Cons | Best For |
|---|---|---|---|
| **Tailwind CSS** | Fast, consistent, no naming | Long class strings, learning curve | Most projects |
| **Scoped styles** | Built-in, zero config, familiar CSS | Not as reusable, no dynamic logic | Small/medium projects |
| **CSS Modules** | Scoped, zero runtime, familiar syntax | Separate files or `<style module>` | Teams comfortable with CSS |
| **Vanilla Extract** | Type-safe CSS, zero runtime | Build step, newer | TypeScript-heavy projects |
| **UnoCSS** | Tailwind-like, faster build, more flexible | Newer ecosystem | Performance-sensitive projects |

---

## 9. Error Handling

### The Problem

Vue does **not** have a third-party error boundary library like React's `react-error-boundary`. You need to build your own using Vue's built-in `onErrorCaptured` lifecycle hook.

### Custom ErrorBoundary Component

```vue
<!-- components/ErrorBoundary.vue -->
<script setup lang="ts">
import { onErrorCaptured, ref } from 'vue'

interface Props {
  fallbackMessage?: string
}

const props = withDefaults(defineProps<Props>(), {
  fallbackMessage: 'Something went wrong.',
})

const error = ref<Error | null>(null)

onErrorCaptured((err) => {
  error.value = err instanceof Error ? err : new Error(String(err))
  return false // prevent error from propagating further
})

function reset() {
  error.value = null
}
</script>

<template>
  <div v-if="error" role="alert">
    <p>{{ props.fallbackMessage }}</p>
    <pre>{{ error.message }}</pre>
    <button @click="reset">Try again</button>
  </div>
  <slot v-else />
</template>
```

**Where to place error boundaries:**
1. **App level** -- catches anything, shows "reload page" button
2. **Feature level** -- wraps each major feature so one crash does not kill the others
3. **List item level** -- if one item in a list fails to render, the rest still show

```vue
<!-- App.vue -->
<template>
  <ErrorBoundary>
    <Header />
  </ErrorBoundary>
  <ErrorBoundary>
    <RouterView />
  </ErrorBoundary>
  <ErrorBoundary>
    <Footer />
  </ErrorBoundary>
</template>
```

**What `onErrorCaptured` does NOT catch:**
- Async errors in event handlers (use try/catch)
- Errors in `setTimeout` / `setInterval` callbacks
- Errors outside the component tree

### Global Error Handler

Set `app.config.errorHandler` in `main.ts` to catch all unhandled errors:

```typescript
// main.ts
const app = createApp(App)

app.config.errorHandler = (err, instance, info) => {
  console.error('Global error:', err)
  console.error('Component:', instance)
  console.error('Info:', info)
  // Send to error monitoring service (Sentry, etc.)
}

app.mount('#app')
```

### Try/Catch in Event Handlers

Error boundaries only catch rendering errors. For event handlers, use try/catch:

```typescript
async function handleSubmit() {
  try {
    await api.saveUser(formData)
    toast.success('Saved!')
  } catch (error) {
    if (error instanceof ApiError) {
      toast.error(error.message)
    } else {
      toast.error('Something went wrong')
      console.error(error)
    }
  }
}
```

### Custom Error Classes

```typescript
class ApiError extends Error {
  status: number
  endpoint: string

  constructor(message: string, status: number, endpoint: string) {
    super(message)
    this.name = 'ApiError'
    this.status = status
    this.endpoint = endpoint
  }
}

// Now you can handle specific errors:
try {
  await api.getUser(id)
} catch (error) {
  if (error instanceof ApiError && error.status === 404) {
    // user not found - show specific UI
  }
}
```

---

## 10. Performance

### Priority Order

Fix things in this order (highest impact first):

1. **Avoid unnecessary deep reactivity** on large objects
2. **Code split** routes so users only download what they need
3. **Use `computed`** for derived values (automatically memoized)
4. **Lazy load** images and heavy components

### Vue's Reactivity Advantage

**Vue does NOT need `React.memo`, `useCallback`, or `useMemo`.** Vue's reactivity system automatically tracks which reactive values each component depends on. Components only re-render when their specific dependencies change -- not when any parent re-renders.

This is a fundamental architectural difference from React:
- **React:** re-renders flow top-down. Parent re-renders, all children re-render unless wrapped in `React.memo`.
- **Vue:** each component tracks its own dependencies. Parent re-rendering does NOT cause children to re-render unless a prop they use actually changed.

### Code Splitting with Dynamic Imports

**What it does:** Splits your app into smaller JavaScript files that load on demand. Users do not download the Settings page code until they navigate to Settings.

```typescript
// In router/index.ts - every route uses dynamic import
const routes = [
  { path: '/', component: () => import('@/pages/Home.vue') },
  { path: '/settings', component: () => import('@/pages/Settings.vue') },
  { path: '/dashboard', component: () => import('@/pages/Dashboard.vue') },
]
```

You can also use `defineAsyncComponent` for non-route components. For better UX, configure loading and error states:

```typescript
import { defineAsyncComponent } from 'vue'

// Simple usage
const HeavyChart = defineAsyncComponent(() => import('@/components/HeavyChart.vue'))

// With loading/error handling
const HeavyChart = defineAsyncComponent({
  loader: () => import('@/components/HeavyChart.vue'),
  loadingComponent: ChartSkeleton,   // shown while loading
  errorComponent: ChartError,        // shown if loading fails
  delay: 200,                        // delay before showing loading (ms)
  timeout: 10000,                    // timeout before showing error (ms)
})
```

**Rule of thumb:** Always code-split at the route level. It is the lowest-effort, highest-impact optimization.

### computed -- Automatic Memoization

`computed` in Vue is automatically memoized. It only recomputes when its reactive dependencies change:

```typescript
// This only re-filters when products or filter change
const filtered = computed(() =>
  products.value.filter(p => p.name.includes(filter.value))
)
```

**When to use `computed`:**
- Filtering/sorting arrays
- Complex calculations (chart data, aggregations)
- Any value derived from reactive state

You do NOT need to manually memoize in Vue. `computed` handles it.

### KeepAlive -- Cache Component Instances

`KeepAlive` preserves component state when switching between views (tabs, routes):

```vue
<!-- Cache components when switching tabs -->
<KeepAlive>
  <component :is="currentTab" />
</KeepAlive>

<!-- Cache route components -->
<RouterView v-slot="{ Component }">
  <KeepAlive>
    <component :is="Component" />
  </KeepAlive>
</RouterView>

<!-- Limit cache size -->
<KeepAlive :max="5">
  <component :is="currentTab" />
</KeepAlive>
```

### Other Performance Tools

- **`v-once`** -- render once, never update (for static content)
- **`v-memo`** -- skip re-rendering list items when specified values have not changed
- **`shallowRef`** / **`shallowReactive`** -- only track the top-level property, not deep nested values. Use for large objects where you replace the whole value rather than mutating nested properties.

```typescript
// Only triggers reactivity when items.value is replaced, not when items.value[0].name changes
const items = shallowRef<Item[]>([])
items.value = [...items.value, newItem] // triggers update
items.value[0].name = 'new' // does NOT trigger update
```

```vue
<!-- v-memo: only re-render when item.id or selected changes -->
<div v-for="item in list" :key="item.id" v-memo="[item.id, selected === item.id]">
  <p>{{ item.name }}</p>
</div>
```

### Transition and TransitionGroup

Vue provides built-in components for animating enter/leave and list changes. Use CSS transitions for most cases:

```vue
<!-- Single element enter/leave -->
<Transition name="fade">
  <div v-if="isVisible">Content</div>
</Transition>

<style>
.fade-enter-active, .fade-leave-active {
  transition: opacity 0.3s ease;
}
.fade-enter-from, .fade-leave-to {
  opacity: 0;
}
</style>
```

```vue
<!-- List animations -->
<TransitionGroup name="list" tag="ul">
  <li v-for="item in items" :key="item.id">{{ item.name }}</li>
</TransitionGroup>

<style>
.list-enter-active, .list-leave-active {
  transition: all 0.3s ease;
}
.list-enter-from, .list-leave-to {
  opacity: 0;
  transform: translateX(-30px);
}
.list-leave-active {
  position: absolute;   /* prevents layout shift during leave */
}
</style>
```

**Guidelines:**
- Use `<Transition>` for single element enter/leave (modals, dropdowns, alerts)
- Use `<TransitionGroup>` for list animations (adding/removing/reordering items)
- Prefer CSS transitions over JavaScript hooks for simple animations
- Always provide a unique `:key` on `<TransitionGroup>` children
- Use `mode="out-in"` on `<Transition>` when swapping between two elements to avoid overlap

---

## 11. Testing

### Why Test?

Tests are a safety net. They let you change code with confidence that you have not broken anything. They catch bugs before users do. They also serve as documentation -- a test shows how a component is supposed to behave.

### The Testing Pyramid

```
         /  E2E  \         Few (slow, expensive, high confidence)
        /----------\
       / Integration \     Most valuable (medium speed, high confidence)
      /----------------\
     /    Unit Tests     \  Many (fast, low confidence per test)
    /----------------------\
```

- **Unit tests** -- test a single composable, utility, or store in isolation
- **Integration tests** -- test a component or page as a whole (render + interactions)
- **E2E tests** -- test the entire app in a real browser

**The most valuable layer is integration tests.** They test what users actually do.

### Testing Library for Vue

`@testing-library/vue` encourages testing components the way users interact with them:

```bash
npm install -D vitest @testing-library/vue @testing-library/jest-dom @testing-library/user-event jsdom
```

**Basic test:**

```typescript
import { render, screen } from '@testing-library/vue'
import userEvent from '@testing-library/user-event'
import Counter from './Counter.vue'

test('increments count when button is clicked', async () => {
  const user = userEvent.setup()

  render(Counter)

  const button = screen.getByRole('button', { name: /increment/i })
  expect(screen.getByText('Count: 0')).toBeInTheDocument()

  await user.click(button)

  expect(screen.getByText('Count: 1')).toBeInTheDocument()
})
```

### Vue Test Utils (Alternative)

`@vue/test-utils` is the official testing utility from the Vue team. It provides more Vue-specific helpers:

```typescript
import { mount } from '@vue/test-utils'
import Counter from './Counter.vue'

test('increments count', async () => {
  const wrapper = mount(Counter)
  expect(wrapper.text()).toContain('Count: 0')

  await wrapper.find('button').trigger('click')

  expect(wrapper.text()).toContain('Count: 1')
})
```

### Query Priority

When finding elements in tests, use this order (from best to worst):

1. **`getByRole`** -- finds by ARIA role. Best because it mirrors how screen readers see the page.
2. **`getByLabelText`** -- finds form inputs by their label.
3. **`getByText`** -- finds by visible text content.
4. **`getByTestId`** -- escape hatch. Only use when the above do not work.

### Testing Composables

```typescript
import { renderHook } from '@testing-library/vue'
import { useCounter } from './useCounter'

test('should increment counter', () => {
  const { result } = renderHook(() => useCounter())

  expect(result.count.value).toBe(0)

  result.increment()

  expect(result.count.value).toBe(1)
})
```

### E2E Testing with Playwright

For critical user flows (login, checkout, form submission), use Playwright:

```bash
npm install -D @playwright/test
```

```typescript
import { test, expect } from '@playwright/test'

test('user can log in', async ({ page }) => {
  await page.goto('/login')
  await page.getByLabel('Email').fill('user@example.com')
  await page.getByLabel('Password').fill('password123')
  await page.getByRole('button', { name: 'Sign In' }).click()
  await expect(page.getByText('Welcome back')).toBeVisible()
})
```

### Test Framework Alternatives

| Framework | Best For |
|---|---|
| **Vitest** | Vite projects (fast, Vite-native, Jest-compatible API) |
| **Jest** | Webpack projects, legacy codebases |
| **Playwright** | E2E testing, cross-browser |
| **Cypress** | E2E testing, visual, great DX but single-tab only |

---

## 12. Accessibility

### Why It Matters

Accessibility (often abbreviated **a11y**) means making your app usable by everyone, including people who use screen readers, keyboard navigation, or other assistive technologies. It is a legal requirement in many jurisdictions and a professional standard.

### Quick Wins

1. **Use semantic HTML** -- use `<button>` for buttons (not `<div @click>`), `<a>` for links, `<nav>` for navigation, `<main>` for main content.

```vue
<!-- BAD - div is not focusable, not announced by screen readers -->
<div @click="handleClick" class="btn">Submit</div>

<!-- GOOD - button is focusable, keyboard-operable, announced correctly -->
<button @click="handleClick">Submit</button>
```

2. **Add labels to interactive elements:**

```vue
<!-- Icon-only button MUST have an aria-label -->
<button aria-label="Close modal" @click="onClose">
  <CloseIcon />
</button>

<!-- Form inputs MUST have labels -->
<!-- Note: Vue uses standard `for`, NOT React's `htmlFor` -->
<label for="email">Email</label>
<input id="email" type="email" />
```

3. **Handle keyboard navigation** -- users must be able to use Tab, Enter, Escape, and Arrow keys.

4. **Add alt text to images:**

```vue
<!-- Informative image -->
<img src="/chart.png" alt="Monthly revenue chart showing 15% growth" />

<!-- Decorative image (no information - use empty alt) -->
<img src="/decorative-line.png" alt="" />
```

### SSR-Safe IDs with useId() (Vue 3.5+)

When linking `<label>` to `<input>`, you need unique IDs. Hardcoding them breaks when a component is reused. `Math.random()` generates different IDs on server vs client, causing hydration mismatches. `useId()` generates stable, unique IDs that are safe for SSR:

```vue
<script setup lang="ts">
import { useId } from 'vue'

const emailId = useId()
const passwordId = useId()
</script>

<template>
  <div>
    <label :for="emailId">Email</label>
    <input :id="emailId" type="email" />
  </div>
  <div>
    <label :for="passwordId">Password</label>
    <input :id="passwordId" type="password" />
  </div>
</template>
```

**When to use it:**
- Linking `<label>` and `<input>` in reusable form components
- `aria-labelledby` and `aria-describedby` references
- Any case where you need a unique DOM ID that works with SSR

### Use a Headless UI Library

Building accessible modals, dropdowns, and comboboxes from scratch is extremely difficult. Use a library:

| Library | Style | Description |
|---|---|---|
| **Headless UI (Vue)** | Unstyled | By the Tailwind team, Vue version available |
| **Radix Vue** | Unstyled | Vue port of Radix UI, extremely thorough |
| **PrimeVue** | Styled/Themeable | Full-featured, accessible components |
| **Naive UI** | Styled | TypeScript-first, comprehensive |
| **shadcn-vue** | Pre-styled (Tailwind) | Uses Radix Vue under the hood |

These libraries handle focus trapping, keyboard navigation, ARIA attributes, and screen reader announcements automatically.

### Enforce with ESLint

Add `eslint-plugin-vuejs-accessibility` to catch common issues automatically:

```bash
npm install -D eslint-plugin-vuejs-accessibility
```

```javascript
// eslint.config.js
import vueA11y from 'eslint-plugin-vuejs-accessibility'

export default [
  ...vueA11y.configs['flat/recommended'],
  // ... other configs
]
```

---

## 13. Security

### XSS (Cross-Site Scripting)

XSS is the most common web vulnerability. It happens when an attacker injects JavaScript into your page, usually through user-generated content.

**Vue protects you by default** -- template interpolation auto-escapes content:

```vue
<script setup lang="ts">
const userInput = '<script>alert("hacked")<\/script>'
</script>

<template>
  <!-- SAFE - Vue escapes this, renders as text -->
  <div>{{ userInput }}</div>
  <!-- Renders as escaped text, script does NOT execute -->
</template>
```

**The dangerous Vue directive is `v-html`.** It renders raw HTML without escaping:

```vue
<!-- DANGEROUS - renders raw HTML, script can execute -->
<div v-html="userContent" />

<!-- SAFE - sanitize with DOMPurify first -->
<script setup lang="ts">
import DOMPurify from 'dompurify'
const clean = computed(() => DOMPurify.sanitize(userContent.value))
</script>
<template>
  <div v-html="clean" />
</template>
```

**Enforce with ESLint:**

```javascript
rules: {
  'vue/no-v-html': 'warn', // warns when v-html is used
}
```

### Authentication Tokens

| Storage | XSS Safe? | CSRF Safe? | Recommendation |
|---|---|---|---|
| **HttpOnly cookie** | Yes (JS cannot read it) | Needs CSRF token | Best for public apps |
| **In-memory variable** | Partly (lost on refresh) | Yes | OK for internal/SSO apps |
| **localStorage** | No (any script can read it) | Yes | Avoid for public apps |

### Other Security Tips

- **Validate all user input** on the server. Client-side validation is for UX, not security.
- **Never put secrets** (API keys, passwords) in frontend code. Use environment variables that the server injects.
- **Use Content Security Policy (CSP)** headers to prevent inline script execution.
- **Keep dependencies updated** -- run `npm audit` regularly.

---

## 14. Build Tooling and DX

### Vite (The Default for Vue)

Vite was created by Evan You (Vue's creator) and is the standard build tool for Vue projects:

```bash
npm create vue@latest my-app
```

This uses `create-vue`, the official scaffolding tool. It lets you select TypeScript, Vue Router, Pinia, ESLint, and Prettier during setup.

**What Vite gives you:**
- Development server that starts in milliseconds (uses native ES modules)
- Hot Module Replacement -- see changes instantly without losing state
- TypeScript support out of the box
- Production build with code splitting and minification
- Plugin ecosystem (SVG as components, SSL for localhost, etc.)

### Essential Developer Tooling

| Tool | Purpose | Install |
|---|---|---|
| **ESLint** | Catches bugs and enforces rules | `npm install -D eslint` |
| **Prettier** | Formats code consistently | `npm install -D prettier` |
| **Husky** | Runs scripts on git hooks | `npm install -D husky` |
| **lint-staged** | Runs linters on staged files only | `npm install -D lint-staged` |
| **Vue DevTools** | Inspect components, state, routes, Pinia stores | Browser extension or `vite-plugin-vue-devtools` |

**Vue DevTools** is essential for development. The browser extension (Chrome/Firefox) lets you inspect the component tree, reactive state, Pinia stores, Vue Router, and event timelines. For Vite projects, `vite-plugin-vue-devtools` embeds the devtools directly in your app with additional features like component inspector overlay and asset management.

**Pre-commit hook setup:**

```bash
npx husky init
echo "npx lint-staged" > .husky/pre-commit
```

```json
// package.json
{
  "lint-staged": {
    "*.{ts,vue}": ["eslint --fix", "prettier --write"],
    "*.{json,md,css}": ["prettier --write"]
  }
}
```

### ESLint Configuration for Vue

```javascript
// eslint.config.js
import js from '@eslint/js'
import vue from 'eslint-plugin-vue'
import vueTsEslintConfig from '@vue/eslint-config-typescript'
import vueA11y from 'eslint-plugin-vuejs-accessibility'
import importSort from 'eslint-plugin-simple-import-sort'

export default [
  js.configs.recommended,
  ...vue.configs['flat/recommended'],
  ...vueTsEslintConfig(),
  ...vueA11y.configs['flat/recommended'],
  {
    rules: {
      'vue/no-v-html': 'warn',
      'vue/component-name-in-template-casing': ['error', 'PascalCase'],
      'vue/define-macros-order': 'error',
      'import/no-cycle': 'error',
      'simple-import-sort/imports': 'error',
      'no-console': ['warn', { allow: ['warn', 'error'] }],
    },
  },
]
```

### Alternatives

| Tool | Use Case |
|---|---|
| **Vite** | New projects (recommended default) |
| **Nuxt 3** | Full-stack Vue with SSR, API routes, file-based routing |
| **VitePress** | Documentation sites |
| **Quasar** | Vue framework with built-in UI components |

---

## 15. Gotchas and Common Mistakes

### 1. Reactivity Loss When Destructuring Props

```vue
<script setup lang="ts">
const props = defineProps<{ name: string; count: number }>()

// BAD - loses reactivity in Vue < 3.5
const { name } = props
watch(() => name, (val) => { console.log(val) })
// `name` is a plain string, not reactive. The watch never fires.

// GOOD - access via props object
watch(() => props.name, (val) => { console.log(val) })

// GOOD - use toRefs to keep reactivity
const { name } = toRefs(props)
watch(name, (val) => { console.log(val) })
</script>
```

**Note:** Vue 3.5+ makes destructured props reactive by default (Reactive Props Destructure). This is unrelated to the experimental Reactivity Transform (`$ref`, `$computed`), which was dropped in Vue 3.4.

### 2. Forgetting `.value` with ref

```typescript
const count = ref(0)

// BAD - logs the Ref object, not the number
console.log(count) // Ref { value: 0 }

// GOOD - access .value in script
console.log(count.value) // 0

// In <template>, .value is automatic:
// {{ count }} works, no .value needed
```

### 3. Losing Reactivity with reactive() Destructuring

```typescript
const state = reactive({ count: 0, name: 'Alice' })

// BAD - destructuring breaks reactivity
const { count } = state
// `count` is now a plain number (0), not reactive

// GOOD - use toRefs
const { count } = toRefs(state)
// count is now Ref<number>, stays reactive

// GOOD - access directly
state.count++
```

### 4. Not Cleaning Up in onUnmounted

If your code sets up a subscription, timer, or event listener, you must clean it up:

```typescript
// BAD - event listener never removed, causes memory leak
onMounted(() => {
  window.addEventListener('resize', handleResize)
})

// GOOD - cleanup in onUnmounted
onMounted(() => {
  window.addEventListener('resize', handleResize)
})
onUnmounted(() => {
  window.removeEventListener('resize', handleResize)
})
```

### 5. Using v-if and v-for on the Same Element

In Vue 3, `v-if` has higher priority than `v-for`. This means `v-if` cannot access the iteration variable:

```vue
<!-- BAD - v-if runs before v-for, `item` is not available -->
<li v-for="item in items" v-if="item.active" :key="item.id">
  {{ item.name }}
</li>

<!-- GOOD - use computed to filter first -->
<script setup lang="ts">
const activeItems = computed(() => items.value.filter(i => i.active))
</script>
<template>
  <li v-for="item in activeItems" :key="item.id">
    {{ item.name }}
  </li>
</template>

<!-- GOOD - wrap in <template> if you must use v-if -->
<template v-for="item in items" :key="item.id">
  <li v-if="item.active">{{ item.name }}</li>
</template>
```

### 6. Using Index as Key in v-for

```vue
<!-- BAD - if items are reordered, Vue confuses which item is which -->
<li v-for="(item, index) in items" :key="index">
  <input v-model="item.name" />
</li>

<!-- GOOD - use a unique, stable identifier -->
<li v-for="item in items" :key="item.id">
  <input v-model="item.name" />
</li>
```

**Why it matters:** Vue uses `:key` to track which items changed, were added, or were removed. If you use index as key and the list is reordered, Vue will update the wrong components -- causing visual bugs, lost input state, or incorrect animations.

### 7. Unnecessary Watchers (Use computed Instead)

```typescript
// BAD - using watch to derive state (unnecessary watcher + extra ref)
const firstName = ref('')
const lastName = ref('')
const fullName = ref('')
watch([firstName, lastName], ([f, l]) => {
  fullName.value = `${f} ${l}`
})

// GOOD - calculate with computed (no extra ref, no watcher needed)
const firstName = ref('')
const lastName = ref('')
const fullName = computed(() => `${firstName.value} ${lastName.value}`)
```

**Rule of thumb:** If you can calculate something from existing reactive state, use `computed`. Only use `watch` for **side effects** (API calls, logging, DOM manipulation).

### 8. Top-Level Await in script setup Requires Suspense

```vue
<!-- This component uses top-level await -->
<script setup lang="ts">
const data = await fetchSomething() // makes the component async
</script>

<!-- Parent MUST wrap it in Suspense -->
<template>
  <Suspense>
    <AsyncComponent />
    <template #fallback>
      <Spinner />
    </template>
  </Suspense>
</template>
```

If you forget the `<Suspense>` wrapper, the component will not render and you may get confusing errors.

**Suspense with error handling:**

```vue
<script setup lang="ts">
import { onErrorCaptured, ref } from 'vue'

const error = ref<Error | null>(null)

onErrorCaptured((err) => {
  error.value = err instanceof Error ? err : new Error(String(err))
  return false
})
</script>

<template>
  <div v-if="error" role="alert">
    <p>Failed to load: {{ error.message }}</p>
  </div>
  <Suspense v-else>
    <AsyncComponent />
    <template #fallback>
      <Spinner />
    </template>
  </Suspense>
</template>
```

**Note:** `<Suspense>` is still an experimental feature as of Vue 3.5. Its API may change in future releases. For most data-fetching needs, prefer TanStack Query (which handles loading/error states without Suspense).

---

## 16. Recommended Stack

### Starter Stack (Small-Medium Projects)

| Concern | Tool | Why |
|---|---|---|
| **Framework** | Vue 3.4+ + Vite | Official build tool, fast DX |
| **Language** | TypeScript (strict mode) | Catches bugs before runtime |
| **Routing** | Vue Router 4 | Official, well-documented |
| **State** | ref/reactive + Pinia | Simple built-in + official global state |
| **Data fetching** | TanStack Query (Vue) | Caching, revalidation, error handling for free |
| **Styling** | Tailwind CSS | Fast to write, consistent, no naming overhead |
| **UI components** | Radix Vue or PrimeVue | Accessible, Vue-native |
| **Forms** | VeeValidate + Zod or FormKit | Vue-native form validation |
| **Testing** | Vitest + @testing-library/vue | Fast, Vite-native, user-centric |
| **E2E testing** | Playwright | Cross-browser, reliable |
| **Linting** | ESLint + vue + vuejs-accessibility | Catches bugs and enforces architecture |
| **Formatting** | Prettier | Consistent code style, no arguments |
| **Git hooks** | Husky + lint-staged | Quality gates before every commit |

### When to Add More

| When you need... | Add... |
|---|---|
| Server-side rendering | Nuxt 3 |
| Complex forms with validation | FormKit or VeeValidate + Zod |
| Internationalization | vue-i18n |
| Animation | Vue Transition (built-in) or Motion One |
| Charts | vue-chartjs (Chart.js) or vue-echarts (ECharts) |
| Component documentation | Storybook or Histoire (Vue-native) |
| Error monitoring | Sentry (Vue plugin) |
| 130+ utility composables | VueUse |

---

## Quick Reference Cheat Sheet

### Must-Do for Every Project
- [ ] TypeScript strict mode
- [ ] ESLint with vue, vuejs-accessibility, and import/no-cycle
- [ ] Prettier + Husky + lint-staged
- [ ] ErrorBoundary.vue component using onErrorCaptured
- [ ] Route-level code splitting with dynamic imports
- [ ] Data fetching via TanStack Query or VueUse (not raw onMounted + ref)
- [ ] Semantic HTML and ARIA labels on icon buttons
- [ ] At least integration tests for critical user flows

### Never Do
- [ ] Copy server data into ref, reactive, or Pinia
- [ ] Use `any` without a documented reason
- [ ] Use array index as `:key` for dynamic v-for lists
- [ ] Skip cleanup in onUnmounted when setting up subscriptions
- [ ] Render unsanitized HTML with v-html
- [ ] Store auth tokens in localStorage for public apps
- [ ] Ship without error boundaries

### Rules of Thumb
- **State:** Keep it as local as possible. Lift only when needed.
- **Watchers:** Only for side effects. Calculate everything else with `computed`.
- **Performance:** Vue tracks dependencies automatically -- you rarely need manual optimization.
- **Testing:** Test behavior, not implementation. Query by role, not by test ID.
- **Components:** Single responsibility. Composition via slots.
- **Structure:** Colocate code. Promote to shared only when reused.
