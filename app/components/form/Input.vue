<script setup lang="ts">
defineOptions({ inheritAttrs: false })
</script>

<template>
  <UInput v-bind="$attrs">
    <slot />
  </UInput>
</template>
