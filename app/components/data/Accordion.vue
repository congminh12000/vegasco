<script setup lang="ts">
import type { AccordionItem, AccordionProps } from '@nuxt/ui'

const attrs = useAttrs()

const props = withDefaults(defineProps<{
  items?: AccordionProps<AccordionItem>['items']
  trailingIcon?: AccordionProps<AccordionItem>['trailingIcon']
  valueKey?: AccordionProps<AccordionItem>['valueKey']
  labelKey?: AccordionProps<AccordionItem>['labelKey']
  collapsible?: AccordionProps<AccordionItem>['collapsible']
  defaultValue?: AccordionProps<AccordionItem>['defaultValue']
  type?: AccordionProps<AccordionItem>['type']
  disabled?: AccordionProps<AccordionItem>['disabled']
  unmountOnHide?: AccordionProps<AccordionItem>['unmountOnHide']
}>(), {
  collapsible: false,
  type: 'single',
  disabled: false,
  unmountOnHide: true
})

const modelValue = defineModel<string | string[]>()
</script>

<template>
  <UAccordion
    v-bind="attrs"
    v-model="modelValue"
    :items="props.items"
    :trailing-icon="props.trailingIcon"
    :value-key="props.valueKey"
    :label-key="props.labelKey"
    :collapsible="props.collapsible"
    :default-value="props.defaultValue"
    :type="props.type"
    :disabled="props.disabled"
    :unmount-on-hide="props.unmountOnHide"
  >
    <template v-if="$slots.default" #default="slotProps">
      <slot name="default" v-bind="slotProps" />
    </template>

    <template v-if="$slots.leading" #leading="slotProps">
      <slot name="leading" v-bind="slotProps" />
    </template>

    <template v-if="$slots.trailing" #trailing="slotProps">
      <slot name="trailing" v-bind="slotProps" />
    </template>

    <template v-if="$slots.content" #content="slotProps">
      <slot name="content" v-bind="slotProps" />
    </template>

    <template v-if="$slots.body" #body="slotProps">
      <slot name="body" v-bind="slotProps" />
    </template>
  </UAccordion>
</template>
