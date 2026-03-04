<script setup lang="ts">
defineOptions({
  inheritAttrs: false
})
</script>

<template>
  <UDashboardResizeHandle v-bind="$attrs">
    <template
      v-for="(_, slotName) in $slots"
      :key="slotName"
      #[slotName]="slotProps"
    >
      <slot :name="slotName" v-bind="slotProps ?? {}" />
    </template>
  </UDashboardResizeHandle>
</template>
