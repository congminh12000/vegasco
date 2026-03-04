<script setup lang="ts">
import type { UserProps } from '@nuxt/ui'

const attrs = useAttrs()

const props = withDefaults(defineProps<{
  name?: string
  description?: string
  avatar?: UserProps['avatar']
  chip?: UserProps['chip']
  size?: UserProps['size']
  orientation?: UserProps['orientation']
  to?: UserProps['to']
  target?: UserProps['target']
}>(), {
  size: 'md',
  orientation: 'horizontal'
})
</script>

<template>
  <UUser
    v-bind="attrs"
    :name="props.name"
    :description="props.description"
    :avatar="props.avatar"
    :chip="props.chip"
    :size="props.size"
    :orientation="props.orientation"
    :to="props.to"
    :target="props.target"
  >
    <template v-if="$slots.avatar" #avatar="slotProps">
      <slot name="avatar" v-bind="slotProps" />
    </template>

    <template v-if="$slots.name" #name>
      <slot name="name" />
    </template>

    <template v-if="$slots.description" #description>
      <slot name="description" />
    </template>

    <slot />
  </UUser>
</template>
