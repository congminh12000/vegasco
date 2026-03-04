<script setup lang="ts">
import NuxtUiProseCardGroup from '@nuxt/ui/runtime/components/prose/CardGroup.vue'

defineOptions({
  inheritAttrs: false
})
</script>

<template>
  <NuxtUiProseCardGroup v-bind="$attrs">
    <template
      v-for="(_, slotName) in $slots"
      :key="slotName"
      #[slotName]="slotProps"
    >
      <slot :name="slotName" v-bind="slotProps ?? {}" />
    </template>
  </NuxtUiProseCardGroup>
</template>
