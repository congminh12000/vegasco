<script setup lang="ts">
const props = withDefaults(defineProps<{
  disabled?: boolean
  defaultOpen?: boolean
  unmountOnHide?: boolean
}>(), {
  disabled: false,
  defaultOpen: false,
  unmountOnHide: true
})

const open = defineModel<boolean>('open')
</script>

<template>
  <UCollapsible
    v-model:open="open"
    :disabled="props.disabled"
    :default-open="props.defaultOpen"
    :unmount-on-hide="props.unmountOnHide"
  >
    <slot />

    <template #content>
      <slot name="content" />
    </template>
  </UCollapsible>
</template>
