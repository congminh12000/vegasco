<script setup lang="ts">
import type { BreadcrumbProps } from '@nuxt/ui'

const props = defineProps<BreadcrumbProps>()
</script>

<template>
  <UBreadcrumb v-bind="props">
    <template
      v-for="(_, slotName) in $slots"
      :key="slotName"
      #[slotName]="slotProps"
    >
      <slot :name="slotName" v-bind="slotProps ?? {}" />
    </template>
  </UBreadcrumb>
</template>
