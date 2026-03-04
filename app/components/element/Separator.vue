<script setup lang="ts">
import type { SeparatorProps } from '@nuxt/ui'

const props = withDefaults(defineProps<{
  label?: string
  icon?: SeparatorProps['icon']
  avatar?: SeparatorProps['avatar']
  color?: SeparatorProps['color']
  size?: SeparatorProps['size']
  type?: SeparatorProps['type']
  orientation?: SeparatorProps['orientation']
  decorative?: boolean
}>(), {
  color: 'neutral',
  size: 'xs',
  type: 'solid',
  orientation: 'horizontal',
  decorative: false
})
</script>

<template>
  <USeparator
    :label="props.label"
    :icon="props.icon"
    :avatar="props.avatar"
    :color="props.color"
    :size="props.size"
    :type="props.type"
    :orientation="props.orientation"
    :decorative="props.decorative"
  >
    <slot />
  </USeparator>
</template>
