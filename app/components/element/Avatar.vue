<script setup lang="ts">
import type { AvatarProps } from '@nuxt/ui'

const attrs = useAttrs()

const props = withDefaults(defineProps<{
  src?: string
  alt?: string
  icon?: AvatarProps['icon']
  text?: string
  size?: AvatarProps['size']
  chip?: AvatarProps['chip']
}>(), {
  icon: 'i-lucide-user-round',
  size: 'md'
})
</script>

<template>
  <UAvatar
    v-bind="attrs"
    :src="props.src"
    :alt="props.alt"
    :icon="props.icon"
    :text="props.text"
    :size="props.size"
    :chip="props.chip"
  />
</template>
