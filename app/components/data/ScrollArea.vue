<script setup lang="ts">
import type { ScrollAreaItem, ScrollAreaProps } from '@nuxt/ui'

const attrs = useAttrs()

const props = withDefaults(defineProps<{
  items?: ScrollAreaProps<ScrollAreaItem>['items']
  orientation?: ScrollAreaProps<ScrollAreaItem>['orientation']
  virtualize?: ScrollAreaProps<ScrollAreaItem>['virtualize']
}>(), {
  orientation: 'vertical'
})
</script>

<template>
  <UScrollArea
    v-bind="attrs"
    :items="props.items"
    :orientation="props.orientation"
    :virtualize="props.virtualize"
  >
    <template v-if="$slots.default" #default="slotProps">
      <slot v-bind="slotProps" />
    </template>
  </UScrollArea>
</template>
