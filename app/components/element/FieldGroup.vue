<script setup lang="ts">
import type { FieldGroupProps } from '@nuxt/ui'

const props = withDefaults(defineProps<{
  size?: FieldGroupProps['size']
  orientation?: FieldGroupProps['orientation']
}>(), {
  size: 'md',
  orientation: 'horizontal'
})
</script>

<template>
  <UFieldGroup :size="props.size" :orientation="props.orientation">
    <slot />
  </UFieldGroup>
</template>
