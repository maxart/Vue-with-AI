# Vue-with-AI

A `CLAUDE.md` template that teaches [Claude Code](https://docs.anthropic.com/en/docs/claude-code) modern Vue 3 best practices. Drop it into any Vue project and Claude will follow production-grade conventions for TypeScript, state management, accessibility, security, testing, and more — automatically, on every interaction.

## Why

Claude Code reads `CLAUDE.md` from your working directory and applies its rules to every conversation (including sub-agents). Without guardrails, AI-generated Vue code can drift: `any` types, raw `onMounted` + `ref` data fetching, inaccessible markup, unsanitized `v-html`, missing cleanup, and more. This template codifies the conventions experienced Vue teams enforce in code review, so Claude follows them from the first line.

## Two Versions

Pick the one that fits your project.

| File | Size | Contains | Best for |
|---|---|---|---|
| [`CLAUDE.md.FULL`](./CLAUDE.md.FULL) | 37,886 chars | All rules **plus BAD/GOOD code examples** | Projects where you want Claude to pattern-match from examples, or onboarding human devs alongside Claude |
| [`CLAUDE.md.SHORT`](./CLAUDE.md.SHORT) | 17,455 chars | All rules, **no code examples** | Context-sensitive projects, large monorepos, or when you already trust Claude to apply Vue idioms correctly |

Both files cover the **same rules** — the only difference is whether each rule is illustrated with a BAD/GOOD code block. Rules that lived inside code-only examples in the FULL version were folded into prose in SHORT, so no guidance is lost.

<details>
<summary><strong>What's inside (click to expand)</strong></summary>

| Area | Key rules |
|---|---|
| **Output & Efficiency** | Token-efficient responses (adapted from [claude-token-efficient](https://github.com/drona23/claude-token-efficient)), no sycophantic fluff, ASCII-safe output |
| **Code Quality** | Early returns, no `enum`, files under 200 lines, naming conventions (PascalCase / camelCase / UPPER_SNAKE_CASE) |
| **TypeScript** | Strict mode, no `any`, `defineProps<T>()` generics, discriminated unions, exhaustive switch guards, native DOM event types |
| **Components** | `<script setup lang="ts">`, slots over config props, `defineModel`, `defineOptions`, `defineExpose`, `useTemplateRef`, `Teleport`, max 7 props |
| **State Management** | Decision tree (TanStack Query for server data, `ref`/`reactive` for local, Pinia for shared), `InjectionKey<T>` typed provide/inject, setup-syntax Pinia stores |
| **Composables & Lifecycle** | `watch` vs `watchEffect`, `computed` for derived values, `toValue()` + `MaybeRefOrGetter<T>`, factory pattern for data-fetching composables |
| **Data Fetching** | TanStack Query only, conditional fetching, typed composable wrappers, all states (loading/error/empty) handled |
| **Error Handling** | `ErrorBoundary.vue` via `onErrorCaptured`, `app.config.errorHandler`, custom `ApiError` class, 422 -> field errors |
| **Performance** | Route-level code splitting, stable `:key`, `KeepAlive` / `v-memo` / `shallowRef` when relevant, no React-style manual memoization |
| **Accessibility** | Semantic HTML, ARIA labels, `useId()` for SSR-safe IDs, headless UI library recommendations, `eslint-plugin-vuejs-accessibility` |
| **Security** | No `v-html` with user content, HttpOnly cookies over localStorage, URL-protocol validation, `npm audit`, CSP headers |
| **Styling** | Tailwind `cn()` utility, scoped styles, CSS Modules, `v-bind()` in CSS, no runtime CSS-in-JS |
| **Project Structure** | Feature-based layout, path aliases, `import/no-cycle`, `simple-import-sort` |
| **Testing** | Vitest + `@testing-library/vue`, role-based queries, behavior over implementation, Playwright for E2E |
| **Tooling & Build** | ESLint rule set, environment variable safety, vendor chunk splitting, CI gates |
| **Maintenance** | Dependency hygiene, dead code removal, incremental migration, bundle-size alternatives table |

Both versions also include a **new-project setup checklist** (14 steps), **existing-project rules**, a **pre-completion checklist**, and a customizable **Project-Specific Overrides** section at the bottom.

</details>

## Installation

1. **Download** the version you want into your Vue project root:

   ```bash
   # FULL (with code examples)
   curl -o CLAUDE.md https://raw.githubusercontent.com/maxart/Vue-with-AI/main/CLAUDE.md.FULL

   # Or SHORT (rules only)
   curl -o CLAUDE.md https://raw.githubusercontent.com/maxart/Vue-with-AI/main/CLAUDE.md.SHORT
   ```

   The `curl` commands above already rename the file to `CLAUDE.md` — if you download manually, rename it yourself.

2. **Customize** the `Project-Specific Overrides` section at the bottom of `CLAUDE.md` with your stack details — state management choice, styling approach, API conventions, testing requirements, deployment constraints.

Claude Code picks it up automatically on every conversation. No slash commands, no configuration.

## How It Works

```
your-vue-project/
  CLAUDE.md          <-- Claude reads this automatically
  src/
  package.json
```

Claude Code loads `CLAUDE.md` from the working directory (and parent directories) at the start of every conversation. The instructions become part of Claude's system context and apply to the main agent and all sub-agents.

<details>
<summary><strong>How scope works</strong></summary>

| Placement | Effect |
|---|---|
| Project root | Applies to all work in the project |
| `src/` subdirectory | Applies only when working in `src/` |
| Multiple levels | Rules stack — deeper files add to (or override) parent rules |

</details>

## Customization

The template is a starting point, not a straitjacket.

- **Remove** rules that conflict with your project (e.g., delete the Tailwind section if you use CSS Modules).
- **Add** project-specific rules anywhere — API conventions, git strategy, design system usage, feature flag patterns.
- **Override** defaults in the `Project-Specific Overrides` block at the bottom.

Rules with code examples (FULL version) are followed more reliably than abstract guidelines. If Claude keeps missing a rule, make it more specific or add an example.

<details>
<summary><strong>Example: Project-Specific Overrides</strong></summary>

```markdown
## Project-Specific Overrides

### State Management
- This project uses Pinia for shared state
- Server state uses TanStack Query with 10-minute staleTime

### Styling
- Scoped styles, not Tailwind
- Class names follow BEM convention

### API
- All API calls go through src/api/client.ts
- Use the createDataComposable factory for new endpoints

### Testing
- Minimum 80% coverage on new code
- E2E tests required for all user-facing flows
```

</details>

## Companion File

| File | Description |
|---|---|
| [`docs/VUE_BEST_PRACTICES_GUIDE.md`](./docs/VUE_BEST_PRACTICES_GUIDE.md) | ~2,000-line tutorial covering each rule in depth with explanations, alternatives, and gotchas. For learning or onboarding — not meant to be loaded as `CLAUDE.md`. |

## Compatibility

- **Claude Code**: CLI, desktop app, web app, IDE extensions (VS Code, JetBrains)
- **Vue**: 3.4+
- **TypeScript**: 5.x
- **Build tools**: Vite, Nuxt 3, any bundler
- **Styling**: Tailwind, scoped styles, CSS Modules, or any approach

## FAQ

**Which version should I pick?**
Start with **FULL** if you're unsure. The BAD/GOOD examples make Claude more consistent at applying each rule, especially on unfamiliar patterns. Switch to **SHORT** if context size matters (large monorepo, heavy sub-agent use) or once your team has settled on conventions and Claude reliably follows them.

**Does this work with Nuxt 3?**
Yes. Rules are Vue-focused and meta-framework-agnostic. Add Nuxt-specific rules (auto-imports, server routes, `useFetch` vs TanStack Query) to the overrides section.

**Will this slow Claude down?**
No. `CLAUDE.md` is loaded once per conversation and is negligible in the context window.

**Can I use this with other AI coding tools?**
The file targets Claude Code, but the content is standard Vue best practices and portable to other agents:

- **Agents that read `AGENTS.md`** (Codex, OpenCode, and others adopting that convention): download it directly as `AGENTS.md`.

  ```bash
  curl -o AGENTS.md https://raw.githubusercontent.com/maxart/Vue-with-AI/main/CLAUDE.md.FULL
  ```

- **Both Claude Code and an `AGENTS.md`-based agent in the same repo**: save the file as `AGENTS.md`, then create a one-line `CLAUDE.md` that imports it. Claude Code expands `@path` imports into context at session start, so both tools read identical instructions from a single source — no duplication, no drift.

  ```bash
  curl -o AGENTS.md https://raw.githubusercontent.com/maxart/Vue-with-AI/main/CLAUDE.md.FULL
  echo '@AGENTS.md' > CLAUDE.md
  ```

- **Cursor, Windsurf, Copilot**: adapt the rules into `.cursor/rules/`, `.windsurfrules`, or `.github/copilot-instructions.md`.

**Claude is ignoring a rule.**
`CLAUDE.md` is high-priority but not absolute. If a rule is consistently ignored, make it more specific or add an example. Rules with code examples are followed more reliably — the main reason to prefer FULL over SHORT.

## Further Reading

- [Vue.js Documentation](https://vuejs.org/) — especially [Composition API FAQ](https://vuejs.org/guide/extras/composition-api-faq.html) and [Reactivity in Depth](https://vuejs.org/guide/extras/reactivity-in-depth.html)
- [Pinia](https://pinia.vuejs.org/) — official state management
- [VueUse](https://vueuse.org/) — 130+ Vue composables
- [TanStack Query (Vue)](https://tanstack.com/query/latest/docs/framework/vue/overview) — data fetching
- [claude-token-efficient](https://github.com/drona23/claude-token-efficient) — the rules behind our "Output and Efficiency" section
- Accessible Vue component libraries: [Headless UI](https://headlessui.com/), [Radix Vue](https://www.radix-vue.com/), [PrimeVue](https://primevue.org/), [Naive UI](https://www.naiveui.com/), [shadcn-vue](https://www.shadcn-vue.com/)

## License

MIT
