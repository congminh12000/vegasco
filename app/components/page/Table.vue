<script setup lang="ts">
defineOptions({
  inheritAttrs: false
})

type PricingTableTier = {
  id: string
  title?: string
  description?: string
  badge?: string
  billingCycle?: string
  billingPeriod?: string
  price?: any
  discount?: any
  button?: any
  highlight?: boolean
  [key: string]: any
}

type PricingTableSection = {
  id?: string
  title: string
  features: Array<{
    id?: string
    title: string
    tiers?: Record<string, boolean | number | string>
  }>
}

const props = defineProps<{
  tiers: PricingTableTier[]
  sections: PricingTableSection[]
}>()
</script>

<template>
  <UPricingTable
    v-bind="$attrs"
    :tiers="props.tiers"
    :sections="props.sections"
  >
    <template
      v-for="(_, slotName) in $slots"
      :key="slotName"
      #[slotName]="slotProps"
    >
      <slot :name="slotName" v-bind="slotProps ?? {}" />
    </template>
  </UPricingTable>
</template>
