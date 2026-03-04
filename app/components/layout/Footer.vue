<script setup lang="ts">
const footerLinks = [
  { label: 'Nuxt UI', to: 'https://ui.nuxt.com/docs/getting-started/installation/nuxt' },
  { label: 'Nuxt Docs', to: 'https://nuxt.com/docs/4.x/getting-started/introduction' },
  { label: 'Content', to: 'https://content.nuxt.com/docs/getting-started/installation' }
]

const year = new Date().getFullYear()
</script>

<template>
  <UFooter>
    <template #top>
      <LayoutContainer class="grid gap-8 lg:grid-cols-[minmax(0,1.4fr)_repeat(2,minmax(0,1fr))]">
        <div class="grid gap-3">
          <p class="text-sm font-semibold text-highlighted">Foundation layouts for Vegasco</p>
          <p class="max-w-md text-sm leading-6 text-toned">
            App shell components are wrapped into reusable `Layout*` building blocks so pages and
            errors share one consistent structure.
          </p>
        </div>

        <div class="grid gap-3">
          <p class="text-sm font-semibold text-highlighted">Modules</p>
          <ul class="grid gap-2 text-sm text-toned">
            <li>Nuxt UI</li>
            <li>Nuxt Content</li>
            <li>Nuxt Fonts</li>
          </ul>
        </div>

        <div class="grid gap-3">
          <p class="text-sm font-semibold text-highlighted">Conventions</p>
          <ul class="grid gap-2 text-sm text-toned">
            <li>Semantic tokens</li>
            <li>CSS variables</li>
            <li>Shared layout wrappers</li>
          </ul>
        </div>
      </LayoutContainer>
    </template>

    <template #left>
      <span class="text-sm text-muted">© {{ year }} Vegasco. Built on Nuxt UI.</span>
    </template>

    <template #default>
      <div class="flex flex-wrap items-center justify-center gap-2">
        <UButton
          v-for="item in footerLinks"
          :key="item.to"
          :to="item.to"
          target="_blank"
          color="neutral"
          variant="ghost"
          size="sm"
        >
          {{ item.label }}
        </UButton>
      </div>
    </template>

    <template #right>
      <UButton
        to="https://github.com/nuxt/ui"
        target="_blank"
        icon="i-simple-icons-github"
        color="neutral"
        variant="ghost"
        size="sm"
      >
        GitHub
      </UButton>
    </template>
  </UFooter>
</template>
