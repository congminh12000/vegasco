<script setup lang="ts">
import type { TableColumn, TableData, TableProps } from '@nuxt/ui'

const attrs = useAttrs()

const props = withDefaults(defineProps<{
  data?: TableProps<TableData>['data']
  columns?: TableColumn<TableData>[]
  caption?: string
  meta?: TableProps<TableData>['meta']
  virtualize?: TableProps<TableData>['virtualize']
  empty?: string
  sticky?: TableProps<TableData>['sticky']
  loading?: boolean
  loadingColor?: TableProps<TableData>['loadingColor']
  loadingAnimation?: TableProps<TableData>['loadingAnimation']
  watchOptions?: TableProps<TableData>['watchOptions']
}>(), {
  sticky: false,
  loading: false,
  loadingColor: 'primary',
  loadingAnimation: 'carousel'
})
</script>

<template>
  <UTable
    v-bind="attrs"
    :data="props.data"
    :columns="props.columns"
    :caption="props.caption"
    :meta="props.meta"
    :virtualize="props.virtualize"
    :empty="props.empty"
    :sticky="props.sticky"
    :loading="props.loading"
    :loading-color="props.loadingColor"
    :loading-animation="props.loadingAnimation"
    :watch-options="props.watchOptions"
  >
    <template v-if="$slots.caption" #caption>
      <slot name="caption" />
    </template>

    <template v-if="$slots.empty" #empty>
      <slot name="empty" />
    </template>

    <template v-if="$slots.loading" #loading>
      <slot name="loading" />
    </template>

    <template v-if="$slots.expanded" #expanded="slotProps">
      <slot name="expanded" v-bind="slotProps" />
    </template>

    <template v-if="$slots['body-top']" #body-top>
      <slot name="body-top" />
    </template>

    <template v-if="$slots['body-bottom']" #body-bottom>
      <slot name="body-bottom" />
    </template>
  </UTable>
</template>
