<script setup lang="ts">
import type { AlertProps, ButtonProps } from '@nuxt/ui'

const props = withDefaults(defineProps<{
  title?: string
  description?: string
  icon?: AlertProps['icon']
  avatar?: AlertProps['avatar']
  color?: AlertProps['color']
  variant?: AlertProps['variant']
  orientation?: AlertProps['orientation']
  actions?: ButtonProps[]
  close?: AlertProps['close']
  closeIcon?: AlertProps['closeIcon']
}>(), {
  icon: 'i-lucide-badge-info',
  color: 'neutral',
  variant: 'outline',
  orientation: 'vertical',
  close: false
})

const open = defineModel<boolean>('open', { default: true })
</script>

<template>
  <UAlert
    v-model:open="open"
    :title="props.title"
    :description="props.description"
    :icon="props.icon"
    :avatar="props.avatar"
    :color="props.color"
    :variant="props.variant"
    :orientation="props.orientation"
    :actions="props.actions"
    :close="props.close"
    :close-icon="props.closeIcon"
  >
    <template v-if="$slots.leading" #leading>
      <slot name="leading" />
    </template>

    <template v-if="$slots.title" #title>
      <slot name="title" />
    </template>

    <template v-if="$slots.description" #description>
      <slot name="description" />
    </template>

    <template v-if="$slots.actions" #actions>
      <slot name="actions" />
    </template>

    <template v-if="$slots.close" #close>
      <slot name="close" />
    </template>
  </UAlert>
</template>
