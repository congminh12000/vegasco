<script setup lang="ts">
defineOptions({ inheritAttrs: false })
</script>

<template>
  <UInputNumber v-bind="$attrs">
    <template v-if="$slots.increment" #increment>
      <slot name="increment" />
    </template>

    <template v-if="$slots.decrement" #decrement>
      <slot name="decrement" />
    </template>
  </UInputNumber>
</template>
