<script setup lang="ts">
import type { StepperProps } from '@nuxt/ui'

const props = defineProps<StepperProps>()
const emit = defineEmits<{
  next: [value: unknown]
  prev: [value: unknown]
  'update:modelValue': [value: string | number | undefined]
}>()
</script>

<template>
  <UStepper
    v-bind="props"
    @next="emit('next', $event)"
    @prev="emit('prev', $event)"
    @update:model-value="emit('update:modelValue', $event)"
  >
    <template
      v-for="(_, slotName) in $slots"
      :key="slotName"
      #[slotName]="slotProps"
    >
      <slot :name="slotName" v-bind="slotProps ?? {}" />
    </template>
  </UStepper>
</template>
