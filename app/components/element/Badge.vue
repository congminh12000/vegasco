<script setup lang="ts">
import type { BadgeProps } from '@nuxt/ui'

const props = withDefaults(defineProps<{
  label?: string | number
  color?: BadgeProps['color']
  variant?: BadgeProps['variant']
  size?: BadgeProps['size']
  square?: boolean
  icon?: BadgeProps['icon']
  avatar?: BadgeProps['avatar']
  leading?: boolean
  leadingIcon?: BadgeProps['leadingIcon']
  trailing?: boolean
  trailingIcon?: BadgeProps['trailingIcon']
}>(), {
  color: 'neutral',
  variant: 'subtle',
  size: 'md',
  square: false,
  leading: true,
  trailing: false
})
</script>

<template>
  <UBadge
    :label="props.label"
    :color="props.color"
    :variant="props.variant"
    :size="props.size"
    :square="props.square"
    :icon="props.icon"
    :avatar="props.avatar"
    :leading="props.leading"
    :leading-icon="props.leadingIcon"
    :trailing="props.trailing"
    :trailing-icon="props.trailingIcon"
  >
    <template v-if="$slots.leading" #leading>
      <slot name="leading" />
    </template>

    <slot />

    <template v-if="$slots.trailing" #trailing>
      <slot name="trailing" />
    </template>
  </UBadge>
</template>
