<script setup lang="ts">
import type { EmptyProps } from '@nuxt/ui'

const attrs = useAttrs()

const props = withDefaults(defineProps<{
  icon?: EmptyProps['icon']
  avatar?: EmptyProps['avatar']
  title?: string
  description?: string
  actions?: EmptyProps['actions']
  variant?: EmptyProps['variant']
  size?: EmptyProps['size']
}>(), {
  variant: 'outline',
  size: 'md'
})
</script>

<template>
  <UEmpty
    v-bind="attrs"
    :icon="props.icon"
    :avatar="props.avatar"
    :title="props.title"
    :description="props.description"
    :actions="props.actions"
    :variant="props.variant"
    :size="props.size"
  >
    <template v-if="$slots.header" #header>
      <slot name="header" />
    </template>

    <template v-if="$slots.leading" #leading="slotProps">
      <slot name="leading" v-bind="slotProps" />
    </template>

    <template v-if="$slots.title" #title>
      <slot name="title" />
    </template>

    <template v-if="$slots.description" #description>
      <slot name="description" />
    </template>

    <template v-if="$slots.body" #body>
      <slot name="body" />
    </template>

    <template v-if="$slots.actions" #actions>
      <slot name="actions" />
    </template>

    <template v-if="$slots.footer" #footer>
      <slot name="footer" />
    </template>
  </UEmpty>
</template>
