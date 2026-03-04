<script setup lang="ts">
import NuxtUiProseCollapsible from '@nuxt/ui/runtime/components/prose/Collapsible.vue'

defineOptions({
  inheritAttrs: false
})
</script>

<template>
  <NuxtUiProseCollapsible v-bind="$attrs">
    <template
      v-for="(_, slotName) in $slots"
      :key="slotName"
      #[slotName]="slotProps"
    >
      <slot :name="slotName" v-bind="slotProps ?? {}" />
    </template>
  </NuxtUiProseCollapsible>
</template>
