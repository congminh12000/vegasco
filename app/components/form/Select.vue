<script setup lang="ts">
defineOptions({ inheritAttrs: false })
</script>

<template>
  <USelect v-bind="$attrs">
    <slot />
  </USelect>
</template>
