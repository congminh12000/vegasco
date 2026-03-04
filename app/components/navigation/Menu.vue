<script setup lang="ts">
import type { NavigationMenuProps } from '@nuxt/ui'

const props = defineProps<NavigationMenuProps>()
const emit = defineEmits<{
  'update:modelValue': [value: unknown]
}>()
</script>

<template>
  <UNavigationMenu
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
  </UNavigationMenu>
</template>
