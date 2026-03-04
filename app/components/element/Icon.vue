<script setup lang="ts">
import type { IconProps } from '@nuxt/ui'

const attrs = useAttrs()

defineProps<{
  name: IconProps['name']
  mode?: IconProps['mode']
  size?: IconProps['size']
}>()
</script>

<template>
  <UIcon
    v-bind="attrs"
    :name="name"
    :mode="mode"
    :size="size"
  />
</template>
