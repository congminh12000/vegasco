<script setup lang="ts">
defineOptions({ inheritAttrs: false })
</script>

<template>
  <UFileUpload v-bind="$attrs">
    <slot />
  </UFileUpload>
</template>
