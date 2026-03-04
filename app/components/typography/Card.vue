<script setup lang="ts">
import NuxtUiProseCard from '@nuxt/ui/runtime/components/prose/Card.vue'

defineOptions({
  inheritAttrs: false
})
</script>

<template>
  <NuxtUiProseCard v-bind="$attrs">
    <template
      v-for="(_, slotName) in $slots"
      :key="slotName"
      #[slotName]="slotProps"
    >
      <slot :name="slotName" v-bind="slotProps ?? {}" />
    </template>
  </NuxtUiProseCard>
</template>
