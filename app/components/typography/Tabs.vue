<script setup lang="ts">
import NuxtUiProseTabs from '@nuxt/ui/runtime/components/prose/Tabs.vue'

defineOptions({
  inheritAttrs: false
})

const modelValue = defineModel<string>()
</script>

<template>
  <NuxtUiProseTabs
    v-bind="$attrs"
    v-model="modelValue"
  >
    <template
      v-for="(_, slotName) in $slots"
      :key="slotName"
      #[slotName]="slotProps"
    >
      <slot :name="slotName" v-bind="slotProps ?? {}" />
    </template>
  </NuxtUiProseTabs>
</template>
