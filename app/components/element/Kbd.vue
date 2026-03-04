<script setup lang="ts">
import type { KbdProps } from '@nuxt/ui'

const props = withDefaults(defineProps<{
  value?: string
  color?: KbdProps['color']
  variant?: KbdProps['variant']
  size?: KbdProps['size']
}>(), {
  color: 'neutral',
  variant: 'subtle',
  size: 'md'
})
</script>

<template>
  <UKbd
    :value="props.value"
    :color="props.color"
    :variant="props.variant"
    :size="props.size"
  >
    <slot />
  </UKbd>
</template>
