---
name: sde-vue
description: >-
  Vue 3 (Composition API + script setup + Pinia + Vue Router) engineering
  workflow. Use when building reactive components, composables, state stores,
  typed props/emits, or debugging reactivity loss and unnecessary re-renders.
---

# Vue Front-End Skill

## Core Mental Model
- **Composition API + `<script setup lang="ts">`**: organize logic by feature into reusable composables (`useXxx`) rather than splitting by options (`data`/`methods`/`computed`).
- **Derived state over synchronized state**: compute derived values with `computed()` instead of mirroring state via `watch()`.

## Key Primitives & Workflows
1. **Reactivity & Props**:
   - Use `ref()` for primitives/reassigned objects and `reactive()` for grouped local state; use `storeToRefs(store)` when destructuring Pinia stores so reactivity is preserved.
   - Define typed props/emits with `defineProps<{ ... }>()` and `defineEmits<{ ... }>()`.
2. **Side Effects & Lifecycle**:
   - Clean up timers, listeners, and `AbortController` requests inside `onUnmounted` or `watch(..., { onCleanup })` / `onWatcherCleanup`.
3. **State & Routing**:
   - Keep server/async cache cleanly separated from UI state; use Pinia setup stores for shared cross-route state and Vue Router navigation guards for auth/unsaved-changes checks.
4. **Testing**:
   - Test composables and components with `Vitest` + `@vue/test-utils` and critical flows with `Playwright`.

## Production Pitfalls
- **Destructuring reactive objects**: `const { count } = state` breaks reactivity; use `toRefs()` or `storeToRefs()`.
- **Missing `:key` or index `:key` in `v-for`**: causes stale DOM/input state on list reordering; always use stable unique IDs.
- **Mutating props directly**: emit update events or use `defineModel()` (Vue 3.4+) for two-way bindings.

## Verification Checklist
- [ ] `vue-tsc --noEmit` and `eslint` pass with zero errors.
- [ ] Every `watch` / `onMounted` async side effect has abort/cleanup handling.
- [ ] `Vitest` component tests and `Playwright` E2E tests pass.
