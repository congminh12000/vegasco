<script setup lang="ts">
import NuxtUiProseCodeGroup from '@nuxt/ui/runtime/components/prose/CodeGroup.vue'

defineOptions({
  inheritAttrs: false
})

const modelValue = defineModel<string>()
</script>

<template>
  <NuxtUiProseCodeGroup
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
  </NuxtUiProseCodeGroup>
</template>
