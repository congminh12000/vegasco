<script setup lang="ts">
import type { TreeItem, TreeProps } from '@nuxt/ui'

const attrs = useAttrs()

const props = withDefaults(defineProps<{
  items?: TreeProps<TreeItem[]>['items']
  color?: TreeProps<TreeItem[]>['color']
  size?: TreeProps<TreeItem[]>['size']
  getKey?: TreeProps<TreeItem[]>['getKey']
  labelKey?: TreeProps<TreeItem[]>['labelKey']
  trailingIcon?: TreeProps<TreeItem[]>['trailingIcon']
  expandedIcon?: TreeProps<TreeItem[]>['expandedIcon']
  collapsedIcon?: TreeProps<TreeItem[]>['collapsedIcon']
  multiple?: boolean
  nested?: boolean
  virtualize?: TreeProps<TreeItem[]>['virtualize']
  selectionBehavior?: TreeProps<TreeItem[]>['selectionBehavior']
  propagateSelect?: boolean
  bubbleSelect?: boolean
  disabled?: boolean
  defaultExpanded?: string[]
}>(), {
  color: 'primary',
  size: 'md',
  multiple: false,
  nested: true,
  propagateSelect: false,
  bubbleSelect: false,
  disabled: false
})

const modelValue = defineModel<TreeItem | TreeItem[]>()
const expanded = defineModel<string[]>('expanded')
</script>

<template>
  <UTree
    v-bind="attrs"
    v-model="modelValue"
    v-model:expanded="expanded"
    :items="props.items"
    :color="props.color"
    :size="props.size"
    :get-key="props.getKey"
    :label-key="props.labelKey"
    :trailing-icon="props.trailingIcon"
    :expanded-icon="props.expandedIcon"
    :collapsed-icon="props.collapsedIcon"
    :multiple="props.multiple"
    :nested="props.nested"
    :virtualize="props.virtualize"
    :selection-behavior="props.selectionBehavior"
    :propagate-select="props.propagateSelect"
    :bubble-select="props.bubbleSelect"
    :disabled="props.disabled"
    :default-expanded="props.defaultExpanded"
  >
    <template v-if="$slots['item-wrapper']" #item-wrapper="slotProps">
      <slot name="item-wrapper" v-bind="slotProps" />
    </template>

    <template v-if="$slots.item" #item="slotProps">
      <slot name="item" v-bind="slotProps" />
    </template>

    <template v-if="$slots['item-leading']" #item-leading="slotProps">
      <slot name="item-leading" v-bind="slotProps" />
    </template>

    <template v-if="$slots['item-label']" #item-label="slotProps">
      <slot name="item-label" v-bind="slotProps" />
    </template>

    <template v-if="$slots['item-trailing']" #item-trailing="slotProps">
      <slot name="item-trailing" v-bind="slotProps" />
    </template>
  </UTree>
</template>
