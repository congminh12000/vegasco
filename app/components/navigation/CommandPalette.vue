<script setup lang="ts">
import type { CommandPaletteProps } from '@nuxt/ui'

const props = defineProps<CommandPaletteProps>()
const emit = defineEmits<{
  highlight: [payload: unknown]
  'update:open': [value: boolean]
  'update:modelValue': [value: unknown]
  'update:searchTerm': [value: string]
  entryFocus: [event: CustomEvent]
  leave: [event: Event]
}>()
</script>

<template>
  <UCommandPalette
    v-bind="props"
    @highlight="emit('highlight', $event)"
    @update:open="emit('update:open', $event)"
    @update:model-value="emit('update:modelValue', $event)"
    @update:search-term="emit('update:searchTerm', $event)"
    @entry-focus="emit('entryFocus', $event)"
    @leave="emit('leave', $event)"
  >
    <template
      v-for="(_, slotName) in $slots"
      :key="slotName"
      #[slotName]="slotProps"
    >
      <slot :name="slotName" v-bind="slotProps ?? {}" />
    </template>
  </UCommandPalette>
</template>
