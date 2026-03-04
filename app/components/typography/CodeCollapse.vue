<script setup lang="ts">
import NuxtUiProseCodeCollapse from '@nuxt/ui/runtime/components/prose/CodeCollapse.vue'

defineOptions({
  inheritAttrs: false
})

const open = defineModel<boolean>('open')
</script>

<template>
  <NuxtUiProseCodeCollapse
    v-bind="$attrs"
    v-model:open="open"
  >
    <template
      v-for="(_, slotName) in $slots"
      :key="slotName"
      #[slotName]="slotProps"
    >
      <slot :name="slotName" v-bind="slotProps ?? {}" />
    </template>
  </NuxtUiProseCodeCollapse>
</template>
