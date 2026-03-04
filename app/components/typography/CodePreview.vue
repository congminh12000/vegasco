<script setup lang="ts">
import NuxtUiProseCodePreview from '@nuxt/ui/runtime/components/prose/CodePreview.vue'

defineOptions({
  inheritAttrs: false
})
</script>

<template>
  <NuxtUiProseCodePreview v-bind="$attrs">
    <template
      v-for="(_, slotName) in $slots"
      :key="slotName"
      #[slotName]="slotProps"
    >
      <slot :name="slotName" v-bind="slotProps ?? {}" />
    </template>
  </NuxtUiProseCodePreview>
</template>
