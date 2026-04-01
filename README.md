# Vue-with-AI

A comprehensive `CLAUDE.md` template that enforces modern Vue 3 best practices when using [Claude Code](https://docs.anthropic.com/en/docs/claude-code) (Anthropic's AI coding assistant). Drop it into any Vue project and Claude will automatically follow production-grade conventions for TypeScript, state management, accessibility, security, testing, and more.

## Why

Claude Code reads `CLAUDE.md` files in your working directory and follows the instructions within them. Without guardrails, AI-generated Vue code can introduce subtle issues: `any` types, missing error handling, raw `onMounted` + `ref` for data fetching, inaccessible markup, unsanitized `v-html`, and more.

This template codifies the conventions that experienced Vue teams enforce through code review -- so Claude follows them from the first line of code.

## What It Covers

| Area | Key Rules |
|---|---|
| **TypeScript** | Strict mode enforced, no `any`, discriminated unions, exhaustive switch guards, `defineProps<T>()` generics |
| **Components** | Single responsibility, `<script setup lang="ts">`, slots over config props, `defineModel`, `defineOptions`, `defineExpose`, `Teleport`, max 7 props, stable `:key` |
| **State Management** | Decision tree: TanStack Query for server data, ref/reactive for local, Pinia for shared -- never store derived state |
| **Composables** | Extract reusable logic, `useXxx` naming, `toValue()` for flexible params, cleanup in `onUnmounted` |
| **Data Fetching** | Always use TanStack Query (Vue) or VueUse useFetch, conditional fetching, typed composable wrappers |
| **Error Handling** | Custom `ErrorBoundary.vue` with `onErrorCaptured`, `app.config.errorHandler`, try/catch for async |
| **Performance** | Route-level code splitting, `computed` for derived values, `KeepAlive`, no premature optimization |
| **Accessibility** | Semantic HTML, ARIA labels, `useId()` for SSR-safe IDs, headless UI libraries for complex widgets, `eslint-plugin-vuejs-accessibility` |
| **Security** | No `v-html` with user content, no tokens in localStorage, input validation, CSP headers |
| **Testing** | Integration tests for critical flows, `@testing-library/vue` with role-based queries, Playwright for E2E |
| **Styling** | Tailwind with `cn()` utility, `<style scoped>`, CSS Modules guidance, no runtime CSS-in-JS |
| **Tooling** | ESLint with `eslint-plugin-vue` + `vuejs-accessibility`, Prettier, Husky + lint-staged, Vite config |
| **Project Structure** | Feature-based layout, colocation, composables/stores/plugins directories, import cycle prevention |
| **Build & Deployment** | Environment variable safety, bundle size budgets, source map policy, CI/CD guardrails |
| **Large Project Maintenance** | Dependency management, dead code removal, incremental migration, refactoring discipline |

It also includes:
- **Token-efficient output rules** adapted from [claude-token-efficient](https://github.com/drona23/claude-token-efficient) -- reduces verbosity (~63% fewer tokens) by eliminating sycophantic openers, restated questions, unsolicited suggestions, and Unicode artifacts
- A **16-step new project setup checklist**
- Rules for **working on existing projects** (follow existing conventions first)
- A **14-point completion checklist** Claude runs before declaring work done
- A **project-specific overrides section** you can customize

## Installation

### Option 1: Copy the file (quickest)

```bash
# From your Vue project root:
curl -o CLAUDE.md https://raw.githubusercontent.com/maxart/Vue-with-AI/main/VUE_CLAUDE_MD_TEMPLATE.md
```

### Option 2: Clone and copy

```bash
git clone https://github.com/maxart/Vue-with-AI.git
cp Vue-with-AI/VUE_CLAUDE_MD_TEMPLATE.md /path/to/your-vue-project/CLAUDE.md
```

### Option 3: Manual

1. Download `VUE_CLAUDE_MD_TEMPLATE.md` from this repo
2. Place it in the **root** of your Vue project
3. Rename it to `CLAUDE.md`

That's it. Claude Code will read it automatically on every interaction.

## How It Works

Claude Code loads `CLAUDE.md` files from the working directory (and parent directories) at the start of every conversation. The instructions inside become part of Claude's system context -- they apply to the main agent and all sub-agents working in the project.

```
your-vue-project/
  CLAUDE.md          <-- Claude reads this automatically
  src/
    components/
    composables/
    stores/
    pages/
    ...
  package.json
```

**No slash commands, no manual activation, no configuration.** If the file exists, Claude follows it.

### Scope

| Placement | Effect |
|---|---|
| Project root | Applies to all work in the project |
| `src/` subdirectory | Applies only when working in `src/` |
| Multiple levels | Rules stack -- deeper files add to (or override) parent rules |

## Customization

The template is designed to be customized. Edit it to match your team's conventions.

### Project-Specific Overrides

The bottom of the template has a `Project-Specific Overrides` section. Uncomment and fill in your project's details:

```markdown
## Project-Specific Overrides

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
```

### Removing Rules

If a rule conflicts with your project, delete it. The template is a starting point, not a straitjacket. For example:

- Using Vuex on a legacy project? Update the state management section.
- No Tailwind? Remove the Tailwind-specific styling rules.
- Using Nuxt? Add Nuxt-specific conventions to the overrides section.

### Adding Rules

Add project-specific rules anywhere in the file. Claude treats the entire document as instructions. Examples of things to add:

- API endpoint conventions
- Git branching strategy
- Deployment constraints
- Design system component usage rules
- Feature flag patterns

## What Changes in Practice

### Without `CLAUDE.md`

Claude generates code that works but may:
- Use `any` types when uncertain
- Fetch data in `onMounted` + `ref` instead of TanStack Query
- Skip error handling (no `ErrorBoundary.vue`, no `app.config.errorHandler`)
- Use `<div @click>` instead of `<button>`
- Forget cleanup in `onUnmounted`
- Use array index as `:key` in dynamic v-for lists
- Skip route-level code splitting
- Leave `console.log` in production code
- Hardcode API URLs instead of using environment variables
- Add heavy dependencies without checking size impact
- Modify CI/CD pipelines without warning
- Do big-bang refactors when incremental migration is safer

### With `CLAUDE.md`

Claude follows the rules in the template and:
- Uses strict TypeScript with `defineProps<T>()` and `defineEmits<T>()`
- Fetches data through TanStack Query (Vue) or VueUse composables
- Adds error boundaries using `onErrorCaptured`
- Uses semantic HTML and ARIA attributes
- Cleans up all subscriptions and timers in `onUnmounted`
- Uses stable unique `:key` for v-for items
- Code-splits routes with dynamic imports
- Uses environment variables for all config, never hardcodes URLs or secrets
- Checks dependency size before adding packages
- Flags tech debt instead of silently fixing it
- Asks before modifying CI/CD or deployment configs
- Runs the 14-point completion checklist before finishing

## Companion Files

This repo also includes reference material that informed the template:

| File | Description |
|---|---|
| `VUE_CLAUDE_MD_TEMPLATE.md` | The main template -- copy this to your project as `CLAUDE.md` |
| `VUE_BEST_PRACTICES_GUIDE.md` | A ~2,000-line tutorial covering all the best practices in detail, with code examples, explanations, alternatives, and gotchas. Useful for learning or onboarding. |

## Compatibility

- **Claude Code**: CLI, desktop app, web app, and IDE extensions (VS Code, JetBrains)
- **Vue**: 3.4+
- **TypeScript**: 5.x
- **Build tools**: Vite, Nuxt 3, or any bundler
- **Styling**: Tailwind CSS, scoped styles, CSS Modules, or any approach (customize the styling section)

## FAQ

**Q: Does this work with Nuxt 3?**
Yes. The rules are Vue-focused and apply regardless of the meta-framework. You may want to add Nuxt-specific rules to the overrides section (e.g., auto-imports, server routes, `useFetch` vs TanStack Query).

**Q: Does this slow down Claude?**
No. `CLAUDE.md` is loaded once at conversation start. The file is ~1,000 lines of text -- negligible in Claude's context window.

**Q: Can I use this with other AI coding tools?**
The file is designed for Claude Code specifically (which reads `CLAUDE.md`), but the content is standard Vue best practices. You could adapt it for other tools that support project-level instruction files (e.g., Cursor's `.cursorrules`, Windsurf's `.windsurfrules`, GitHub Copilot's `.github/copilot-instructions.md`).

**Q: How do I keep this up to date?**
Star/watch this repo for updates. When Vue conventions evolve (e.g., Vue Vapor mode becomes stable), this template will be updated. You can pull the latest version and merge changes into your project's `CLAUDE.md`.

**Q: What if Claude ignores a rule?**
`CLAUDE.md` instructions are high-priority but not absolute -- Claude may deviate if a rule conflicts with an explicit user request. If Claude consistently ignores a rule, make it more specific or add an example. Rules with code examples are followed more reliably than abstract guidelines.

## Further Reading

Resources that informed this template:

### Architecture

- [Vue.js Documentation](https://vuejs.org/) -- Official docs, especially [Composition API FAQ](https://vuejs.org/guide/extras/composition-api-faq.html) and [Reactivity in Depth](https://vuejs.org/guide/extras/reactivity-in-depth.html)
- [Pinia Documentation](https://pinia.vuejs.org/) -- Official state management
- [Vue Router Documentation](https://router.vuejs.org/) -- Official routing

### Component Libraries

Accessible, Vue-native component libraries the template recommends:

| Library | Links | Notes |
|---|---|---|
| **Headless UI (Vue)** | [headlessui.com](https://headlessui.com/) | By the Tailwind team. Vue version available. |
| **Radix Vue** | [radix-vue.com](https://www.radix-vue.com/) | Vue port of Radix UI. Unstyled, accessible. |
| **PrimeVue** | [primevue.org](https://primevue.org/) | Full-featured, accessible, themeable. |
| **Naive UI** | [naiveui.com](https://www.naiveui.com/) | TypeScript-first, comprehensive. |
| **shadcn-vue** | [shadcn-vue.com](https://www.shadcn-vue.com/) | Vue port of shadcn/ui. Tailwind + Radix Vue. |

### Utilities

- [VueUse](https://vueuse.org/) -- Collection of 130+ Vue composables (useLocalStorage, useFetch, useDark, etc.)
- [TanStack Query (Vue)](https://tanstack.com/query/latest/docs/framework/vue/overview) -- Data fetching with caching, revalidation

### Token Efficiency

- [claude-token-efficient](https://github.com/drona23/claude-token-efficient) -- Drop-in `CLAUDE.md` rules that reduce Claude's output verbosity by ~63%. The "Output and Efficiency" section of our template integrates the coding profile rules from this project.

### Other References

- [Vue.js Documentation](https://vuejs.org/) -- Official docs
- [VeeValidate](https://vee-validate.logaretm.com/v4/) -- Vue form validation
- [FormKit](https://formkit.com/) -- Vue form framework
- [eslint-plugin-vuejs-accessibility](https://github.com/vue-a11y/eslint-plugin-vuejs-accessibility) -- Accessibility linting for Vue templates

## License

MIT
