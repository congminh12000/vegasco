<script setup lang="ts">
import type { ButtonProps } from '@nuxt/ui'

defineOptions({
  inheritAttrs: false
})

const attrs = useAttrs()

const props = withDefaults(defineProps<ButtonProps>(), {
  color: 'primary',
  variant: 'solid',
  size: 'md',
  square: false,
  block: false,
  loadingAuto: false,
  leading: true,
  trailing: false,
  type: 'button',
  disabled: false
})

const buttonAttrs = computed(() => ({
  ...props,
  ...attrs
}))
</script>

<template>
  <UButton v-bind="buttonAttrs">
    <template v-if="$slots.leading" #leading="slotProps">
      <slot name="leading" v-bind="slotProps" />
    </template>

    <template #default="slotProps">
      <slot v-bind="slotProps" />
    </template>

    <template v-if="$slots.trailing" #trailing="slotProps">
      <slot name="trailing" v-bind="slotProps" />
    </template>
  </UButton>
</template>
