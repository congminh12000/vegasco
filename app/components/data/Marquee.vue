<script setup lang="ts">
import type { MarqueeProps } from '@nuxt/ui'

const attrs = useAttrs()

const props = withDefaults(defineProps<{
  pauseOnHover?: boolean
  reverse?: boolean
  orientation?: MarqueeProps['orientation']
  repeat?: number
  overlay?: boolean
}>(), {
  pauseOnHover: false,
  reverse: false,
  orientation: 'horizontal',
  repeat: 4,
  overlay: true
})
</script>

<template>
  <UMarquee
    v-bind="attrs"
    :pause-on-hover="props.pauseOnHover"
    :reverse="props.reverse"
    :orientation="props.orientation"
    :repeat="props.repeat"
    :overlay="props.overlay"
  >
    <slot />
  </UMarquee>
</template>
