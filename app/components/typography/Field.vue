<script setup lang="ts">
import NuxtUiProseField from '@nuxt/ui/runtime/components/prose/Field.vue'

defineOptions({
  inheritAttrs: false
})
</script>

<template>
  <NuxtUiProseField v-bind="$attrs">
    <template
      v-for="(_, slotName) in $slots"
      :key="slotName"
      #[slotName]="slotProps"
    >
      <slot :name="slotName" v-bind="slotProps ?? {}" />
    </template>
  </NuxtUiProseField>
</template>
