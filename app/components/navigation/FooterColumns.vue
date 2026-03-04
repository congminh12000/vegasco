<script setup lang="ts">
import type { FooterColumnsProps } from '@nuxt/ui'

const props = defineProps<FooterColumnsProps>()
</script>

<template>
  <UFooterColumns v-bind="props">
    <template
      v-for="(_, slotName) in $slots"
      :key="slotName"
      #[slotName]="slotProps"
    >
      <slot :name="slotName" v-bind="slotProps ?? {}" />
    </template>
  </UFooterColumns>
</template>
