<script setup lang="ts">
defineOptions({
  inheritAttrs: false
})

const modelValue = defineModel<string>({
  required: true
})
</script>

<template>
  <ULocaleSelect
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
  </ULocaleSelect>
</template>
