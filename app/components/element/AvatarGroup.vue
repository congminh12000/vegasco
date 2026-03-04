<script setup lang="ts">
import type { AvatarGroupProps } from '@nuxt/ui'

const props = withDefaults(defineProps<{
  size?: AvatarGroupProps['size']
  max?: AvatarGroupProps['max']
}>(), {
  size: 'md'
})
</script>

<template>
  <UAvatarGroup :size="props.size" :max="props.max">
    <slot />
  </UAvatarGroup>
</template>
