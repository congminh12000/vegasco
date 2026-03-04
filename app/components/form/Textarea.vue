<script setup lang="ts">
defineOptions({ inheritAttrs: false })
</script>

<template>
  <UTextarea v-bind="$attrs">
    <slot />
  </UTextarea>
</template>
