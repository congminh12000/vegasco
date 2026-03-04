<script setup lang="ts">
defineOptions({ inheritAttrs: false })
</script>

<template>
  <USwitch v-bind="$attrs">
    <template v-if="$slots.label" #label>
      <slot name="label" />
    </template>

    <template v-if="$slots.description" #description>
      <slot name="description" />
    </template>
  </USwitch>
</template>
