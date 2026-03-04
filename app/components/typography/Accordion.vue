<script setup lang="ts">
import NuxtUiProseAccordion from '@nuxt/ui/runtime/components/prose/Accordion.vue'

defineOptions({
  inheritAttrs: false
})
</script>

<template>
  <NuxtUiProseAccordion v-bind="$attrs">
    <template
      v-for="(_, slotName) in $slots"
      :key="slotName"
      #[slotName]="slotProps"
    >
      <slot :name="slotName" v-bind="slotProps ?? {}" />
    </template>
  </NuxtUiProseAccordion>
</template>
