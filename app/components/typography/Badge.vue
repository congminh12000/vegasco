<script setup lang="ts">
import NuxtUiProseBadge from '@nuxt/ui/runtime/components/prose/Badge.vue'

defineOptions({
  inheritAttrs: false
})
</script>

<template>
  <NuxtUiProseBadge v-bind="$attrs">
    <template
      v-for="(_, slotName) in $slots"
      :key="slotName"
      #[slotName]="slotProps"
    >
      <slot :name="slotName" v-bind="slotProps ?? {}" />
    </template>
  </NuxtUiProseBadge>
</template>
