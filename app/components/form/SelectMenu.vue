<script setup lang="ts">
defineOptions({ inheritAttrs: false })
</script>

<template>
  <USelectMenu v-bind="$attrs">
    <slot />
  </USelectMenu>
</template>
