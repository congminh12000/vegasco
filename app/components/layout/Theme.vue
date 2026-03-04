<script setup lang="ts">
const props = defineProps<{
  ui?: Record<string, unknown>
}>()

const shellTheme = computed(() => ({
  button: {
    base: 'rounded-full font-medium',
    leadingIcon: 'size-4',
    trailingIcon: 'size-4'
  },
  card: {
    root: 'rounded-[calc(var(--ui-radius)*2)] shadow-sm',
    header: 'py-5 sm:px-6',
    body: 'sm:p-6',
    footer: 'py-4 sm:px-6'
  },
  header: {
    root: 'border-b border-default bg-default/80 backdrop-blur supports-[backdrop-filter]:bg-default/72',
    title: 'text-base font-semibold tracking-tight text-highlighted',
    right: 'gap-2'
  },
  footer: {
    top: 'border-t border-default py-10 lg:py-12',
    bottom: 'border-t border-default/80 py-6',
    center: 'flex-wrap gap-2'
  },
  ...props.ui
}))
</script>

<template>
  <UTheme :ui="shellTheme">
    <slot />
  </UTheme>
</template>
