<script setup lang="ts">
const attrs = useAttrs()
</script>

<template>
  <USkeleton v-bind="attrs">
    <slot />
  </USkeleton>
</template>
