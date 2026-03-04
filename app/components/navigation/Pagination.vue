<script setup lang="ts">
import type { PaginationProps } from '@nuxt/ui'

const props = defineProps<PaginationProps>()
const emit = defineEmits<{
  'update:page': [value: number]
}>()
</script>

<template>
  <UPagination
    v-bind="props"
    @update:page="emit('update:page', $event)"
  >
    <template
      v-for="(_, slotName) in $slots"
      :key="slotName"
      #[slotName]="slotProps"
    >
      <slot :name="slotName" v-bind="slotProps ?? {}" />
    </template>
  </UPagination>
</template>
