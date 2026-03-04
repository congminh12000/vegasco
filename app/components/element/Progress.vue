<script setup lang="ts">
import type { ProgressProps } from '@nuxt/ui'

const props = withDefaults(defineProps<{
  max?: ProgressProps['max']
  status?: boolean
  inverted?: boolean
  size?: ProgressProps['size']
  color?: ProgressProps['color']
  orientation?: ProgressProps['orientation']
  animation?: ProgressProps['animation']
}>(), {
  max: 100,
  status: false,
  inverted: false,
  size: 'md',
  color: 'primary',
  orientation: 'horizontal',
  animation: 'carousel'
})

const modelValue = defineModel<number | null>()
</script>

<template>
  <UProgress
    v-model="modelValue"
    :max="props.max"
    :status="props.status"
    :inverted="props.inverted"
    :size="props.size"
    :color="props.color"
    :orientation="props.orientation"
    :animation="props.animation"
  >
    <template v-if="$slots.status" #status>
      <slot name="status" />
    </template>
  </UProgress>
</template>
