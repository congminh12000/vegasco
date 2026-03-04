<script setup lang="ts">
import type { TimelineItem, TimelineProps } from '@nuxt/ui'

const attrs = useAttrs()

const props = withDefaults(defineProps<{
  items: TimelineProps<TimelineItem>['items']
  size?: TimelineProps<TimelineItem>['size']
  color?: TimelineProps<TimelineItem>['color']
  orientation?: TimelineProps<TimelineItem>['orientation']
  valueKey?: TimelineProps<TimelineItem>['valueKey']
  defaultValue?: TimelineProps<TimelineItem>['defaultValue']
  reverse?: boolean
}>(), {
  size: 'md',
  color: 'primary',
  orientation: 'vertical',
  reverse: false
})

const modelValue = defineModel<string | number>()
</script>

<template>
  <UTimeline
    v-bind="attrs"
    v-model="modelValue"
    :items="props.items"
    :size="props.size"
    :color="props.color"
    :orientation="props.orientation"
    :value-key="props.valueKey"
    :default-value="props.defaultValue"
    :reverse="props.reverse"
  >
    <template v-if="$slots.indicator" #indicator="slotProps">
      <slot name="indicator" v-bind="slotProps" />
    </template>

    <template v-if="$slots.wrapper" #wrapper="slotProps">
      <slot name="wrapper" v-bind="slotProps" />
    </template>

    <template v-if="$slots.date" #date="slotProps">
      <slot name="date" v-bind="slotProps" />
    </template>

    <template v-if="$slots.title" #title="slotProps">
      <slot name="title" v-bind="slotProps" />
    </template>

    <template v-if="$slots.description" #description="slotProps">
      <slot name="description" v-bind="slotProps" />
    </template>
  </UTimeline>
</template>
