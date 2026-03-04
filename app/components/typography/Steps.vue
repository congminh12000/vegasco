<script setup lang="ts">
import NuxtUiProseSteps from '@nuxt/ui/runtime/components/prose/Steps.vue'

defineOptions({
  inheritAttrs: false
})
</script>

<template>
  <NuxtUiProseSteps v-bind="$attrs">
    <template
      v-for="(_, slotName) in $slots"
      :key="slotName"
      #[slotName]="slotProps"
    >
      <slot :name="slotName" v-bind="slotProps ?? {}" />
    </template>
  </NuxtUiProseSteps>
</template>
