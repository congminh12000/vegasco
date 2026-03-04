<script setup lang="ts">
import NuxtUiProseFieldGroup from '@nuxt/ui/runtime/components/prose/FieldGroup.vue'

defineOptions({
  inheritAttrs: false
})
</script>

<template>
  <NuxtUiProseFieldGroup v-bind="$attrs">
    <template
      v-for="(_, slotName) in $slots"
      :key="slotName"
      #[slotName]="slotProps"
    >
      <slot :name="slotName" v-bind="slotProps ?? {}" />
    </template>
  </NuxtUiProseFieldGroup>
</template>
