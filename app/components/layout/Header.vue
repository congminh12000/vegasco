<script setup lang="ts">
const route = useRoute()

const navigation = [
  { label: 'Overview', to: '/', icon: 'i-lucide-layout-dashboard' },
  { label: 'Elements', to: '/#elements', icon: 'i-lucide-boxes' },
  { label: 'Content', to: '/#content', icon: 'i-lucide-files' },
  { label: 'Forms', to: '/#forms', icon: 'i-lucide-rectangle-ellipsis' },
  { label: 'Theme', to: '/#theme', icon: 'i-lucide-palette' }
]

function isActiveLink(to: string) {
  if (to === '/') {
    return route.path === '/' && !route.hash
  }

  return route.fullPath === to
}
</script>

<template>
  <UHeader
    title="Vegasco UI System"
    to="/"
    mode="slideover"
    :toggle="{ color: 'neutral', variant: 'ghost', icon: 'i-lucide-menu' }"
  >
    <template #left>
      <NuxtLink to="/" class="flex items-center gap-3">
        <div class="flex size-10 items-center justify-center rounded-[calc(var(--ui-radius)*1.5)] bg-primary/10 text-primary ring-1 ring-primary/20">
          <UIcon name="i-lucide-layers-3" class="size-5" />
        </div>

        <div class="grid gap-0.5">
          <span class="text-sm font-semibold text-highlighted">Vegasco UI System</span>
          <span class="text-xs text-muted">Nuxt UI layout foundation</span>
        </div>
      </NuxtLink>
    </template>

    <template #default>
      <nav class="hidden items-center gap-1 lg:flex">
        <UButton
          v-for="item in navigation"
          :key="item.to"
          :to="item.to"
          :icon="item.icon"
          :variant="isActiveLink(item.to) ? 'soft' : 'ghost'"
          color="neutral"
          size="sm"
        >
          {{ item.label }}
        </UButton>
      </nav>
    </template>

    <template #right>
      <UBadge color="secondary" variant="subtle">Layout System</UBadge>
      <UColorModeButton />
    </template>

    <template #body>
      <nav class="grid gap-2">
        <UButton
          v-for="item in navigation"
          :key="`mobile-${item.to}`"
          :to="item.to"
          :icon="item.icon"
          color="neutral"
          :variant="isActiveLink(item.to) ? 'soft' : 'ghost'"
          block
        >
          {{ item.label }}
        </UButton>
      </nav>
    </template>
  </UHeader>
</template>
