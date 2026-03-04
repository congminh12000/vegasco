<script setup lang="ts">
import type { NuxtError } from '#app'

defineProps<{
  error: NuxtError
}>()
</script>

<template>
  <LayoutTheme>
    <div class="min-h-screen bg-default">
      <LayoutHeader />
      <LayoutMain>
        <LayoutError :error="error" />
      </LayoutMain>
      <LayoutFooter />
    </div>
  </LayoutTheme>
</template>
