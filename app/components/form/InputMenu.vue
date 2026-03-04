<script setup lang="ts">
defineOptions({ inheritAttrs: false })
</script>

<template>
  <UInputMenu v-bind="$attrs">
    <slot />
  </UInputMenu>
</template>
