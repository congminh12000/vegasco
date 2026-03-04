# AGENTS.md
Nuxt / Nuxt UI Frontend Repository Instructions

This file provides project-specific guidance for AI coding agents working on the frontend of this repository.

These rules override global AGENTS.md when conflicts occur.

---

# 1. Project overview

This repository contains the **frontend application built with Nuxt**.

Primary goals:

- fast development
- excellent developer experience
- SEO-friendly frontend
- scalable architecture

Core technologies:

- Nuxt 4.x
- Vue 3.5.x
- Nuxt UI v4
- TailwindCSS
- TypeScript
- Nitro (server routes when needed)

---

# 2. Architecture principles

Follow these architecture principles:

1. Convention over configuration
2. Reusable components
3. Logic separated from UI
4. Keep pages lightweight
5. Prefer composables for shared logic

Avoid placing business logic directly inside page components.

---

# 3. Project structure

Follow Nuxt conventions strictly.

Typical structure:

/components
/composables
/layouts
/pages
/plugins
/middleware
/server
/assets
/utils

Rules:

- UI components → `/components`
- reusable logic → `/composables`
- page routes → `/pages`
- layouts → `/layouts`
- server routes → `/server/api`

Never invent new directories unless necessary.

---

# 4. Component guidelines

Components must follow these principles:

- small and reusable
- presentational when possible
- avoid heavy logic

Preferred pattern:

Component.vue

Structure:

<script setup lang="ts"> </script> <template> </template> <style scoped> </style>

Guidelines:

- Use `<script setup>`
- Use TypeScript
- Keep components under ~200 lines

---

# 5. Composable rules

Reusable logic must live in `/composables`.

Examples:

useAuth.ts
useUser.ts
useApi.ts
usePagination.ts

Rules:

- composables start with `use`
- must be stateless when possible
- must not mutate global state unexpectedly

---

# 6. State management

Prefer lightweight patterns:

1. Vue reactive state
2. composables
3. Pinia (only if required)

Avoid complex global stores unless needed.

---

# 7. Nuxt UI usage rules

When building UI:

- prefer Nuxt UI components
- avoid building custom UI when Nuxt UI already provides it
- use Tailwind utilities for styling

Example:

UButton
UInput
UModal
UCard


Avoid excessive CSS.

Use Tailwind classes instead.

---

# 8. Styling rules

Use Tailwind CSS.

Prefer:

flex
grid
gap
space


Avoid:

- large custom CSS files
- inline styles

Use design tokens where possible.

---

# 9. Performance rules

Always consider performance.

Prefer:

- lazy loading components
- dynamic imports
- server rendering where possible

Avoid:

- large client bundles
- unnecessary watchers
- heavy reactive loops

Nuxt provides performance features such as built-in optimizations and modules for faster apps. :contentReference[oaicite:3]{index=3}

---

# 10. Data fetching

Prefer Nuxt data utilities:

useFetch()
useAsyncData()
useLazyFetch()

Rules:

- avoid raw fetch calls
- leverage server-side rendering

---

# 11. API communication

API calls must go through a composable.

Example:

/composables/useApi.ts

Do not call external APIs directly from components.

---

# 12. SEO rules

All pages must define:

useHead()

Example:

useHead({
title: "Page title",
meta: [
{ name: "description", content: "..." }
]
})

---

# 13. File naming conventions

Use consistent naming.

Components:

UserCard.vue
ProductList.vue

Pages:

index.vue
products.vue
products/[id].vue

Composables:

useAuth.ts
useCart.ts

---

# 14. Code style

Follow Vue + Nuxt conventions.

Preferred:

- script setup
- composition API
- TypeScript

Avoid:

- Options API
- legacy Vue patterns

---

# 15. Dependency rules

When adding dependencies:

- prefer Nuxt modules
- avoid heavy libraries
- justify dependency in PR

---

# 16. Testing

If tests exist:

run

npm test

If adding complex logic:

add tests.

---

# 17. Accessibility

Ensure UI components are accessible:

- proper labels
- keyboard navigation
- semantic HTML

---

# 18. Documentation

When adding features:

- update README
- document composables
- explain complex logic

---

# 19. Agent behavior rules

AI agents must:

- respect project conventions
- avoid refactoring unrelated code
- keep changes minimal

If unsure:

- explore repository first
- ask clarification questions

---

# 20. When stuck

If implementation fails:

1. analyze error
2. inspect logs
3. isolate issue
4. propose fixes

Never stop silently.

---

# End of Nuxt frontend instructions