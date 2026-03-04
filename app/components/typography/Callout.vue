<script setup lang="ts">
import NuxtUiProseCallout from '@nuxt/ui/runtime/components/prose/Callout.vue'

defineOptions({
  inheritAttrs: false
})
</script>

<template>
  <NuxtUiProseCallout v-bind="$attrs">
    <template
      v-for="(_, slotName) in $slots"
      :key="slotName"
      #[slotName]="slotProps"
    >
      <slot :name="slotName" v-bind="slotProps ?? {}" />
    </template>
  </NuxtUiProseCallout>
</template>
