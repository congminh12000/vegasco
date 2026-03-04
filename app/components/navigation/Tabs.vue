<script setup lang="ts">
import type { TabsProps } from '@nuxt/ui'

const props = defineProps<TabsProps>()
const emit = defineEmits<{
  'update:modelValue': [value: string | number]
}>()
</script>

<template>
  <UTabs
    v-bind="props"
    @update:model-value="emit('update:modelValue', $event)"
  >
    <template
      v-for="(_, slotName) in $slots"
      :key="slotName"
      #[slotName]="slotProps"
    >
      <slot :name="slotName" v-bind="slotProps ?? {}" />
    </template>
  </UTabs>
</template>
