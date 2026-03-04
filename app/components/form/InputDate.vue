<script setup lang="ts">
defineOptions({ inheritAttrs: false })
</script>

<template>
  <UInputDate v-bind="$attrs">
    <slot />
  </UInputDate>
</template>
