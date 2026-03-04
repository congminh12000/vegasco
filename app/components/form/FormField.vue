<script setup lang="ts">
defineOptions({ inheritAttrs: false })
</script>

<template>
  <UFormField v-bind="$attrs">
    <template v-if="$slots.label" #label>
      <slot name="label" />
    </template>

    <template v-if="$slots.hint" #hint>
      <slot name="hint" />
    </template>

    <template v-if="$slots.description" #description>
      <slot name="description" />
    </template>

    <template v-if="$slots.help" #help>
      <slot name="help" />
    </template>

    <template v-if="$slots.error" #error>
      <slot name="error" />
    </template>

    <slot />
  </UFormField>
</template>
