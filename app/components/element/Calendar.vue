<script setup lang="ts">
import type { CalendarProps } from '@nuxt/ui'

const props = withDefaults(defineProps<{
  color?: CalendarProps['color']
  variant?: CalendarProps['variant']
  size?: CalendarProps['size']
  range?: boolean
  multiple?: boolean
  numberOfMonths?: number
  monthControls?: boolean
  yearControls?: boolean
  fixedWeeks?: boolean
  weekNumbers?: boolean
  disabled?: boolean
}>(), {
  color: 'primary',
  variant: 'subtle',
  size: 'md',
  range: false,
  multiple: false,
  numberOfMonths: 1,
  monthControls: true,
  yearControls: true,
  fixedWeeks: true,
  weekNumbers: false,
  disabled: false
})

const modelValue = defineModel<CalendarProps['modelValue']>()
</script>

<template>
  <UCalendar
    v-model="modelValue"
    :color="props.color"
    :variant="props.variant"
    :size="props.size"
    :range="props.range"
    :multiple="props.multiple"
    :number-of-months="props.numberOfMonths"
    :month-controls="props.monthControls"
    :year-controls="props.yearControls"
    :fixed-weeks="props.fixedWeeks"
    :week-numbers="props.weekNumbers"
    :disabled="props.disabled"
  >
    <template v-if="$slots.heading" #heading>
      <slot name="heading" />
    </template>

    <template v-if="$slots.day" #day="slotProps">
      <slot name="day" v-bind="slotProps" />
    </template>

    <template v-if="$slots['week-day']" #week-day="slotProps">
      <slot name="week-day" v-bind="slotProps" />
    </template>
  </UCalendar>
</template>
