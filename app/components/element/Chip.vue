<script setup lang="ts">
import type { ChipProps } from '@nuxt/ui'

const props = withDefaults(defineProps<{
  text?: string | number
  color?: ChipProps['color']
  size?: ChipProps['size']
  position?: ChipProps['position']
  inset?: boolean
  standalone?: boolean
}>(), {
  color: 'primary',
  size: 'md',
  position: 'top-right',
  inset: false,
  standalone: false
})

const show = defineModel<boolean>('show', { default: true })
</script>

<template>
  <UChip
    v-model:show="show"
    :text="props.text"
    :color="props.color"
    :size="props.size"
    :position="props.position"
    :inset="props.inset"
    :standalone="props.standalone"
  >
    <slot />

    <template v-if="$slots.content" #content>
      <slot name="content" />
    </template>
  </UChip>
</template>
