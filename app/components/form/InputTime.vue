<script setup lang="ts">
defineOptions({ inheritAttrs: false })
</script>

<template>
  <UInputTime v-bind="$attrs">
    <slot />
  </UInputTime>
</template>
