<script setup lang="ts">
import type { LinkProps } from '@nuxt/ui'

const props = withDefaults(defineProps<LinkProps>(), {
  type: 'button'
})
</script>

<template>
  <ULink v-bind="props">
    <template
      v-for="(_, slotName) in $slots"
      :key="slotName"
      #[slotName]="slotProps"
    >
      <slot :name="slotName" v-bind="slotProps ?? {}" />
    </template>
  </ULink>
</template>
