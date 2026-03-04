<script setup lang="ts">
defineOptions({ inheritAttrs: false })
</script>

<template>
  <UInputTags v-bind="$attrs">
    <slot />
  </UInputTags>
</template>
