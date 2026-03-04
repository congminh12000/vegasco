<script setup lang="ts">
defineOptions({ inheritAttrs: false })
</script>

<template>
  <UForm v-bind="$attrs">
    <slot />
  </UForm>
</template>
