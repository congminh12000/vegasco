<script setup lang="ts">
import type { CardProps } from '@nuxt/ui'

const props = withDefaults(defineProps<{
  variant?: CardProps['variant']
}>(), {
  variant: 'subtle'
})
</script>

<template>
  <UCard :variant="props.variant">
    <template v-if="$slots.header" #header>
      <slot name="header" />
    </template>

    <slot />

    <template v-if="$slots.footer" #footer>
      <slot name="footer" />
    </template>
  </UCard>
</template>
