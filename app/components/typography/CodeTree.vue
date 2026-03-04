<script setup lang="ts">
import NuxtUiProseCodeTree from '@nuxt/ui/runtime/components/prose/CodeTree.vue'

defineOptions({
  inheritAttrs: false
})

const modelValue = defineModel<string>()
</script>

<template>
  <NuxtUiProseCodeTree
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
  </NuxtUiProseCodeTree>
</template>
