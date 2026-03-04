<script setup lang="ts">
import type { BannerProps, ButtonProps } from '@nuxt/ui'

const emit = defineEmits<{
  close: []
}>()

const props = withDefaults(defineProps<{
  id?: string
  title?: string
  icon?: BannerProps['icon']
  actions?: ButtonProps[]
  to?: BannerProps['to']
  target?: BannerProps['target']
  color?: BannerProps['color']
  close?: BannerProps['close']
  closeIcon?: BannerProps['closeIcon']
}>(), {
  icon: 'i-lucide-megaphone',
  color: 'primary',
  close: false
})
</script>

<template>
  <UBanner
    :id="props.id"
    :title="props.title"
    :icon="props.icon"
    :actions="props.actions"
    :to="props.to"
    :target="props.target"
    :color="props.color"
    :close="props.close"
    :close-icon="props.closeIcon"
    @close="emit('close')"
  >
    <template v-if="$slots.leading" #leading>
      <slot name="leading" />
    </template>

    <template v-if="$slots.title" #title>
      <slot name="title" />
    </template>

    <template v-if="$slots.actions" #actions>
      <slot name="actions" />
    </template>

    <template v-if="$slots.close" #close>
      <slot name="close" />
    </template>
  </UBanner>
</template>
