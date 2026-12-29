---
name: sde-typescript
description: >-
  TypeScript engineering workflow for type-safe frontend and Node/web apps. Use
  when designing strict interfaces, discriminated unions, generics, Zod/runtime
  validation, tsconfig settings, or migrating JavaScript to TypeScript.
---

# TypeScript Front-End Skill

## Core Mental Model
- **Types model domain invariants, not just shapes**: prefer discriminated unions (`type State = { status: "loading" } | { status: "ok"; data: T } | { status: "error"; error: Error }`) over optional-bag-of-booleans.
- **Boundary validation**: TypeScript types vanish at runtime—validate untrusted API payloads and form inputs at the boundary (`zod` / type guards) and infer static types from schemas.

## Key Primitives & Workflows
1. **Strict Compiler Config (`tsconfig.json`)**:
   - Enable `"strict": true`, `"noUncheckedIndexedAccess": true`, `"exactOptionalPropertyTypes": true`, and `"noImplicitOverride": true`.
2. **Type Design Patterns**:
   - Use `unknown` (never `any`) for untrusted values and narrow via type predicates (`x is Foo`) or `switch` exhaustiveness checks (`never`).
   - Use `satisfies` to validate object literals against a type while preserving narrow literal inference.
3. **API & Async Typing**:
   - Type `fetch` wrappers with generic response envelopes and discriminated error unions; propagate `AbortSignal` cleanly.

## Production Pitfalls
- **Overusing `as` type assertions**: `x as Foo` silences the compiler without checking runtime data; replace with type guards or schema parsing.
- **`noUncheckedIndexedAccess` surprises**: array/record indexing returns `T | undefined`—handle missing keys explicitly instead of assuming non-null `!`.
- **Enum footguns**: prefer `as const` objects or string literal unions over numeric `enum`.

## Verification Checklist
- [ ] `tsc --noEmit` passes with `"strict": true` and zero `any` / `@ts-ignore` leaks.
- [ ] All external API responses are narrowed or validated before entering UI state.
- [ ] Exhaustive `switch` branches guarded with `const _exhaustive: never = x`.
