<script setup lang="ts">
import type { NuxtError } from '#app'

defineProps<{
  error: NuxtError
}>()
</script>

<template>
  <UError
    :error="error"
    redirect="/"
    :clear="{
      label: 'Back to home',
      icon: 'i-lucide-house',
      size: 'lg'
    }"
  >
    <template #links>
      <UButton to="/" icon="i-lucide-arrow-left" variant="ghost" color="neutral">
        Return to overview
      </UButton>
    </template>
  </UError>
</template>
